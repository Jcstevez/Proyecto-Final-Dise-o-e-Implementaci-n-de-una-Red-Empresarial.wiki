# 5.3 Implementación del Servidor SMB (SRV-FILES)

Esta página documenta la implementación de `SRV-FILES`, el servidor de archivos que aloja el **repositorio de software autorizado** (R6) accesible vía SMB únicamente al grupo `Soporte-tecnico`.

---

## 5.3.1 Instalación del sistema operativo

### 5.3.1.1 Especificaciones de la VM

| Recurso | Valor |
|---|---|
| Imagen ISO | `Windows_Server_2025_Evaluation_x64.iso` |
| Edición | Windows Server 2025 Standard (Desktop Experience) |
| vCPU | 2 |
| RAM | 4 GB |
| Disco virtual | 60 GB thin-provisioned |
| Adaptador de red | 1 (VMnet3 — SERVIDORES) |

### 5.3.1.2 Configuración inicial

1. **Hostname**:
   ```powershell
   Rename-Computer -NewName "SRV-FILES" -Restart
   ```

2. **IP estática**:
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.0.64.3 -PrefixLength 28 -DefaultGateway 10.0.64.1
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.0.64.2
   Disable-NetAdapterBinding -Name "Ethernet0" -ComponentID ms_tcpip6
   ```

3. **Verificación de conectividad** con el DC:
   ```powershell
   ping 10.0.64.2                          # DC responde
   Test-NetConnection -ComputerName SRV-AD-DNS -Port 389   # LDAP responde
   nslookup jcsp.local                     # DNS responde
   ```

> 📷 **[CAPTURA: 5.3_FILES_ipconfig.png]** — `ipconfig /all` en SRV-FILES.

---

## 5.3.2 Unión al dominio jcsp.local

```powershell
$cred = Get-Credential   # Solicita credenciales de Domain Admin
Add-Computer -DomainName "jcsp.local" -Credential $cred -Restart
```

Tras el reinicio, SRV-FILES forma parte del dominio. Validación:

```powershell
(Get-WmiObject Win32_ComputerSystem).Domain
# Output: jcsp.local

(Get-WmiObject Win32_ComputerSystem).PartOfDomain
# Output: True
```

> 📷 **[CAPTURA: 5.3_FILES_join_dominio.png]** — Properties de "This PC" mostrando dominio `jcsp.local`.

---

## 5.3.3 Instalación del rol File Server

`Server Manager → Add roles and features → File and Storage Services → File Server`

O por PowerShell:

```powershell
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
```

> 📝 **Nota.** El rol `File Server` está habilitado por defecto en Windows Server 2025 al instalar la edición Standard con experiencia de escritorio. Esta instalación es por consistencia documental.

---

## 5.3.4 Creación del directorio y carpeta compartida

### 5.3.4.1 Crear el directorio en disco

```powershell
New-Item -ItemType Directory -Path "C:\Shares\SoftwareAutorizado" -Force
```

### 5.3.4.2 Crear el SMB share

```powershell
New-SmbShare -Name "SoftwareAutorizado" `
  -Path "C:\Shares\SoftwareAutorizado" `
  -FullAccess "JCSP\Domain Admins" `
  -FullAccess "JCSP\Soporte-tecnico" `
  -Description "Repositorio de software autorizado por TI" `
  -EncryptData $true
```

Parámetros relevantes:

| Parámetro | Valor | Justificación |
|---|---|---|
| FullAccess | `JCSP\Soporte-tecnico` | Solo el grupo de soporte tiene acceso completo (R6) |
| FullAccess | `JCSP\Domain Admins` | Administradores siempre tienen acceso por convención |
| EncryptData | $true | SMB 3.1.1 con cifrado en tránsito |

> ⚠️ **Detalle crítico.** El share NO incluye `Everyone` ni `Authenticated Users`. Esto significa que `empleado01`, aunque sea un usuario válido del dominio, **no puede ver ni listar el contenido** del share.

### 5.3.4.3 Eliminar `Everyone` si quedó por defecto

En algunas configuraciones, Windows agrega `Everyone` automáticamente. Se removió explícitamente:

```powershell
Revoke-SmbShareAccess -Name "SoftwareAutorizado" -AccountName "Everyone" -Force
```

### 5.3.4.4 Validar permisos del share

```powershell
Get-SmbShareAccess -Name "SoftwareAutorizado" | Format-Table -AutoSize
```

Salida esperada:

```
Name                ScopeName Status  AccountName              AccessControlType AccessRight
----                --------- ------  -----------              ----------------- -----------
SoftwareAutorizado  *         Online  JCSP\Soporte-tecnico    Allow             Full
SoftwareAutorizado  *         Online  JCSP\Domain Admins      Allow             Full
```

> 📷 **[CAPTURA: 5.3_smb_share_access.png]** — Salida de `Get-SmbShareAccess`.

---

## 5.3.5 Permisos NTFS del directorio

Los permisos SMB (share-level) son **una primera capa**; los permisos NTFS (file-system-level) son la segunda capa. El **permiso efectivo** es la intersección de ambos.

### 5.3.5.1 Aplicar ACL NTFS

```powershell
$acl = Get-Acl "C:\Shares\SoftwareAutorizado"

# Quitar herencia y limpiar entradas heredadas
$acl.SetAccessRuleProtection($true, $false)
$acl.Access | ForEach-Object { $acl.RemoveAccessRule($_) | Out-Null }

# Agregar Domain Admins → Full Control
$rule1 = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "JCSP\Domain Admins",
  "FullControl",
  "ContainerInherit,ObjectInherit",
  "None",
  "Allow")
$acl.AddAccessRule($rule1)

# Agregar Soporte-tecnico → Modify
$rule2 = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "JCSP\Soporte-tecnico",
  "Modify",
  "ContainerInherit,ObjectInherit",
  "None",
  "Allow")
$acl.AddAccessRule($rule2)

# Agregar SYSTEM → Full Control (necesario para servicios y backups)
$rule3 = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "NT AUTHORITY\SYSTEM",
  "FullControl",
  "ContainerInherit,ObjectInherit",
  "None",
  "Allow")
$acl.AddAccessRule($rule3)

Set-Acl "C:\Shares\SoftwareAutorizado" $acl
```

### 5.3.5.2 Validar ACL NTFS

```powershell
(Get-Acl "C:\Shares\SoftwareAutorizado").Access | Format-Table IdentityReference, FileSystemRights, AccessControlType -AutoSize
```

Salida esperada:

```
IdentityReference         FileSystemRights AccessControlType
-----------------         ---------------- -----------------
JCSP\Domain Admins        FullControl      Allow
JCSP\Soporte-tecnico      Modify           Allow
NT AUTHORITY\SYSTEM       FullControl      Allow
```

> ⚠️ **Hallazgo identificado para mejora** (sección 9.2): durante la implementación se observó que un grupo `Users` por defecto otorga lectura sobre el directorio. **Se removió** mediante `SetAccessRuleProtection($true, $false)`. Si se omite este paso, los usuarios normales podrían leer (no escribir) el contenido. Para producción, el endurecimiento adicional sería remover incluso `Authenticated Users` si la VM no lo requiere para otros servicios.

> 📷 **[CAPTURA: 5.3_ntfs_acl.png]** — Properties → Security del directorio mostrando los 3 ACEs.

---

## 5.3.6 Colocar el instalador de software de prueba

El requerimiento R6 pide al menos un instalador en el share para demostrar el funcionamiento. Se utilizó el instalador oficial de **7-Zip 26.01 (x64)**, descargado desde https://www.7-zip.org/.

```powershell
Copy-Item -Path "C:\Users\Administrator\Downloads\7z2601-x64.exe" `
  -Destination "C:\Shares\SoftwareAutorizado\7z2601-x64.exe"
```

Justificación de la elección:
- Software **legítimo, gratuito y popular** en entornos empresariales (compresión/descompresión de archivos).
- Tamaño pequeño (~1.5 MB), instalación rápida durante la demo.
- Requiere elevación (UAC), lo que sirve para validar R5.7 (restricción de instalación).

> 📷 **[CAPTURA: 5.3_share_contenido.png]** — Explorer mostrando `\\SRV-FILES\SoftwareAutorizado\7z2601-x64.exe`.

---

## 5.3.7 Habilitación de RDP

Para administración remota desde la LAN:

```powershell
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" `
  -Name "fDenyTSConnections" -Value 0

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

> 📷 **[CAPTURA: 5.3_RDP_habilitado_FILES.png]** — Confirmación del cambio.

---

## 5.3.8 Pruebas de acceso desde PC-Empleado-01

### 5.3.8.1 Prueba negativa: `empleado01` NO puede acceder

Iniciando sesión en PC-Empleado-01 como `JCSP\empleado01`:

```powershell
# Listar contenido del share (debe fallar)
PS> Get-ChildItem \\SRV-FILES\SoftwareAutorizado
Get-ChildItem : Access is denied
   ...
```

O bien al abrir Explorer y navegar a `\\SRV-FILES\SoftwareAutorizado`:

```
\\SRV-FILES\SoftwareAutorizado is not accessible.
You might not have permission to use this network resource. Contact the administrator of this server to find out if you have access permissions.
Access is denied.
```

> 📷 **[CAPTURA: R6.1_SMB_acceso_denegado_empleado01.png]** — Explorer mostrando "Access denied" como `empleado01`.

### 5.3.8.2 Prueba positiva: `soporte01` SÍ puede acceder

Mediante `runas` o cambio de sesión a `soporte01`:

```powershell
PS> Get-ChildItem \\SRV-FILES\SoftwareAutorizado

    Directory: \\SRV-FILES\SoftwareAutorizado

Mode                LastWriteTime    Length Name
----                -------------    ------ ----
-a----        15/05/2026  14:32   1572864 7z2601-x64.exe
```

> 📷 **[CAPTURA: R6.1_SMB_listado_soporte01.png]** — Listado del share como `soporte01`.

### 5.3.8.3 Validación adicional: el share aparece pero no se puede listar

Interesante observación: incluso con `Net View`, `empleado01` NO ve el share porque las **ACL share-level** lo ocultan:

```powershell
# Como empleado01:
PS> net view \\SRV-FILES
System error 5 has occurred.
Access is denied.

# Como soporte01:
PS> net view \\SRV-FILES
Shared resources at \\SRV-FILES
Share name           Type   Used as  Comment
-------------------------------------------------------------------------------
SoftwareAutorizado   Disk            Repositorio de software autorizado por TI
The command completed successfully.
```

---

## 5.3.9 Pruebas avanzadas (R6.2 — ejecución de instalador)

Detalle completo en [R6 - Distribución de Software](R6-Distribucion-de-Software).

Resumen:

| Caso | Resultado |
|---|---|
| `empleado01` ejecuta `7z2601-x64.exe` desde el share | ❌ Acceso negado al share antes del UAC |
| `soporte01` ejecuta `7z2601-x64.exe` desde el share | ✅ UAC se eleva con `.\Empleado` (admin local), instalación completa exitosa |

---

## 5.3.10 Exportación de configuración

| Elemento | Comando | Ubicación |
|---|---|---|
| Lista de shares | `Get-SmbShare \| Export-Csv` | `Configuraciones_PF_RCD_jcsp/SMB/shares.csv` |
| ACL del share | `Get-SmbShareAccess -Name SoftwareAutorizado \| Export-Csv` | `Configuraciones_PF_RCD_jcsp/SMB/share_acl.csv` |
| ACL NTFS | `(Get-Acl ...).Access \| Export-Csv` | `Configuraciones_PF_RCD_jcsp/SMB/ntfs_acl.csv` |

---

## 5.3.11 Capturas resumen

> 📷 **[CAPTURA: 5.3_FILES_ipconfig.png]** — IP del servidor.
> 📷 **[CAPTURA: 5.3_FILES_join_dominio.png]** — Servidor en el dominio.
> 📷 **[CAPTURA: 5.3_smb_share_access.png]** — Permisos SMB.
> 📷 **[CAPTURA: 5.3_ntfs_acl.png]** — Permisos NTFS.
> 📷 **[CAPTURA: 5.3_share_contenido.png]** — Contenido del share.
> 📷 **[CAPTURA: R6.1_SMB_acceso_denegado_empleado01.png]** — empleado01 denegado.
> 📷 **[CAPTURA: R6.1_SMB_listado_soporte01.png]** — soporte01 listando.

---

## Referencias

- [1] Microsoft, "Server Message Block (SMB) Overview," *Microsoft Learn*, 2024.
- [2] Microsoft, "New-SmbShare PowerShell cmdlet documentation," *Microsoft Learn*, 2024.
- [3] Microsoft, "NTFS Access Control Lists," *Microsoft Learn*, 2024.

---

⬅ [5.2 Implementación AD + DNS](5.2-Implementacion-AD-DNS) · ➡ [5.4 Implementación Web](5.4-Implementacion-Web)
