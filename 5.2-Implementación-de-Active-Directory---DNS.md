# 5.2 Implementación de Active Directory + DNS

Esta página documenta la implementación del **Domain Controller** `SRV-AD-DNS`, el corazón del sistema de autenticación centralizada (R5) y de la resolución de nombres internos (R7).

---

## 5.2.1 Instalación del sistema operativo

### 5.2.1.1 Especificaciones de la VM

| Recurso | Valor |
|---|---|
| Imagen ISO | `Windows_Server_2025_Evaluation_x64.iso` |
| Edición elegida | Windows Server 2025 Standard (Desktop Experience) |
| vCPU | 2 |
| RAM | 4 GB |
| Disco virtual | 60 GB thin-provisioned |
| Adaptador de red | 1 (asignado a **VMnet3** — SERVIDORES) |
| Firmware | UEFI con Secure Boot habilitado |

### 5.2.1.2 Configuración inicial post-instalación

1. **Hostname**: cambio de `WIN-XXXXX` a `SRV-AD-DNS`
   ```powershell
   Rename-Computer -NewName "SRV-AD-DNS" -Restart
   ```

2. **IP estática** (con la VM ya reiniciada):
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.0.64.2 -PrefixLength 28 -DefaultGateway 10.0.64.1
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 127.0.0.1
   Disable-NetAdapterBinding -Name "Ethernet0" -ComponentID ms_tcpip6   # Deshabilita IPv6
   ```

3. **Verificación de conectividad** con pfSense:
   ```powershell
   ping 10.0.64.1   # Debe responder
   ping 8.8.8.8     # Debe responder (NAT desde pfSense)
   ```

> 📷 **[CAPTURA: 5.2_DC_ipconfig_estatico.png]** — `ipconfig /all` mostrando 10.0.64.2/28.

---

## 5.2.2 Promoción a Domain Controller

### 5.2.2.1 Instalación de roles

`Server Manager → Add roles and features`:

- ✅ Active Directory Domain Services (AD DS)
- ✅ DNS Server
- ✅ Group Policy Management (feature)

Equivalente PowerShell:

```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS, GPMC -IncludeManagementTools
```

### 5.2.2.2 Promoción del servidor a DC

```powershell
Import-Module ADDSDeployment

Install-ADDSForest `
  -DomainName "jcsp.local" `
  -DomainNetbiosName "JCSP" `
  -ForestMode "WinThreshold" `
  -DomainMode "WinThreshold" `
  -InstallDns:$true `
  -CreateDnsDelegation:$false `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "PaSSw0rd_DSRM!2026" -AsPlainText -Force) `
  -Force:$true
```

Parámetros relevantes:

| Parámetro | Valor | Justificación |
|---|---|---|
| DomainName | `jcsp.local` | Convención del equipo, terminación `.local` para entornos privados |
| DomainNetbiosName | `JCSP` | Identificador corto, mayúsculas, ≤15 chars |
| ForestMode/DomainMode | WinThreshold (= 2016 functional level) | Compatibilidad amplia, suficiente para los requerimientos |
| InstallDns | true | Aprovecha la integración nativa AD + DNS |
| SafeModeAdministratorPassword | (compleja) | Necesaria para el modo DSRM (Directory Services Restore) |

Tras la promoción, la VM se reinicia automáticamente.

> 📷 **[CAPTURA: 5.2_promocion_DC_completada.png]** — Mensaje final de la promoción exitosa.
> 📷 **[CAPTURA: 5.2_winver_DC.png]** — `winver` mostrando "Windows Server 2025".

### 5.2.2.3 Validación post-promoción

```powershell
# Verifica el rol del servidor
Get-WindowsFeature AD-Domain-Services
# Display Name: Active Directory Domain Services
# Install State: Installed

# Verifica el dominio
Get-ADDomain
# DNSRoot: jcsp.local
# NetBIOSName: JCSP
# ...

# Verifica el bosque
Get-ADForest
# Name: jcsp.local
# ForestMode: Windows2016Forest
```

---

## 5.2.3 Estructura de Unidades Organizativas (OUs)

### 5.2.3.1 Diseño de OUs

```
jcsp.local
└── Clientes
    ├── OU_Empleados        ← cuentas de usuario empleados normales
    └── OU_Soporte          ← cuentas del grupo de soporte técnico
```

### 5.2.3.2 Creación con PowerShell

```powershell
# OU contenedora
New-ADOrganizationalUnit -Name "Clientes" -Path "DC=jcsp,DC=local" `
  -ProtectedFromAccidentalDeletion $true

# Sub-OUs
New-ADOrganizationalUnit -Name "OU_Empleados" -Path "OU=Clientes,DC=jcsp,DC=local" `
  -ProtectedFromAccidentalDeletion $true

New-ADOrganizationalUnit -Name "OU_Soporte" -Path "OU=Clientes,DC=jcsp,DC=local" `
  -ProtectedFromAccidentalDeletion $true
```

> 📷 **[CAPTURA: 5.2_OUs_creadas.png]** — Active Directory Users and Computers mostrando la estructura de OUs.

---

## 5.2.4 Creación de grupos

### 5.2.4.1 Grupo `Soporte-tecnico`

```powershell
New-ADGroup -Name "Soporte-tecnico" `
  -SamAccountName "Soporte-tecnico" `
  -GroupCategory Security `
  -GroupScope Global `
  -DisplayName "Soporte tecnico" `
  -Description "Grupo de analistas de soporte tecnico autorizados" `
  -Path "OU=OU_Soporte,OU=Clientes,DC=jcsp,DC=local"
```

| Atributo | Valor | Justificación |
|---|---|---|
| GroupCategory | Security | Grupos de seguridad pueden recibir permisos; los de Distribución solo sirven para listas de correo |
| GroupScope | Global | Apropiado para un único dominio; visible a través de relaciones de confianza si se agregan más adelante |

---

## 5.2.5 Creación de usuarios de prueba

### 5.2.5.1 Usuario `empleado01`

```powershell
$password = ConvertTo-SecureString "Empleado01!2026" -AsPlainText -Force

New-ADUser -Name "Empleado 01" `
  -SamAccountName "empleado01" `
  -UserPrincipalName "empleado01@jcsp.local" `
  -GivenName "Empleado" -Surname "01" `
  -DisplayName "Empleado 01" `
  -AccountPassword $password `
  -Enabled $true `
  -ChangePasswordAtLogon $false `
  -Path "OU=OU_Empleados,OU=Clientes,DC=jcsp,DC=local"
```

### 5.2.5.2 Usuario `soporte01`

```powershell
$password = ConvertTo-SecureString "Soporte01!2026" -AsPlainText -Force

New-ADUser -Name "Soporte 01" `
  -SamAccountName "soporte01" `
  -UserPrincipalName "soporte01@jcsp.local" `
  -GivenName "Soporte" -Surname "01" `
  -DisplayName "Soporte 01" `
  -AccountPassword $password `
  -Enabled $true `
  -ChangePasswordAtLogon $false `
  -Path "OU=OU_Soporte,OU=Clientes,DC=jcsp,DC=local"

# Agregar al grupo Soporte-tecnico
Add-ADGroupMember -Identity "Soporte-tecnico" -Members "soporte01"
```

### 5.2.5.3 Usuario `test_lockout` (para R5.6)

```powershell
$password = ConvertTo-SecureString "Lockout01!2026" -AsPlainText -Force

New-ADUser -Name "Test Lockout" `
  -SamAccountName "test_lockout" `
  -UserPrincipalName "test_lockout@jcsp.local" `
  -AccountPassword $password `
  -Enabled $true `
  -Path "OU=OU_Empleados,OU=Clientes,DC=jcsp,DC=local"
```

> 📷 **[CAPTURA: 5.2_usuarios_creados.png]** — ADUC mostrando los 3 usuarios.

---

## 5.2.6 Configuración de DNS

### 5.2.6.1 Zona forward para `jcsp.local`

Esta zona se crea **automáticamente** al promover el servidor a DC (integrada con AD).

### 5.2.6.2 Zona forward para `jcsp.net` (portal corporativo)

```powershell
# Crear zona forward
Add-DnsServerPrimaryZone -Name "jcsp.net" -ReplicationScope "Forest"

# Registro A para el apex
Add-DnsServerResourceRecordA -ZoneName "jcsp.net" -Name "@" -IPv4Address "10.0.64.18"

# Registro A para www
Add-DnsServerResourceRecordA -ZoneName "jcsp.net" -Name "www" -IPv4Address "10.0.64.18"
```

### 5.2.6.3 Forwarders externos

`DNS Manager → SRV-AD-DNS → Properties → Forwarders`:

| IP forwarder | Notas |
|---|---|
| 8.8.8.8 | Google Public DNS |
| 1.1.1.1 | Cloudflare DNS |

Equivalente PowerShell:

```powershell
Set-DnsServerForwarder -IPAddress 8.8.8.8, 1.1.1.1
```

### 5.2.6.4 Validación

Desde el propio DC y desde PC-Empleado-01:

```powershell
nslookup jcsp.net
# Response: 10.0.64.18

nslookup www.jcsp.net
# Response: 10.0.64.18

nslookup google.com
# Response: ip publica de google (forward externo)

nslookup SRV-AD-DNS.jcsp.local
# Response: 10.0.64.2
```

> 📷 **[CAPTURA: 5.2_DNS_zonas.png]** — DNS Manager con zonas `jcsp.local` y `jcsp.net`.
> 📷 **[CAPTURA: 5.2_nslookup_validacion.png]** — Resultados de los `nslookup`.

---

## 5.2.7 Configuración de políticas de contraseña en el dominio

> ⚠️ **Reto técnico documentado** (ver [8.1 Retos por capa](8.1-Retos-por-Capa-TCP-IP)): las políticas de password y lockout **solo aplican al dominio si se configuran en la Default Domain Policy o vía Fine-Grained Password Policies**. Una GPO custom linkeada a una OU NO aplica a cuentas de dominio (solo a cuentas locales).

### 5.2.7.1 Modificación de la Default Domain Policy

Vía PowerShell (recomendado, evita errores manuales):

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity jcsp.local `
  -MinPasswordLength 10 `
  -ComplexityEnabled $true `
  -LockoutThreshold 3 `
  -LockoutDuration "00:30:00" `
  -LockoutObservationWindow "00:30:00" `
  -PasswordHistoryCount 5 `
  -MinPasswordAge "1.00:00:00" `
  -MaxPasswordAge "60.00:00:00"
```

Verificación:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

| Política aplicada | Valor |
|---|---|
| MinPasswordLength | 10 |
| ComplexityEnabled | True |
| LockoutThreshold | 3 |
| LockoutDuration | 00:30:00 |
| LockoutObservationWindow | 00:30:00 |
| PasswordHistoryCount | 5 |

> 📷 **[CAPTURA: 5.2_password_policy_dominio.png]** — `Get-ADDefaultDomainPasswordPolicy` con los valores aplicados.

---

## 5.2.8 Configuración de GPOs

> Detalle completo en [R5 - Autenticación Centralizada](R5-Autenticacion-Centralizada).

Se crearon dos GPOs adicionales (independientes de la Default Domain Policy):

| GPO | Linkeada a | Configura |
|---|---|---|
| `GPO_Empleados` | OU `Clientes` | Bloqueo de Panel de Control y CMD para usuarios normales |
| `GPO_Restriccion_Software` | OU `Clientes` | SRP (Software Restriction Policies) con exención al grupo Soporte-tecnico |

```powershell
# Crear las GPOs
New-GPO -Name "GPO_Empleados" -Comment "Bloqueo Panel de Control y CMD"
New-GPO -Name "GPO_Restriccion_Software" -Comment "SRP con excepcion para Soporte-tecnico"

# Vincular a la OU
New-GPLink -Name "GPO_Empleados" -Target "OU=Clientes,DC=jcsp,DC=local"
New-GPLink -Name "GPO_Restriccion_Software" -Target "OU=Clientes,DC=jcsp,DC=local"
```

---

## 5.2.9 Habilitación de RDP en el DC

Para administración remota desde la LAN:

```powershell
# Habilitar RDP
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" `
  -Name "fDenyTSConnections" -Value 0

# Habilitar la regla de firewall de Windows
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

> 📷 **[CAPTURA: 5.2_RDP_habilitado_DC.png]** — Confirmación del cambio en el registro.

---

## 5.2.10 Validación final del DC

### 5.2.10.1 Health check

```powershell
dcdiag /v
```

Salida esperada (resumida):

```
Domain Controller Diagnosis
   Testing server: ...\SRV-AD-DNS
      Starting test: Connectivity
         ......................... SRV-AD-DNS passed test Connectivity
      Starting test: Advertising
         ......................... SRV-AD-DNS passed test Advertising
      Starting test: Replications
         ......................... SRV-AD-DNS passed test Replications
   ...
```

### 5.2.10.2 Eventos críticos

`Event Viewer → Applications and Services Logs → Directory Service`:

- Sin errores en el log durante 24 horas → ✅ Estable

---

## 5.2.11 Exportación de configuración

| Elemento | Método de exportación | Ruta |
|---|---|---|
| **GPOs** | `Backup-GPO -All -Path "C:\Backups\GPO"` | `Configuraciones_PF_RCD_jcsp/AD/GPOs/` |
| **Usuarios y grupos** | `Get-ADUser/Get-ADGroup -Filter * | Export-Csv` | `Configuraciones_PF_RCD_jcsp/AD/ad_users.csv` |
| **Zonas DNS** | `Export-DnsServerZone -Name jcsp.local` | `Configuraciones_PF_RCD_jcsp/AD/DNS/` |

---

## 5.2.12 Capturas resumen

> 📷 **[CAPTURA: 5.2_promocion_DC_completada.png]** — Promoción del DC completada.
> 📷 **[CAPTURA: 5.2_OUs_creadas.png]** — Estructura de OUs.
> 📷 **[CAPTURA: 5.2_usuarios_creados.png]** — Usuarios `empleado01`, `soporte01`, `test_lockout`.
> 📷 **[CAPTURA: 5.2_DNS_zonas.png]** — Zonas `jcsp.local` y `jcsp.net`.
> 📷 **[CAPTURA: 5.2_password_policy_dominio.png]** — Política de password aplicada.
> 📷 **[CAPTURA: 5.2_GPOs_creadas.png]** — GPMC con las GPOs creadas.

---

## Referencias

- [1] Microsoft, "Active Directory Domain Services Overview," *Microsoft Learn*, 2024.
- [2] Microsoft, "Deploy a New Forest Root Domain Using PowerShell," *Microsoft Learn*, 2024.
- [3] Microsoft, "DNS Server PowerShell Module," *Microsoft Learn*, 2024.
- [4] J. Desmond y R. Allen, *Active Directory: Designing, Deploying, and Running Active Directory*, 5.ª ed. O'Reilly, 2013.

---

⬅ [5.1 Implementación pfSense](5.1-Implementacion-pfSense) · ➡ [5.3 Implementación SMB](5.3-Implementacion-SMB)
