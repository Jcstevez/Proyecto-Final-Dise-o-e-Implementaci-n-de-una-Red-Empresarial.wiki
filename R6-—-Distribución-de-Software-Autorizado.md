# R6 — Distribución de Software Autorizado

> **Enunciado (R6):** *"Los analistas de soporte técnico son los únicos usuarios autorizados para instalar software en los equipos de la organización. El software autorizado debe estar alojado en un servidor interno, y los analistas de soporte técnico deben poder acceder a él mediante los protocolos SMB o FTP."*

---

## R6.1 Resumen del cumplimiento

| Requisito del enunciado | Estado | Evidencia |
|---|---|---|
| Software autorizado alojado en **servidor interno** | ✅ Cumplido | SRV-FILES en la zona SERVIDORES (no DMZ) |
| Acceso por **SMB o FTP** | ✅ Cumplido (SMB) | Share `\\SRV-FILES\SoftwareAutorizado` accesible vía SMB 3.1.1 |
| Acceso restringido al **grupo Soporte-tecnico** | ✅ Cumplido | ACL share-level y NTFS basadas en grupo del dominio |
| Empleados normales **NO pueden** acceder | ✅ Validado | Empleado01 recibe "Access denied" al intentar listar el share |
| Empleados normales **NO pueden** instalar software | ✅ Validado (R5.7) | SRP + UAC bloquean ejecución/instalación |

---

## R6.2 Decisiones de diseño

### R6.2.1 ¿SMB o FTP?

| Protocolo | Pros | Contras | Decisión |
|---|---|---|---|
| **SMB** | Nativo en Windows; integración con AD por defecto; cifrado en SMB 3.x; ACL granulares | Puerto 445 expuesto en LAN (riesgo si la LAN se compromete) | ✅ **Seleccionado** |
| FTP | Simple; multiplataforma | Sin cifrado nativo (FTPS añade complejidad); ACL pobres; canales múltiples (PORT/PASV) complican firewall | ❌ Descartado |

**Justificación**: SMB es el protocolo natural de un entorno empresarial Windows. El acceso se hace con doble click desde el Explorer, sin instalar cliente adicional. SMB 3.1.1 ofrece cifrado opcional. La integración con grupos del dominio es directa.

### R6.2.2 ¿En SERVIDORES o en DMZ?

El enunciado pregunta: *"¿Dónde debe ubicarse este servidor: en la zona de servidores internos o en la DMZ?"*

| Ubicación | Análisis |
|---|---|
| **DMZ** | El share contiene software de la empresa, posiblemente con valor de propiedad intelectual. La DMZ es la zona menos confiable; ubicar el repo aquí lo expondría innecesariamente |
| **SERVIDORES** ✅ | Es la zona apropiada: solo accesible desde la LAN (técnicos), con autenticación AD, dentro del perímetro de confianza |

**Decisión**: el servidor se ubica en la zona **SERVIDORES** (10.0.64.3/28). El acceso se restringe vía firewall (solo desde LAN) y ACL (solo grupo `Soporte-tecnico`).

---

## R6.3 Implementación del servidor

### R6.3.1 SRV-FILES — Configuración del servicio SMB

Servicio **File Server** instalado en SRV-FILES (Windows Server 2025):

```powershell
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
```

### R6.3.2 Creación del share `SoftwareAutorizado`

#### Paso 1 — Crear el directorio físico

```powershell
New-Item -Path "C:\Shares\SoftwareAutorizado" -ItemType Directory
```

#### Paso 2 — Crear el share con ACL share-level

```powershell
New-SmbShare -Name "SoftwareAutorizado" `
             -Path "C:\Shares\SoftwareAutorizado" `
             -FullAccess "JCSP\Soporte-tecnico", "JCSP\Domain Admins" `
             -Description "Repositorio centralizado de software autorizado"
```

#### Paso 3 — Remover el grupo "Everyone" (que se crea por defecto)

```powershell
Revoke-SmbShareAccess -Name "SoftwareAutorizado" -AccountName "Everyone" -Force
```

#### Paso 4 — Verificar ACL share-level

```powershell
Get-SmbShareAccess -Name "SoftwareAutorizado"

# Name              ScopeName AccountName            AccessControlType AccessRight
# ----              --------- -----------            ----------------- -----------
# SoftwareAutorizado *         JCSP\Soporte-tecnico   Allow             Full
# SoftwareAutorizado *         JCSP\Domain Admins     Allow             Full
```

> 📷 **[CAPTURA: R6_GetSmbShareAccess.png]** — Output del `Get-SmbShareAccess`.

### R6.3.3 Configuración NTFS

Por defecto, las carpetas heredan permisos del padre. Para reforzar:

```powershell
$acl = Get-Acl "C:\Shares\SoftwareAutorizado"

# Remover herencia
$acl.SetAccessRuleProtection($true, $false)

# Permisos otorgados:
# JCSP\Domain Admins → Full Control
$rule1 = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "JCSP\Domain Admins", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow")
$acl.AddAccessRule($rule1)

# JCSP\Soporte-tecnico → Modify (puede agregar/eliminar software)
$rule2 = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "JCSP\Soporte-tecnico", "Modify", "ContainerInherit,ObjectInherit", "None", "Allow")
$acl.AddAccessRule($rule2)

# (Opcional — para usuarios admin del propio servidor)
$rule3 = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "BUILTIN\Administrators", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow")
$acl.AddAccessRule($rule3)

Set-Acl "C:\Shares\SoftwareAutorizado" $acl
```

> ⚠️ **Mejora pendiente**: en la implementación actual, el grupo `Users` aún tiene permisos NTFS de lectura heredados de la raíz del volumen. Se proponen como [9.2 Mejoras](9.2-Mejoras-Propuestas) endurecer NTFS removiendo `Users` para alinear con principio de mínimo privilegio. Aunque el share-level ya bloquea el acceso, defensa en profundidad sugiere alinear ambas capas.

> 📷 **[CAPTURA: R6_NTFS_security_tab.png]** — Pestaña Security del folder, mostrando los permisos.

### R6.3.4 Contenido inicial del share

Como software de prueba para la sustentación se incluye **7-Zip 26.01** (compresor open source):

```powershell
# Asumiendo que el instalador está en el escritorio del admin del DC:
Copy-Item "C:\Users\Administrator\Desktop\7z2601-x64.exe" `
          -Destination "C:\Shares\SoftwareAutorizado\7z2601-x64.exe"
```

Verificación:

```powershell
Get-ChildItem "C:\Shares\SoftwareAutorizado"
# Mode                LastWriteTime         Length Name
# ----                -------------         ------ ----
# -a----        2026-05-18  23:14         1856608 7z2601-x64.exe
```

> 📷 **[CAPTURA: R6_contenido_share.png]** — Listado del directorio `C:\Shares\SoftwareAutorizado` con el instalador.

---

## R6.4 Reglas de firewall asociadas

El acceso SMB requiere que pfSense permita el puerto **TCP 445** desde la LAN hacia SRV-FILES (10.0.64.3):

`Firewall → Rules → LAN`:

| # | Action | Proto | Source | Dest | Port | Description |
|---|---|---|---|---|---|---|
| 4 | ✅ Pass | TCP | LAN net | SERVIDORES net | **445** | SMB desde LAN hacia SERVIDORES |

Adicionalmente, las reglas implícitas en SERVIDORES permiten respuestas establecidas hacia LAN (firewall stateful).

---

## R6.5 Validación funcional

### R6.5.1 Caso 1 — Empleado normal intenta acceder (DEBE FALLAR)

**Procedimiento**: desde PC-Empleado-01, logueado como `JCSP\empleado01`:

```cmd
> dir \\SRV-FILES\SoftwareAutorizado
```

**Resultado observado**:
```
Logon failure: the user has not been granted the requested logon type at this computer.
Access is denied.
```

Alternativamente, abriendo `\\SRV-FILES\SoftwareAutorizado` en File Explorer:

> *Windows cannot access \\SRV-FILES\SoftwareAutorizado*
> *Check the spelling of the name. Otherwise, there might be a problem with your network.*

> 📷 **[CAPTURA: R6_empleado01_acceso_denegado.png]** — Mensaje de access denied al usuario empleado01.

### R6.5.2 Caso 2 — Usuario de soporte accede (DEBE FUNCIONAR)

**Procedimiento**: desde PC-Empleado-01, mediante `RUNAS`:

```cmd
> runas /user:JCSP\soporte01 explorer.exe
```

Se abre un Explorer corriendo como `soporte01`. Allí se navega a `\\SRV-FILES\SoftwareAutorizado`:

**Resultado observado**: listado del share con el archivo `7z2601-x64.exe` visible.

> 📷 **[CAPTURA: R6_soporte01_acceso_OK.png]** — Explorer mostrando el contenido del share.

### R6.5.3 Caso 3 — Soporte técnico instala el software (DEBE FUNCIONAR)

Doble click sobre `7z2601-x64.exe`:

1. UAC aparece pidiendo credenciales (porque `soporte01` no es admin local, **pero** tiene credenciales para elevar). Se ingresan credenciales de un admin del dominio (o de un admin local en este escenario).
2. Wizard de instalación de 7-Zip 26.01 (x64) aparece.
3. Click en "Install".
4. Aparece "7-Zip 26.01 (x64) is installed" con la barra verde llena.

> 📷 **[CAPTURA: R6_7zip_wizard.png]** — Wizard de instalación de 7-Zip abierto.
> 📷 **[CAPTURA: R6_7zip_instalado.png]** — Mensaje "7-Zip 26.01 (x64) is installed".

### R6.5.4 Caso 4 — Empleado normal intenta ejecutar el instalador (DEBE FALLAR)

**Procedimiento**: asumiendo que el empleado obtuviera el `.exe` por otro medio (USB, descarga), intenta ejecutarlo:

1. Doble click en el `.exe`.
2. **SRP (Software Restriction Policy)** bloquea: *"This program is blocked by group policy. For more information, contact your system administrator."*
3. Si SRP fuera evadido (por ejemplo ejecutando desde una ruta no cubierta), **UAC** pediría credenciales de administrador, que `empleado01` no tiene.

Esto demuestra la **defensa en profundidad** del R6 + R5.7:
- **Capa 1 (Red)**: el empleado no llega al share (ACL).
- **Capa 2 (Application Whitelist)**: SRP bloquea ejecución desde rutas de usuario.
- **Capa 3 (Privilegios)**: UAC requiere credenciales admin que el empleado no tiene.

Detalle en [R5 — Sub-política 7](R5-Autenticacion-Centralizada).

> 📷 **[CAPTURA: R6_empleado01_SRP_bloqueado.png]** — Mensaje de SRP bloqueando la ejecución.

---

## R6.6 Capturas de evidencia

| # | Archivo | Descripción |
|---|---|---|
| 1 | `R6_config_share_SoftwareAutorizado.png` | New SMB Share Wizard con grupo Soporte-tecnico |
| 2 | `R6_GetSmbShareAccess.png` | Output de Get-SmbShareAccess |
| 3 | `R6_NTFS_security_tab.png` | Pestaña Security del folder C:\Shares\SoftwareAutorizado |
| 4 | `R6_contenido_share.png` | Listado del share con 7z2601-x64.exe |
| 5 | `R6_empleado01_acceso_denegado.png` | empleado01 recibiendo "Access denied" |
| 6 | `R6_soporte01_acceso_OK.png` | soporte01 viendo el contenido del share |
| 7 | `R6_7zip_wizard.png` | Wizard de instalación abierto por soporte01 |
| 8 | `R6_7zip_instalado.png` | "7-Zip 26.01 (x64) is installed" |
| 9 | `R6_empleado01_SRP_bloqueado.png` | SRP bloqueando ejecución para empleado01 |

---

## R6.7 Preguntas guía del enunciado

> ❓ *"¿Cómo se puede restringir el acceso a un recurso de red compartido (SMB o FTP) a un grupo específico de usuarios del directorio?"*

**Respuesta:** mediante **ACL (Access Control Lists)** que referencian directamente al grupo del directorio. En SMB sobre Windows hay **dos niveles** de ACL:

1. **Share-level permissions** (Get-SmbShareAccess): se aplican cuando un usuario conecta al share. Se configuran con `Grant-SmbShareAccess` o desde el File Server Resource Manager. En este proyecto: `JCSP\Soporte-tecnico → Full Control`, `Everyone → removed`.
2. **NTFS permissions**: se aplican a archivos y carpetas individuales. Más granulares. En este proyecto se aplican equivalentes (`JCSP\Soporte-tecnico → Modify`).

El permiso efectivo es la **intersección** de share-level y NTFS, lo que aplica defensa en profundidad: si una capa se configura mal, la otra protege.

> ❓ *"¿Dónde debe ubicarse este servidor: en la zona de servidores internos o en la DMZ? Justifique."*

**Respuesta:** en la **zona de servidores internos**, por dos razones:
1. **Confidencialidad**: el repositorio contiene software corporativo, potencialmente con valor de propiedad intelectual o configuraciones específicas. Ubicarlo en DMZ lo acerca innecesariamente al borde de Internet.
2. **Acceso restringido**: solo el grupo `Soporte-tecnico` (interno) necesita acceder. No hay justificación para exponerlo a Internet.

Ubicación: **SERVIDORES (10.0.64.0/28)**, accesible solo desde LAN por reglas de firewall.

---

## Referencias

- [1] Microsoft, "Server Message Block (SMB) Protocol Overview," *Microsoft Learn*, 2024.
- [2] Microsoft, "SMB Share Permissions," *Microsoft Learn*, 2024.
- [3] Microsoft, "NTFS Access Control Lists (ACLs)," *Microsoft Learn*, 2024.
- [4] J. Hipsh, *Windows Server Cookbook for File Servers*, O'Reilly, 2022.

---

⬅ [R5 Autenticación Centralizada](R5-Autenticacion-Centralizada) · ➡ [R7 Portal Web Corporativo](R7-Portal-Web-Corporativo)
