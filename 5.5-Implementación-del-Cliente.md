# 5.5 Implementación del Cliente (PC-Empleado-01)

Esta página documenta la configuración del equipo cliente representativo de un empleado de SurConnect IT Solutions: **Windows 11 Pro 24H2** unido al dominio `jcsp.local`.

---

## 5.5.1 Instalación del sistema operativo

### 5.5.1.1 Especificaciones de la VM

| Recurso | Valor |
|---|---|
| Imagen ISO | `Win11_24H2_Spanish_x64.iso` |
| Edición | Windows 11 **Pro** 24H2 (única edición que soporta dominio) |
| vCPU | 2 |
| RAM | 4 GB |
| Disco virtual | 60 GB thin-provisioned |
| Adaptador de red | 1 (asignado a **VMnet0 — Bridged**, conectado a la red LAN) |
| TPM | Habilitado (vTPM en VMware) |
| Firmware | UEFI con Secure Boot |

### 5.5.1.2 Instalación inicial

- Idioma: Español (Latinoamérica)
- Cuenta inicial: cuenta **local** llamada `Empleado` con contraseña fuerte
  - Razón: se evita explícitamente usar cuenta Microsoft online, que complica la unión a dominio posteriormente.
- Tras instalación → reinicio.

> 📝 **Detalle**: el usuario local `Empleado` queda como **administrador local**. Más adelante, los usuarios del dominio (`empleado01`, `soporte01`) iniciarán sesión como cuentas **estándar** (sin privilegios administrativos locales). El UAC pedirá las credenciales de `Empleado` cuando se requiera elevación.

---

## 5.5.2 Configuración inicial

### 5.5.2.1 Cambio de hostname

```powershell
Rename-Computer -NewName "PC-Empleado-01" -Restart
```

### 5.5.2.2 Configuración de red

El cliente obtiene IP via DHCP del pfSense. Para asegurar la IP esperada (10.0.0.20), se configuró una **reserva DHCP estática por MAC** en pfSense (`Services → DHCP Server → LAN → Static Mappings`).

Validación:

```powershell
PS C:\> ipconfig /all
Ethernet adapter Ethernet0:
   Connection-specific DNS Suffix . : jcsp.local
   IPv4 Address. . . . . . . . . . . : 10.0.0.20
   Subnet Mask . . . . . . . . . . . : 255.255.192.0
   Default Gateway . . . . . . . . . : 10.0.0.1
   DHCP Server . . . . . . . . . . . : 10.0.0.1
   DNS Servers . . . . . . . . . . . : 10.0.64.2 / 8.8.8.8
```

> 📷 **[CAPTURA: 5.5_PC_ipconfig.png]** — `ipconfig /all` en PC-Empleado-01.

### 5.5.2.3 Deshabilitar IPv6

Se deshabilitó IPv6 para evitar conflictos en pruebas de filtrado, DNS y resolución de nombres:

```powershell
Disable-NetAdapterBinding -Name "Ethernet0" -ComponentID ms_tcpip6
```

Justificación: el proyecto no contempla IPv6 (no se asignaron direcciones IPv6 en pfSense ni en el DC), y mantenerlo habilitado generaba consultas DNS innecesarias y *fallbacks* a `link-local fe80::` que confundían los logs.

---

## 5.5.3 Unión al dominio

### 5.5.3.1 Verificar resolución DNS antes de unir

```powershell
PS C:\> nslookup jcsp.local
Server:  UnKnown
Address: 10.0.64.2

Name:    jcsp.local
Addresses: 10.0.64.2

PS C:\> nslookup SRV-AD-DNS.jcsp.local
Name:    SRV-AD-DNS.jcsp.local
Address: 10.0.64.2

PS C:\> Test-NetConnection -ComputerName SRV-AD-DNS.jcsp.local -Port 389
ComputerName     : SRV-AD-DNS.jcsp.local
RemoteAddress    : 10.0.64.2
RemotePort       : 389
TcpTestSucceeded : True
```

### 5.5.3.2 Comando de unión

```powershell
$cred = Get-Credential   # Solicita credencial: JCSP\Administrator
Add-Computer -DomainName "jcsp.local" -Credential $cred -Restart
```

Tras el reinicio, en la pantalla de login aparece la opción "Otro usuario" o "Inicio de sesión de red", desde donde se puede acceder con `JCSP\empleado01` o `JCSP\soporte01`.

### 5.5.3.3 Validación de unión

```powershell
PS C:\> (Get-WmiObject Win32_ComputerSystem).Domain
jcsp.local

PS C:\> systeminfo | findstr /B "Domain"
Domain:                jcsp.local

PS C:\> whoami
jcsp\empleado01     # cuando se inicia sesión con la cuenta del dominio
```

> 📷 **[CAPTURA: 5.5_PC_join_dominio.png]** — Propiedades del sistema mostrando dominio `jcsp.local`.

---

## 5.5.4 Ubicación del cliente en el AD

El equipo `PC-Empleado-01` aparece automáticamente en el contenedor `Computers` del DC. Se **movió** manualmente a la OU `Clientes` para que reciba las GPOs correspondientes:

```powershell
# Ejecutar en el DC (SRV-AD-DNS):
Get-ADComputer "PC-Empleado-01" | `
  Move-ADObject -TargetPath "OU=Clientes,DC=jcsp,DC=local"
```

Verificación:

```powershell
Get-ADComputer "PC-Empleado-01" -Properties DistinguishedName | Format-List DistinguishedName
# DistinguishedName : CN=PC-Empleado-01,OU=Clientes,DC=jcsp,DC=local
```

---

## 5.5.5 Aplicación de GPOs

Tras la unión al dominio y el primer logon de un usuario, las GPOs vinculadas a la OU `Clientes` se aplican automáticamente. Para forzar la actualización inmediata:

```powershell
gpupdate /force
```

Salida esperada:

```
Updating policy...

Computer Policy update has completed successfully.
User Policy update has completed successfully.
```

### 5.5.5.1 Verificación de GPOs aplicadas

```powershell
gpresult /r
```

Salida (extracto):

```
USER SETTINGS
--------------
   CN=Empleado 01,OU=OU_Empleados,OU=Clientes,DC=jcsp,DC=local
   Last time Group Policy was applied: 18/05/2026 23:14:33
   Group Policy was applied from:      SRV-AD-DNS.jcsp.local

   Applied Group Policy Objects
   -----------------------------
        GPO_Empleados
        GPO_Restriccion_Software
        Default Domain Policy
```

### 5.5.5.2 Exportar el reporte de GPO

```powershell
gpresult /h C:\Reports\gpresult_empleado01.html
gpresult /r > C:\Reports\gpresult_empleado01.txt
```

> 📷 **[CAPTURA: 5.5_gpresult_empleado01.png]** — `gpresult /r` mostrando las GPOs aplicadas.

---

## 5.5.6 Cuentas de prueba y cambio de sesión

### 5.5.6.1 Para probar como empleado normal

Login: `JCSP\empleado01` / contraseña `Empleado01!2026`.

Validación de identidad:

```powershell
PS C:\> whoami
jcsp\empleado01

PS C:\> whoami /groups | findstr -i "Domain"
JCSP\Domain Users    Group ...
```

### 5.5.6.2 Para probar como soporte técnico

Login: `JCSP\soporte01` / contraseña `Soporte01!2026`.

Validación:

```powershell
PS C:\> whoami
jcsp\soporte01

PS C:\> whoami /groups | findstr -i "soporte"
JCSP\Soporte-tecnico    Group ...
```

### 5.5.6.3 Ejecutar comandos como otro usuario sin cerrar sesión

Útil para pruebas rápidas (en lugar de cerrar sesión y volver a entrar):

```powershell
# Como empleado01, abrir Explorer hacia el share intentando como soporte01
runas /user:JCSP\soporte01 "explorer.exe \\SRV-FILES\SoftwareAutorizado"
```

Este patrón se usa intensivamente en las pruebas de R5 y R6.

---

## 5.5.7 Configuración de Edge para el portal web

Por defecto, Edge muestra advertencia ante el certificado autofirmado de `jcsp.net`. Existen dos opciones:

| Opción | Descripción | Aplicada en este proyecto |
|---|---|---|
| **A. Aceptar manualmente la advertencia** | El usuario hace clic en "Avanzado → Continuar de todos modos" | ✅ Sí (suficiente para la demo) |
| **B. Importar el certificado al *Trusted Root CA* del cliente vía GPO** | El admin distribuye el certificado como confiable, eliminando la advertencia | ❌ No (mejora propuesta, ver 9.2) |

Para el video y la sustentación, se aceptó la advertencia manualmente.

---

## 5.5.8 Validación de salida a Internet con filtrado

Pruebas desde Edge en `PC-Empleado-01` con sesión de `empleado01`:

| Sitio | Resultado esperado | Mensaje del navegador |
|---|---|---|
| `https://www.google.com` | ✅ Carga | Página normal |
| `https://jcsp.net` | ✅ Carga (tras aceptar cert) | Portal corporativo |
| `https://www.playboy.com` | ❌ Bloqueado | `ERR_TUNNEL_CONNECTION_FAILED` |
| `https://www.xvideos.com` | ❌ Bloqueado | `ERR_TUNNEL_CONNECTION_FAILED` |

> 📷 **[CAPTURA: R3_navegador_bloqueado_xvideos.png]** — Mensaje de bloqueo en Edge.

Detalle del mecanismo en [R3 - Filtrado Web](R3-Filtrado-Web).

---

## 5.5.9 Configuración del proxy en el cliente

Para que el filtrado de Squid funcione, el cliente debe enviar su tráfico HTTP/HTTPS a través del proxy. Existen dos modos:

### 5.5.9.1 Modo transparente (preferido)

Squid se configura en pfSense en **modo transparente**: el firewall redirige automáticamente todo el tráfico TCP/80 y TCP/443 desde la LAN al proxy, **sin necesidad de configurar el navegador**.

> ✅ **Modo elegido**: transparente. Más simple para el usuario final, más resistente a evasión.

### 5.5.9.2 Modo explícito (alternativa)

Si se quisiera proxy explícito:

```
Settings → Network & Internet → Proxy → Manual proxy setup:
  Address: 10.0.0.1
  Port: 3128
```

Esta configuración se podría distribuir via GPO (`User Configuration → Preferences → Control Panel Settings → Internet Settings`).

> 📝 **Razón de elegir transparente**: en el modo explícito, un usuario administrador local podría desactivar el proxy. En modo transparente, todo el tráfico **debe** pasar por pfSense, no hay forma de eludirlo desde el cliente.

---

## 5.5.10 Cuentas locales remanentes

| Cuenta local | Estado | Propósito |
|---|---|---|
| `Empleado` | ✅ Habilitada (admin local) | Permite UAC para instalación de software por personal autorizado |
| `Administrator` (built-in) | ❌ Deshabilitada por defecto | Práctica estándar de Windows desde Vista |
| `Guest` (built-in) | ❌ Deshabilitada (R5.3) | Comprobado en sección R5 |

```powershell
PS C:\> Get-LocalUser

Name           Enabled Description
----           ------- -----------
Administrator  False   ...
DefaultAccount False   ...
Empleado       True    Cuenta local de administracion
Guest          False   ...   <-- Validar deshabilitada para R5.3
WDAGUtilityAccount False ...
```

---

## 5.5.11 Capturas resumen

> 📷 **[CAPTURA: 5.5_PC_winver.png]** — Win11 Pro 24H2.
> 📷 **[CAPTURA: 5.5_PC_ipconfig.png]** — Configuración de red.
> 📷 **[CAPTURA: 5.5_PC_join_dominio.png]** — Unido al dominio.
> 📷 **[CAPTURA: 5.5_gpresult_empleado01.png]** — GPOs aplicadas.
> 📷 **[CAPTURA: 5.5_gpresult_soporte01.png]** — GPOs aplicadas con soporte01.
> 📷 **[CAPTURA: 5.5_local_users.png]** — Cuentas locales y estado.

---

## Referencias

- [1] Microsoft, "Add computer to domain with PowerShell," *Microsoft Learn*, 2024.
- [2] Microsoft, "Group Policy Tools — gpresult, gpupdate," *Microsoft Learn*, 2024.
- [3] Microsoft, "Windows 11 Pro edition comparison," *microsoft.com*, 2024.

---

⬅ [5.4 Implementación Web](5.4-Implementacion-Web) · ➡ [R1 Segmentación de Red](R1-Segmentacion-de-Red)
