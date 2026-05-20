# R2 — Control de Acceso a los Recursos
> **Enunciado del requerimiento:**
> *"La administración de los servidores debe realizarse exclusivamente a través de protocolos seguros: SSH para servidores Linux y RDP para servidores Windows. Queda prohibido el uso de otras herramientas de acceso remoto como TeamViewer, AnyDesk o similares. El dispositivo de control de acceso debe garantizar el cumplimiento de esta política."*

---

## R2.1 Resumen ejecutivo

✅ **Estado:** Implementado y validado.

El acceso administrativo a los servidores está restringido **exclusivamente** a:
- **SSH (TCP/22)** para SRV-WEB (Kali Linux).
- **RDP (TCP/3389)** para SRV-AD-DNS y SRV-FILES (Windows Server).

Todos los demás protocolos de acceso remoto (Telnet, VNC, FTP-admin, TeamViewer, AnyDesk, RDP no autorizado desde otras zonas) están **bloqueados explícitamente** en pfSense.

---

## R2.2 ¿En qué capa del modelo TCP/IP se aplica?

R2 opera en la **capa de transporte (capa 4)** del modelo TCP/IP. El firewall pfSense filtra por **puerto TCP/UDP de destino**, lo que constituye filtrado de capa 4.

Si se quisiera análisis más profundo (por ejemplo, detectar VNC corriendo sobre el puerto 22, o tunneling), se requeriría inspección de capa 7 (DPI/IDS), lo cual está fuera del alcance del proyecto.

---

## R2.3 Implementación en pfSense

### R2.3.1 Reglas explícitas de permiso

Las únicas reglas que permiten administración remota a servidores se ubican en `Firewall → Rules → LAN`:

| # | Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|---|
| A | **Pass** | TCP | LAN net | 10.0.64.2 (SRV-AD-DNS) | 3389 | RDP a DC |
| B | **Pass** | TCP | LAN net | 10.0.64.3 (SRV-FILES) | 3389 | RDP a FS |
| C | **Pass** | TCP | LAN net | 10.0.64.18 (SRV-WEB) | 22 | SSH a Web |

### R2.3.2 Reglas explícitas de bloqueo (defensa en profundidad)

Aunque pfSense por defecto bloquea lo que no se permite explícitamente, se agregaron reglas **explícitas de bloqueo** para protocolos comunes de acceso remoto no autorizado, **con logging activado**, para registrar intentos de uso:

| # | Acción | Protocolo | Origen | Destino | Puertos | Descripción |
|---|---|---|---|---|---|---|
| 1 | **Block (log)** | TCP | Any | Any | 23 | Telnet — protocolo inseguro |
| 2 | **Block (log)** | TCP | Any | Any | 5900-5999 | VNC (rango común) |
| 3 | **Block (log)** | TCP | Any | Any | 5938 | TeamViewer |
| 4 | **Block (log)** | TCP | Any | Any | 7070 | AnyDesk |
| 5 | **Block (log)** | TCP | Any | Any | 21, 20 | FTP (inseguro, no autorizado) |
| 6 | **Block (log)** | TCP | LAN net | 10.0.64.0/28 | Any (excepto reglas A, B previas) | Bloquea cualquier otro acceso a SERVIDORES |
| 7 | **Block (log)** | TCP | LAN net | 10.0.64.16/28 | Any (excepto regla C previa) | Bloquea cualquier otro acceso a DMZ |

> 📷 **[CAPTURA: R2_firewall_rules_acceso_remoto.png]** — Pestaña LAN de Firewall Rules con las reglas de R2.

---

## R2.4 Habilitación de los protocolos en los servidores

### R2.4.1 RDP en SRV-AD-DNS y SRV-FILES

En cada servidor Windows:

```powershell
# Habilitar RDP en el registro
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" `
  -Name "fDenyTSConnections" -Value 0

# Habilitar la regla de firewall local (Windows Defender)
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# Verificar el servicio
Get-Service TermService
# Status: Running

# Verificar que está escuchando en 3389
Get-NetTCPConnection -LocalPort 3389 -State Listen
# LocalAddress: 0.0.0.0, LocalPort: 3389
```

> 📷 **[CAPTURA: R2_RDP_habilitado_DC.png]** — Configuración RDP en SRV-AD-DNS.
> 📷 **[CAPTURA: R2_RDP_habilitado_FILES.png]** — Configuración RDP en SRV-FILES.

### R2.4.2 SSH en SRV-WEB

En Kali Linux:

```bash
sudo systemctl enable ssh --now

# Hardening básico (extracto de /etc/ssh/sshd_config):
# Port 22
# PermitRootLogin no
# PasswordAuthentication yes
# AllowUsers juanesot
# MaxAuthTries 3

sudo systemctl restart ssh
sudo systemctl status ssh
# active (running)

# Verificar que está escuchando
sudo ss -tlnp | grep :22
# LISTEN 0 128 *:22 *:* users:(("sshd",pid=...))
```

> 📷 **[CAPTURA: R2_SSH_habilitado_SRV-WEB.png]** — SSH escuchando en SRV-WEB.

---

## R2.5 Pruebas funcionales

### R2.5.1 ✅ Test positivo — RDP desde LAN al DC

Desde PC-Empleado-01 con sesión administrativa:

```
Run → mstsc → Computer: 10.0.64.2 → Connect
```

| Resultado | Observación |
|---|---|
| ✅ Se establece conexión RDP | La pantalla de login del servidor aparece |
| ✅ Login con `JCSP\Administrator` exitoso | Sesión RDP funcional |
| ✅ Dentro de la sesión: `hostname` retorna `SRV-AD-DNS` | Confirma servidor correcto |

> 📷 **[CAPTURA: R2_RDP_LAN_a_DC.png]** — Sesión RDP activa al DC.

### R2.5.2 ✅ Test positivo — RDP desde LAN al FS

Mismo procedimiento, IP destino `10.0.64.3`.

> 📷 **[CAPTURA: R2_RDP_LAN_a_FILES.png]** — Sesión RDP activa al FS.

### R2.5.3 ✅ Test positivo — SSH desde LAN al SRV-WEB

Desde PC-Empleado-01:

```powershell
PS C:\> ssh juanesot@10.0.64.18
juanesot@10.0.64.18's password: ********
Linux SRV-WEB 6.9.0-kali ...
juanesot@SRV-WEB:~$ hostname
SRV-WEB
juanesot@SRV-WEB:~$ ip -4 addr show eth0 | grep inet
    inet 10.0.64.18/28 ...
juanesot@SRV-WEB:~$ whoami
juanesot
juanesot@SRV-WEB:~$ exit
```

> 📷 **[CAPTURA: R2_SSH_LAN_a_SRV-WEB_exitoso.png]** — Sesión SSH funcionando.
> 📷 **[CAPTURA: R2_SRV-WEB_identidad_red.png]** — Identidad de red de SRV-WEB.

### R2.5.4 ❌ Test negativo — Telnet bloqueado

```powershell
PS C:\> Test-NetConnection 10.0.64.2 -Port 23
ComputerName     : 10.0.64.2
RemotePort       : 23
TcpTestSucceeded : False
PingSucceeded    : True
```

Telnet ni siquiera completa el three-way handshake.

> 📷 **[CAPTURA: R2_telnet_bloqueado.png]** — Test-NetConnection en Telnet fallando.

### R2.5.5 ❌ Test negativo — VNC bloqueado

```powershell
PS C:\> Test-NetConnection 10.0.64.2 -Port 5900
TcpTestSucceeded : False
```

### R2.5.6 ❌ Test negativo — RPC dinámico bloqueado (granularidad de mínimo privilegio)

Durante las pruebas se observó que **incluso RPC dinámico (puerto 1722 en el caso de la prueba) entre LAN y SERVIDORES está bloqueado**, lo cual es evidencia de que las reglas de pfSense aplican mínimo privilegio:

```powershell
PS C:\> Test-NetConnection 10.0.64.2 -Port 1722
TcpTestSucceeded : False
```

Esto se documenta como **hallazgo positivo**: confirma que la política no es "abrir todo y bloquear lo malo", sino "bloquear todo y abrir solo lo esencial".

> 📷 **[CAPTURA: R2_RPC_1722_bloqueado.png]** — Bloqueo de RPC dinámico.

### R2.5.7 Matriz consolidada de protocolos por servidor

| Servidor | Puerto | Protocolo | Origen | Resultado |
|---|---|---|---|---|
| SRV-AD-DNS | 3389 | RDP | LAN | ✅ Permitido |
| SRV-AD-DNS | 22 | SSH | LAN | ❌ Bloqueado (no es servidor Linux) |
| SRV-AD-DNS | 23 | Telnet | LAN | ❌ Bloqueado |
| SRV-AD-DNS | 5900 | VNC | LAN | ❌ Bloqueado |
| SRV-AD-DNS | 21 | FTP | LAN | ❌ Bloqueado |
| SRV-FILES | 3389 | RDP | LAN | ✅ Permitido |
| SRV-FILES | 22 | SSH | LAN | ❌ Bloqueado |
| SRV-WEB | 22 | SSH | LAN | ✅ Permitido |
| SRV-WEB | 3389 | RDP | LAN | ❌ Bloqueado (no es servidor Windows) |
| SRV-WEB | 23 | Telnet | LAN | ❌ Bloqueado |
| SRV-WEB | 5900 | VNC | LAN | ❌ Bloqueado |

> 📷 **[CAPTURA: R2_matriz_DC.png]** — Capturas combinadas de tests al DC.
> 📷 **[CAPTURA: R2_matriz_FILES.png]** — Capturas combinadas de tests al FS.
> 📷 **[CAPTURA: R2_matriz_WEB.png]** — Capturas combinadas de tests al SRV-WEB.

---

## R2.6 Validación adicional: logs de pfSense

Los intentos bloqueados quedan registrados:

`pfSense → Status → System Logs → Firewall → Normal View`

Ejemplo de log:

```
May 18 23:15:08  Block  LAN  TCP  10.0.0.20:54321 → 10.0.64.2:23  (rule "Bloquea Telnet")
May 18 23:15:11  Block  LAN  TCP  10.0.0.20:54322 → 10.0.64.2:5900 (rule "Bloquea VNC")
```

Esto permite **auditoría posterior**: si un atacante interno intenta usar herramientas no autorizadas, queda evidencia.

> 📷 **[CAPTURA: R2_pfSense_logs_bloqueos.png]** — Logs del firewall con intentos bloqueados.

---

## R2.7 ¿Qué pasa con AnyDesk, TeamViewer, etc.?

Estas herramientas son particularmente complejas porque:

1. **Usan puertos no estándar**: pueden cambiar de puerto dinámicamente.
2. **Usan tunneling sobre HTTPS (443)**: si Squid no inspecciona TLS, no se detecta a nivel de capa 7.
3. **Inician conexión saliente al servidor de la marca**: el equipo interno no actúa como servidor, sino como cliente que se "phonea" al servidor de AnyDesk/TeamViewer en Internet.

### R2.7.1 Mecanismo de bloqueo aplicado

| Mecanismo | Efectividad | Limitación |
|---|---|---|
| Bloqueo de puertos típicos (7070 AnyDesk, 5938 TeamViewer) | Media | Pueden caer a puertos alternativos como 443 |
| Bloqueo de dominios en SquidGuard (`*.teamviewer.com`, `*.anydesk.com`) | Alta | Si se desactiva el proxy o se ofusca, se elude |
| Inspección TLS / SSL Bump en Squid | Muy alta | Requiere CA empresarial y certificados distribuidos por GPO; complejidad alta |
| Política de software autorizado (SRP) | Alta | Si el usuario no es admin local, no puede instalar AnyDesk |

En este proyecto se aplica una combinación: **bloqueo de puertos + restricción de instalación de software (R5.7) + SRP**. Esto cubre el caso del **usuario que intenta instalar AnyDesk** (no puede por SRP/UAC) y el caso del **AnyDesk pre-instalado intentando conectar** (los puertos típicos están bloqueados).

> 📝 **Mejora futura** (sección 9.2): habilitar SSL Bump en Squid para inspeccionar el tráfico HTTPS y bloquear AnyDesk/TeamViewer aunque usen el puerto 443.

---

## R2.8 Acceso desde otras zonas

| Origen | Destino | Puertos administrativos | Resultado |
|---|---|---|---|
| LAN | SERVIDORES | 3389 | ✅ Permitido |
| LAN | DMZ | 22 | ✅ Permitido |
| SERVIDORES | SERVIDORES (mismo segmento) | 3389 | ✅ Permitido (mismo segmento, no pasa por firewall) |
| SERVIDORES | DMZ | 22 | ❌ Bloqueado (regla SERVIDORES→DMZ solo abre 53) |
| DMZ | SERVIDORES | 3389 | ❌ Bloqueado (DMZ no inicia hacia SERVIDORES, regla de R1) |
| DMZ | LAN | Any | ❌ Bloqueado (DMZ no inicia hacia LAN) |
| WAN | Cualquier servidor | Any | ❌ Bloqueado (default deny WAN) |

---

## R2.9 Capturas resumen

> 📷 **[CAPTURA: R2_firewall_rules_acceso_remoto.png]** — Reglas R2 en pfSense.
> 📷 **[CAPTURA: R2_RDP_habilitado_DC.png]** — RDP habilitado en DC.
> 📷 **[CAPTURA: R2_RDP_habilitado_FILES.png]** — RDP habilitado en FS.
> 📷 **[CAPTURA: R2_SSH_habilitado_SRV-WEB.png]** — SSH habilitado en Web.
> 📷 **[CAPTURA: R2_RDP_LAN_a_DC.png]** — Sesión RDP funcional al DC.
> 📷 **[CAPTURA: R2_RDP_LAN_a_FILES.png]** — Sesión RDP funcional al FS.
> 📷 **[CAPTURA: R2_SSH_LAN_a_SRV-WEB_exitoso.png]** — SSH funcional al Web.
> 📷 **[CAPTURA: R2_telnet_bloqueado.png]** — Telnet bloqueado.
> 📷 **[CAPTURA: R2_RPC_1722_bloqueado.png]** — RPC bloqueado.
> 📷 **[CAPTURA: R2_pfSense_logs_bloqueos.png]** — Logs de pfSense con bloqueos.

---

## Referencias

- [1] T. Ylonen y C. Lonvick, *RFC 4251 — The Secure Shell (SSH) Protocol Architecture*, IETF, 2006.
- [2] T. Dierks y E. Rescorla, *RFC 5246 — The TLS Protocol Version 1.2*, IETF, 2008.
- [3] Microsoft, "Remote Desktop Protocol (RDP) Overview," *Microsoft Learn*, 2024.
- [4] J. Postel, *RFC 854 — Telnet Protocol Specification*, IETF, 1983. (Documento histórico — Telnet se considera obsoleto e inseguro).
- [5] National Institute of Standards and Technology, *NIST SP 800-77 Rev. 1: Guide to IPsec VPNs*, NIST, 2020.

---

⬅ [R1 Segmentación de Red](R1-Segmentacion-de-Red) · ➡ [R3 Filtrado Web](R3-Filtrado-Web)
