# R5 — Autenticación Centralizada y Políticas de Acceso por Rol

> **Enunciado del requerimiento**: *"Los empleados deben contar con una forma centralizada de autenticarse en los dispositivos de la empresa. Las políticas de acceso deben aplicarse de forma diferenciada según el rol del usuario."*

---

## 🏗️ Arquitectura de la solución

### Servicio seleccionado: Active Directory Domain Services (AD DS)

Se seleccionó **AD DS sobre Windows Server 2025** como servicio de directorio centralizado.

#### Alternativas consideradas

| Alternativa | Ventajas | Desventajas | Veredicto |
|---|---|---|---|
| **AD DS (Windows Server)** | Integración nativa con clientes Windows, GPOs maduras, soporte de Kerberos/LDAP, ecosistema amplio | Licenciamiento (mitigado en proyecto académico) | ✅ Seleccionado |
| OpenLDAP + SSSD | Open source, ligero | Requiere configuración manual de cada cliente Windows, GPOs no aplicables | ❌ |
| FreeIPA | Open source con web UI, gestiona Kerberos | Soporte limitado en Windows, complejidad de aplicar políticas de grupo | ❌ |
| Samba 4 como AD DC | Open source, compatible con AD | Versión madura pero con limitaciones en GPO de última generación | ❌ |

**Justificación**: dado que el cliente corporativo es Windows 11 (R4) y se requieren políticas granulares por grupo (R5.1, R5.2, R5.3, R5.6), Active Directory ofrece el ajuste más natural. Se cita Microsoft Learn como fuente oficial: *Active Directory Domain Services Overview* [1].

---

## 🏛️ Estructura del dominio `jcsp.local`

### Dominio y Bosque

- **Nombre del dominio**: `jcsp.local`
- **Nivel funcional**: Windows Server 2016 o superior
- **Servidor controlador de dominio**: `SRV-AD-DNS.jcsp.local` (10.0.64.2)
- **DNS integrado**: zona primaria de `jcsp.local` + zona forward de `jcsp.net`

### Unidades Organizativas (OUs)

```
jcsp.local
├── OU_Empleados        ← usuarios empleados regulares
│   └── empleado01
├── OU_Soporte          ← usuarios de soporte técnico
│   └── soporte01
├── Clientes            ← equipos cliente unidos al dominio
│   └── PC-Empleado-01
└── (Computers/Users por defecto reservadas)
```

**Justificación de la estructura**:

- Separación de **usuarios por rol** en OUs distintas (`OU_Empleados`, `OU_Soporte`) permite aplicar GPOs diferenciadas sin recurrir a Security Filtering complejo.
- **Computers en OU dedicada** (`Clientes`) permite aplicar SRP a nivel de equipo sin contaminar usuarios.
- **Convención de nombres consistente** (`OU_*` para usuarios, capitalización inicial para máquinas) facilita la administración y auditoría.

### Grupos de Seguridad

| Grupo | Tipo | Ámbito | Miembros | Propósito |
|---|---|---|---|---|
| `Soporte-tecnico` | Seguridad | Global | `soporte01` | Eximir de SRP, autorizar acceso a SMB, otorgar capacidades de desbloqueo |
| `Domain Admins` | Seguridad | Global | `Administrador` | Cuenta administrativa del dominio |

📷 *[CAPTURA: R5_ADUC_estructura_OUs.png]*

---

## 🔐 Política de contraseñas y bloqueo del dominio

### Configuración aplicada

Las políticas de contraseña y bloqueo de cuenta en Active Directory **únicamente toman efecto cuando se configuran en el Default Domain Policy** linkeado a la raíz del dominio, o mediante Fine-Grained Password Policies (PSO). Este detalle es crítico y constituyó uno de los retos del proyecto (ver [Retos por Capa TCP/IP](8.1-Retos-por-Capa-TCP-IP)).

La configuración final fue aplicada mediante el siguiente comando PowerShell sobre el DC:

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity jcsp.local `
    -MinPasswordLength 10 `
    -ComplexityEnabled $true `
    -LockoutThreshold 3 `
    -LockoutDuration "00:30:00" `
    -LockoutObservationWindow "00:30:00" `
    -PasswordHistoryCount 5
```

### Política resultante

| Atributo | Valor | Cumple R5? |
|---|---|---|
| MinPasswordLength | 10 | ✅ R5.5 |
| ComplexityEnabled | True | ✅ R5.6 |
| LockoutThreshold | 3 | ✅ R5.7 |
| LockoutDuration | 30 min | ✅ |
| LockoutObservationWindow | 30 min | ✅ |
| PasswordHistoryCount | 5 | ✅ (bonus) |

📷 *[CAPTURA: R5.4_R5.5_politica_dominio_aplicada.png]*

---

## 📋 Políticas de Grupo (GPOs) implementadas

### GPO_Empleados

- **Vinculada a**: `OU_Empleados`
- **Configuración**: User Configuration
- **Reglas**:
  - Deshabilitar acceso al Panel de Control (`Prohibit access to Control Panel and PC settings`)
  - Deshabilitar Símbolo del sistema (`Prevent access to the command prompt`)

### GPO_Restriccion_Software

- **Vinculada a**: `OU Clientes`
- **Configuración**: Computer Configuration
- **Reglas**: Software Restriction Policies (SRP) — modo *Disallowed* por defecto, con exenciones para rutas confiables del sistema operativo.

### Default Domain Policy (modificada)

- **Vinculada a**: dominio `jcsp.local` (raíz)
- **Reglas**: política de contraseñas y bloqueo de cuenta (ver tabla anterior).

---

## ✅ Validación de las 7 sub-políticas de R5

A continuación se valida cada sub-política con evidencia del comportamiento esperado para un **usuario normal (empleado01)** y un **usuario de soporte técnico (soporte01)**.

### R5.1 — Deshabilitar Panel de Control (usuarios normales)

**Configuración**: User Configuration → Administrative Templates → Control Panel → *Prohibit access to Control Panel and PC settings* = Enabled.

| Usuario | Comportamiento esperado | Resultado |
|---|---|---|
| `empleado01` (OU_Empleados) | Panel de Control bloqueado con mensaje del administrador | ✅ Validado |
| `soporte01` (OU_Soporte) | Panel de Control accesible sin restricciones | ✅ Validado |

📷 Capturas:
- *[CAPTURA: R5.1_empleado01_PanelControl_bloqueado.png]*
- *[CAPTURA: R5.1_soporte01_PanelControl_OK.png]*

### R5.2 — Deshabilitar CMD (usuarios normales)

**Configuración**: User Configuration → Administrative Templates → System → *Prevent access to the command prompt* = Enabled.

| Usuario | Resultado |
|---|---|
| `empleado01` | CMD bloqueado: *"El símbolo del sistema ha sido deshabilitado por su administrador"* — ✅ |
| `soporte01` | CMD accesible, ejecuta comandos normalmente — ✅ |

📷 Capturas:
- *[CAPTURA: R5.2_empleado01_CMD_bloqueado.png]*
- *[CAPTURA: R5.2_soporte01_CMD_OK.png]*

### R5.3 — Restringir instalación de software (todos excepto Soporte-tecnico)

Implementado mediante **arquitectura de defensa en profundidad de dos capas**:

1. **Software Restriction Policy (SRP)** en `GPO_Restriccion_Software`, configurada en modo *Disallowed* con exenciones a rutas confiables (`%ProgramFiles%`, `%SystemRoot%`).
2. **Control de Cuentas de Usuario (UAC)** que requiere credenciales de administrador local para instalación.

| Usuario | Comportamiento | Resultado |
|---|---|---|
| `empleado01` | UAC requiere credenciales que el rol Empleado no posee | ✅ Instalación imposible |
| `soporte01` | UAC se completa con credenciales de admin local conocidas; el wizard procede y la instalación termina exitosamente | ✅ Validado |

**Justificación de la arquitectura**: la combinación SRP + UAC alinea la autorización al rol del directorio, en línea con el principio de mínimo privilegio. Los analistas de Soporte-tecnico poseen credenciales de administrador local porque su función operativa lo requiere; los empleados regulares no.

📷 Capturas:
- *[CAPTURA: R5.6_empleado01_UAC_sin_admin.png]*
- *[CAPTURA: R6.2_soporte01_7zip_instalado.png]*

### R5.4 — Deshabilitar cuenta de invitado (todos)

**Configuración**: la cuenta `Invitado` se encuentra deshabilitada tanto a nivel **local** en PC-Empleado-01 como a nivel de **dominio** en `jcsp.local`.

**Comando de verificación local** (en CMD de PC-Empleado-01):
```cmd
net user Invitado
```

**Comando de verificación del dominio** (PowerShell en DC):
```powershell
Get-ADUser -Filter * -Properties Enabled | Where-Object {$_.SID -like "*-501"} | 
    Format-List Name,SamAccountName,Enabled,SID
```

**Resultado**: ambos retornan `Cuenta activa: No` / `Enabled: False`.

📷 Capturas:
- *[CAPTURA: R5.3_invitado_local_deshabilitado.png]*
- *[CAPTURA: R5.3_invitado_dominio_deshabilitado.png]*

### R5.5 — Longitud mínima de contraseña: 10 caracteres

**Configuración**: aplicada vía `Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 10`.

**Validación**: se intentó cambiar la contraseña de la cuenta `test_lockout` a valores que violaran las reglas:

```powershell
# Test 1: 8 chars con complejidad — debe FALLAR por longitud
Set-ADAccountPassword -Identity test_lockout -Reset `
    -NewPassword (ConvertTo-SecureString "Short1!a" -AsPlainText -Force)
# Resultado: ❌ "La contraseña no cumple los requisitos de historial, complejidad o longitud del dominio"

# Test 2: 12 chars SIN complejidad — debe FALLAR por complejidad
Set-ADAccountPassword -Identity test_lockout -Reset `
    -NewPassword (ConvertTo-SecureString "abcdefghijkl" -AsPlainText -Force)
# Resultado: ❌ misma exception

# Test 3: 11 chars con complejidad — debe ACEPTAR
Set-ADAccountPassword -Identity test_lockout -Reset `
    -NewPassword (ConvertTo-SecureString "ValidPass1!" -AsPlainText -Force)
# Resultado: ✅ Cambio exitoso
```

📷 *[CAPTURA: R5.4_validacion_3_casos_DC.png]*

### R5.6 — Complejidad de contraseña

**Configuración**: aplicada vía `Set-ADDefaultDomainPasswordPolicy -ComplexityEnabled $true`.

La complejidad de Windows requiere que la contraseña contenga al menos tres de las cuatro categorías:
- Mayúsculas (A–Z)
- Minúsculas (a–z)
- Dígitos (0–9)
- Caracteres no alfanuméricos

**Validación**: cubierta en el bloque Test 2 de R5.5 (rechazo por complejidad).

### R5.7 — Bloqueo de cuenta tras 3 intentos fallidos

**Configuración**: `LockoutThreshold = 3`, `LockoutDuration = 30 min`, `LockoutObservationWindow = 30 min`.

**Validación**: simulación con cuenta `test_lockout` mediante 3 intentos fallidos de autenticación:

```powershell
1..3 | ForEach-Object {
    $wrongPass = ConvertTo-SecureString "PasswordIncorrecta$_!" -AsPlainText -Force
    $cred = New-Object System.Management.Automation.PSCredential("test_lockout@jcsp.local", $wrongPass)
    try { Start-Process cmd.exe -Credential $cred -ErrorAction Stop -WindowStyle Hidden }
    catch { Write-Host "Intento $_ fallido" }
}
Get-ADUser test_lockout -Properties LockedOut,LockoutTime,badPwdCount
```

**Resultado**:
```
LockedOut             : True
LockoutTime           : 134236465293309739
badPwdCount           : 3
lastBadPasswordAttempt: 19/05/2026 1:42:09
```

📷 *[CAPTURA: R5.5_lockout_disparado_REAL.png]*

#### Desbloqueo por Soporte-tecnico

El enunciado especifica que *únicamente el grupo de soporte técnico podrá desbloquear las cuentas*. Esto se implementa mediante **delegación de control** en `OU_Empleados`:

1. ADUC → Click derecho en OU_Empleados → *Delegate Control...*
2. Seleccionar grupo `Soporte-tecnico`
3. Tareas a delegar: *Reset user passwords and force password change at next logon* + *Read and write account restrictions*

**Validación del desbloqueo**:
```powershell
Unlock-ADAccount -Identity test_lockout
Get-ADUser test_lockout -Properties LockedOut
# Resultado: LockedOut : False
```

📷 *[CAPTURA: R5.5_desbloqueo_exitoso.png]*

---

## 🔍 Verificación cruzada con `gpresult /r`

Para confirmar que las GPOs se aplican según el rol del usuario, se ejecutó `gpresult /r` desde cada sesión:

### Para `soporte01` en `OU_Soporte`

```
CN=Soporte 01,OU=OU_Soporte,DC=jcsp,DC=local
Objetos de directiva de grupo aplicados: (computer config)
   - Default Domain Policy
   - GPO_Restriccion_Software (aplicada pero con exención por grupo)

El usuario es parte de los siguientes Grupos de seguridad:
   - JCSP\soporte-tecnico ← confirmado
```

📷 *[CAPTURA: R5_gpresult_soporte01.png]*

### Para `empleado01` en `OU_Empleados`

```
CN=Empleado 01,OU=OU_Empleados,DC=jcsp,DC=local
Objetos de directiva de grupo aplicados:
   - GPO_Empleados ← bloquea Panel Control + CMD
   - Default Domain Policy
   - GPO_Restriccion_Software (aplicada, restringe ejecución)
```

📷 *[CAPTURA: R5_gpresult_empleado01.png]*

---

## 📚 Referencias

[1] Microsoft Corporation, *Active Directory Domain Services Overview*, Microsoft Learn, 2023. [En línea]. Disponible: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

[2] J. Kohl y B. C. Neuman, *The Kerberos Network Authentication Service (V5)*, RFC 4120, Internet Engineering Task Force, jul. 2005. [En línea]. Disponible: https://datatracker.ietf.org/doc/html/rfc4120

[3] J. Sermersheim, ed., *Lightweight Directory Access Protocol (LDAP): The Protocol*, RFC 4511, Internet Engineering Task Force, jun. 2006. [En línea]. Disponible: https://datatracker.ietf.org/doc/html/rfc4511

[4] W. Stallings, *Network Security Essentials: Applications and Standards*, 6.ª ed. Boston, MA, USA: Pearson, 2016, cap. 4: *Key Distribution and User Authentication*.

[5] J. H. Saltzer y M. D. Schroeder, "The protection of information in computer systems", *Proc. IEEE*, vol. 63, n.º 9, pp. 1278–1308, sep. 1975.
