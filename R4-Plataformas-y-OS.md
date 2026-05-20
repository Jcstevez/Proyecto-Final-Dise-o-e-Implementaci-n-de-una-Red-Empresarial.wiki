# R4 — Plataforma de Equipos Clientes y Servidores
> **Enunciado del requerimiento:**
> *"Los equipos clientes de los empleados deben correr Windows o Linux. Los servidores pueden correr Windows Server o Linux, según lo que el equipo considere más adecuado para cada servicio. El equipo debe justificar la selección del sistema operativo para cada servidor en su propuesta."*
---

## R4.1 Resumen ejecutivo

✅ **Estado:** Implementado y justificado.

Cada equipo de la infraestructura corre un sistema operativo elegido **para el rol que desempeña**, siguiendo el principio de "el SO correcto para cada función".

| Equipo | Rol | SO seleccionado |
|---|---|---|
| pfSense | Firewall/Router | **pfSense CE 2.7.2** (FreeBSD 14.0) |
| SRV-AD-DNS | Domain Controller + DNS | **Windows Server 2025 Standard** (Eval) |
| SRV-FILES | File Server SMB | **Windows Server 2025 Standard** (Eval) |
| SRV-WEB | Servidor web Nginx | **Kali Linux 2025.2** |
| PC-Empleado-01 | Cliente de empleado | **Windows 11 Pro 24H2** |

Esta página complementa [3.6 Justificación de Sistemas Operativos](3.6-Justificacion-de-Sistemas-Operativos) con foco en la **validación** del requerimiento.

---

## R4.2 Tabla maestra de justificación

### Tabla R4.1 — Justificación condensada

| Equipo | SO elegido | Por qué este SO (1 línea) | Alternativa considerada | Por qué se descartó |
|---|---|---|---|---|
| pfSense | pfSense CE 2.7.2 | Plataforma especializada, GUI madura, integración con Squid/SquidGuard | Linux con iptables, OPNsense, VyOS | Sin GUI integrada o documentación menor |
| SRV-AD-DNS | Windows Server 2025 | AD DS y GPOs son nativos de Windows Server | Samba 4 ADDC | Limitaciones de GPOs y herramientas |
| SRV-FILES | Windows Server 2025 | SMB nativo, ACL granulares con grupos AD | Linux + Samba member server | Configuración más compleja, mayor riesgo de inconsistencia ACL |
| SRV-WEB | Kali Linux 2025.2 | Distribución Debian moderna, familiar al equipo, herramientas de red preinstaladas | Ubuntu Server, Debian 12, Windows IIS | Preferencia del equipo; los demás son técnicamente equivalentes |
| PC-Empleado-01 | Windows 11 Pro 24H2 | Soporta unión a dominio + GPOs (Home no) | Linux Desktop | R5 pide políticas específicas de Windows (Panel Control, CMD) |

---

## R4.3 Validación: cada equipo corre el SO declarado

### R4.3.1 pfSense

`pfSense → Status → Dashboard → System Information`:

```
Name:     pfSense
Version:  2.7.2-RELEASE (amd64) | built on Wed Dec 6 12:34:21 UTC 2023
          FreeBSD 14.0-CURRENT
CPU Type: Intel(R) Core(TM) ...
```

> 📷 **[CAPTURA: R4_pfSense_version.png]** — Dashboard de pfSense mostrando la versión 2.7.2 y kernel FreeBSD 14.

### R4.3.2 SRV-AD-DNS

PowerShell en el DC:

```powershell
PS> Get-ComputerInfo -Property "WindowsProductName","WindowsVersion","OsBuildNumber"

WindowsProductName    : Windows Server 2025 Standard
WindowsVersion        : 24H2
OsBuildNumber         : 26100
```

O abriendo `winver`:

```
Edition: Windows Server 2025 Standard
Version: 24H2 (Build 26100.xxxx)
```

> 📷 **[CAPTURA: R4_DC_winver.png]** — `winver` en SRV-AD-DNS.

### R4.3.3 SRV-FILES

```powershell
PS> Get-ComputerInfo -Property "WindowsProductName","WindowsVersion","OsBuildNumber"
WindowsProductName    : Windows Server 2025 Standard
WindowsVersion        : 24H2
```

> 📷 **[CAPTURA: R4_FILES_winver.png]** — `winver` en SRV-FILES.

### R4.3.4 SRV-WEB

```bash
juanesot@SRV-WEB:~$ uname -a
Linux SRV-WEB 6.9.0-kali3-amd64 #1 SMP PREEMPT_DYNAMIC ... x86_64 GNU/Linux

juanesot@SRV-WEB:~$ cat /etc/os-release
PRETTY_NAME="Kali GNU/Linux Rolling"
NAME="Kali GNU/Linux"
VERSION_ID="2025.2"
VERSION="2025.2"
ID=kali
ID_LIKE=debian
```

> 📷 **[CAPTURA: R4_Kali_uname.png]** — `uname` y `/etc/os-release` en SRV-WEB.

### R4.3.5 PC-Empleado-01

```powershell
PS> Get-ComputerInfo -Property "WindowsProductName","WindowsVersion","OsBuildNumber"
WindowsProductName    : Windows 11 Pro
WindowsVersion        : 24H2
OsBuildNumber         : 26100
```

O `winver`:

```
Edition: Windows 11 Pro
Version: 24H2 (Build 26100.xxxx)
```

> 📷 **[CAPTURA: R4_PC_winver.png]** — `winver` en PC-Empleado-01.

---

## R4.4 Tabla de roles y servicios por SO

### Tabla R4.2 — Mapeo SO → servicios

| SO | Servicios principales | Servicios secundarios | Justificación específica del rol |
|---|---|---|---|
| **pfSense CE (FreeBSD)** | Firewall, NAT, Routing | DHCP, DNS resolver, Squid, SquidGuard | Optimizado para redes; kernel BSD eficiente para forwarding de paquetes |
| **Windows Server 2025** (DC) | AD DS, DNS integrado | GPMC, Server Manager | AD DS es producto core de Microsoft; integración nativa con clientes Windows del dominio |
| **Windows Server 2025** (FS) | File Server, SMB | Server Manager, Remote Desktop | SMB nativo, ACL granulares vía PowerShell/UI |
| **Kali Linux 2025.2** | Nginx, OpenSSL | OpenSSH, UFW | Distribución Debian-based moderna, paquetes Nginx 1.26 disponibles |
| **Windows 11 Pro 24H2** | (cliente, no servicios servidos) | Recibe GPOs, ejecuta apps | Soporte de unión a dominio (no disponible en Home) |

---

## R4.5 ¿Por qué no todo Linux? (Análisis económico futuro)

Si el proyecto escalara a 9 000 + clientes, el costo de licencias Windows sería significativo:

| Concepto | Cantidad | Costo unitario (USD) | Total estimado |
|---|---|---|---|
| Windows Server Standard 2025 (licencia base 16 cores) | 2 servidores | ~1 069 | ~2 138 |
| Windows Server CAL | 9 000 usuarios | ~50 | ~450 000 |
| Windows 11 Pro retail | 9 000 equipos | ~199 | ~1 791 000 |
| **TOTAL aproximado** | | | **~2.24 M USD** |

Una alternativa **fully open source** (Samba 4 + clientes Linux + LDAP) podría reducir esto a costos de implementación + soporte (~50 K-200 K USD), pero introduce:
- Mayor complejidad operativa.
- Curva de aprendizaje para usuarios.
- Riesgo de integración con software empresarial Windows-only.

**Recomendación de mejora futura (sección 9.2):** evaluar híbrido (servidores Linux + clientes Windows existentes) para reducir costos sin disrumpir a los usuarios.

---

## R4.6 ¿Por qué Windows 11 Pro y no Home?

| Característica | Win 11 Home | Win 11 Pro |
|---|---|---|
| Unión a dominio AD | ❌ No soportada | ✅ Soportada |
| Group Policy Editor (gpedit.msc) | ❌ No | ✅ Sí |
| Remote Desktop (como servidor) | ❌ No (solo cliente) | ✅ Sí |
| BitLocker (cifrado de disco) | ⚠️ Limitado | ✅ Completo |
| Hyper-V | ❌ No | ✅ Sí |

R5 exige **autenticación centralizada y políticas por GPO**. Sin unión al dominio (que Home no permite), no se podría cumplir R5. Por tanto, **Win 11 Pro es el mínimo aceptable**.

---

## R4.7 Compatibilidad cruzada validada

Todos los SO conviven sin problemas:

| Caso | Resultado |
|---|---|
| Cliente Win 11 → Servidor Windows (SMB, RDP) | ✅ Compatible |
| Cliente Win 11 → Servidor Kali (SSH, HTTPS) | ✅ Compatible (con cliente OpenSSH nativo de Win 11) |
| Servidor Windows → Internet via pfSense (NAT) | ✅ Compatible (Windows Update funciona) |
| Servidor Kali → Internet via pfSense (NAT) | ✅ Compatible (`apt update` funciona) |
| Resolución DNS desde Kali al DNS de Windows | ✅ Compatible (DNS es protocolo estándar) |

---

## R4.8 Versiones específicas usadas (con captura)

| Equipo | SO | Versión exacta |
|---|---|---|
| pfSense | pfSense CE | **2.7.2-RELEASE (amd64)** |
| SRV-AD-DNS | Windows Server | **2025 Standard, 24H2, Build 26100** |
| SRV-FILES | Windows Server | **2025 Standard, 24H2, Build 26100** |
| SRV-WEB | Kali Linux | **2025.2 (rolling), kernel 6.9** |
| PC-Empleado-01 | Windows 11 | **Pro 24H2, Build 26100** |

---

## R4.9 Capturas resumen

> 📷 **[CAPTURA: R4_pfSense_version.png]** — Versión pfSense.
> 📷 **[CAPTURA: R4_DC_winver.png]** — Win Server 2025 en DC.
> 📷 **[CAPTURA: R4_FILES_winver.png]** — Win Server 2025 en FS.
> 📷 **[CAPTURA: R4_Kali_uname.png]** — Kali Linux 2025.2 en SRV-WEB.
> 📷 **[CAPTURA: R4_PC_winver.png]** — Win 11 Pro 24H2 en PC-Empleado-01.

---

## Referencias

- [1] Microsoft, "Windows Server 2025 Editions Comparison," *Microsoft Learn*, 2025.
- [2] Microsoft, "Windows 11 Pro Comparison with Home," *microsoft.com*, 2024.
- [3] OffSec, *Kali Linux 2025.2 Release Notes*, 2025.
- [4] Netgate, "pfSense 2.7.2 Release Notes," 2023.
- [5] Samba Team, "Samba 4 vs. Active Directory: Limitations and Recommendations," *wiki.samba.org*, 2024.

---

⬅ [R3 Filtrado Web](R3-Filtrado-Web) · ➡ [R5 Autenticación Centralizada](R5-Autenticacion-Centralizada)
