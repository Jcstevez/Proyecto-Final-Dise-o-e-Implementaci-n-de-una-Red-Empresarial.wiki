# R1 — Segmentación de Red en Zonas de Seguridad
> **Enunciado del requerimiento:**
> *"Debe existir al menos una zona para la red de área local (LAN) donde operan los equipos de los empleados, una zona para los servidores internos de la organización (no accesibles directamente desde Internet) y una zona desmilitarizada (DMZ) para los servidores que deben ser accesibles desde Internet o desde la LAN de forma controlada. Un dispositivo de control de acceso debe gestionar el tráfico entre todas las zonas."*
---

## R1.1 Resumen ejecutivo

✅ **Estado:** Implementado y validado.

La red de SurConnect IT Solutions se segmentó en **cuatro zonas de seguridad lógicamente diferenciadas**, gestionadas por un único dispositivo de control de acceso (pfSense CE 2.7.2). Cada zona tiene su propia subred IP, su propia interfaz física en el firewall, y reglas de tráfico específicas que aplican el principio de mínimo privilegio.

---

## R1.2 Arquitectura implementada

### Tabla R1.1 — Zonas de seguridad

| Zona | Subred IPv4 | Interfaz pfSense | Red virtual VMware | Descripción |
|---|---|---|---|---|
| **WAN** | (DHCP del ISP) | em0 | VMnet0 (Bridged) | Conexión a Internet via NAT |
| **LAN** | 10.0.0.0/18 | em1 | VMnet0 (Bridged, lógica separada) | Empleados (PC-Empleado-01 y resto) |
| **SERVIDORES** | 10.0.64.0/28 | em2 | VMnet3 (Host-only) | Servidores internos (DC, FS) |
| **DMZ** | 10.0.64.16/28 | em3 | VMnet4 (Host-only) | Servidores expuestos a LAN/WAN (Web) |

> 📷 **[CAPTURA: R1_pfSense_interfaces.png]** — Pestaña Interfaces de pfSense mostrando las cuatro zonas activas.

---

## R1.3 ¿Por qué cuatro zonas y no tres?

El enunciado pide *"al menos"* LAN + SERVIDORES + DMZ. El proyecto agrega la WAN como zona explícita porque:

1. **Coincide con el modelo de seguridad clásico** [1]: Internet es siempre considerado una zona en sí misma, no parte del firewall.
2. **Permite reglas específicas para tráfico saliente**: por ejemplo, bloquear que la DMZ inicie conexiones hacia Internet de forma incontrolada.
3. **Facilita el monitoreo**: los logs de pfSense identifican el tráfico por zona origen/destino, lo que ayuda a auditar.

---

## R1.4 Justificación de la segmentación

Detalle completo en [3.2 Justificación de Segmentación](3.2-Justificacion-de-Segmentacion). Resumen:

| Principio | Aplicación en el diseño |
|---|---|
| **Defensa en profundidad** [2] | Múltiples capas: firewall (R1) + filtrado web (R3) + autenticación AD (R5) + GPOs + SRP + UAC |
| **Mínimo privilegio** [3] | Cada zona accede solo a los servicios estrictamente necesarios |
| **Mediación completa** [3] | Todo tráfico inter-zona pasa obligatoriamente por pfSense; no hay rutas alternas |
| **Separación de funciones** | DC, FS y Web están en VMs separadas (no hay servidor "todo-en-uno") |

---

## R1.5 Interconexión física y lógica

### R1.5.1 Nivel físico (en VMware)

Las zonas se materializan mediante **redes virtuales aisladas**:

| Red virtual | Modo | Aisla del host físico | Aisla de otras redes virtuales |
|---|---|---|---|
| VMnet0 (Bridged) | Bridged | No (acceso a Internet del host) | Sí (otras VMnetX no la ven) |
| VMnet3 (Host-only) | Host-only | Sí | Sí (totalmente aislada) |
| VMnet4 (Host-only) | Sí | Sí | Sí (totalmente aislada) |

> ⚠️ **Punto técnico clave**: una VM solo conectada a VMnet3 **no puede comunicarse** con una VM en VMnet4 a menos que exista un router (pfSense) que las interconecte. Esto materializa físicamente la segmentación.

### R1.5.2 Nivel lógico (en pfSense)

Cada interfaz en pfSense tiene:
- Una subred propia (`10.0.0.0/18`, `10.0.64.0/28`, `10.0.64.16/28`).
- Una pestaña de reglas de firewall propia (`Firewall → Rules → LAN/SERVIDORES/DMZ`).
- Asignaciones DHCP independientes (solo LAN tiene DHCP activo; SERVIDORES y DMZ tienen IPs estáticas).
- NAT outbound configurado para que las tres zonas internas salgan a Internet con la IP pública del WAN.

---

## R1.6 Reglas de tráfico inter-zona (matriz)

La siguiente matriz resume el comportamiento esperado. ✅ = permitido, ❌ = bloqueado.

### Tabla R1.2 — Matriz de flujos inter-zona

| Origen \ Destino | WAN | LAN | SERVIDORES | DMZ |
|---|---|---|---|---|
| **WAN** | — | ❌ | ❌ | ❌ (no se expone HTTPS en este proyecto) |
| **LAN** | ✅ (con Squid filtrando) | — | ✅ DNS, LDAP, Kerberos, SMB, RDP | ✅ HTTPS, SSH |
| **SERVIDORES** | ✅ (NAT permitido: updates, NTP) | ❌ (solo respuestas) | — | ✅ DNS hacia SRV-WEB |
| **DMZ** | ✅ (NAT permitido: updates) | ❌ | ❌ | — |

### R1.6.1 Reglas críticas explicadas

#### ❌ DMZ → LAN (BLOQUEADO)

**¿Por qué?** Si el servidor web (SRV-WEB) se ve comprometido por un atacante, este NO puede pivotear hacia los equipos de los empleados.

**¿Cómo se implementa?** Regla explícita de tipo `Block` en `Firewall → Rules → DMZ`:

```
Action:      Block
Interface:   DMZ
Protocol:    Any
Source:      DMZ net
Destination: LAN net
Description: DMZ NO puede iniciar tráfico hacia LAN
```

#### ❌ DMZ → SERVIDORES (BLOQUEADO)

**¿Por qué?** Mismo razonamiento: un compromiso de SRV-WEB no debe permitir acceso al Domain Controller ni al File Server.

**¿Cómo se implementa?** Regla explícita de bloqueo, similar a la anterior.

> 📝 **Excepción posible (no aplicada)**: si SRV-WEB necesitara consultar registros DNS internos, se podría permitir explícitamente `DMZ → SERVIDORES TCP/UDP 53`. En este proyecto, SRV-WEB resuelve nombres a través del DNS forwarder del firewall (`10.0.64.17`, su gateway), por lo que esta excepción no es necesaria.

#### ❌ WAN → SERVIDORES (BLOQUEADO)

Por defecto, **toda regla en WAN es deny**. No se permite que nadie desde Internet alcance directamente los servidores internos.

#### ✅ LAN → SERVIDORES (PERMITIDO, pero con restricciones)

Los empleados necesitan acceder a recursos del dominio. Las reglas permiten **solo los puertos necesarios**:

| Puerto destino | Servicio | Necesario porque... |
|---|---|---|
| TCP/UDP 53 | DNS | Resolución de nombres del dominio y de Internet |
| TCP/UDP 88 | Kerberos | Autenticación al dominio |
| TCP 389 | LDAP | Consultas al directorio (GPOs, búsqueda de usuarios) |
| TCP 636 | LDAPS | LDAP sobre TLS |
| TCP 445 | SMB | SYSVOL, NETLOGON, y SRV-FILES |
| TCP 3389 | RDP | Administración remota desde estaciones autorizadas |
| TCP 3268 | Global Catalog | Consultas inter-dominio (preparación para multi-dominio futuro) |

**Importante**: cualquier otro puerto está **bloqueado**. Por ejemplo, RPC dinámico (puerto >1024) hacia los servidores está bloqueado, lo que se evidenció durante las pruebas con `Test-NetConnection -Port 1722` (ver sección 8.1).

---

## R1.7 Validación del requerimiento

### R1.7.1 Verificación de las cuatro zonas activas

```
pfSense → Status → Interfaces
```

Las cuatro interfaces aparecen "up" con sus respectivas IPs:

| Interfaz | Estado | IP | MAC |
|---|---|---|---|
| WAN | ✅ up | (IP del ISP) | 00:0c:29:xx:xx:xx |
| LAN | ✅ up | 10.0.0.1/18 | 00:0c:29:xx:xx:xx |
| SERVIDORES | ✅ up | 10.0.64.1/28 | 00:0c:29:xx:xx:xx |
| DMZ | ✅ up | 10.0.64.17/28 | 00:0c:29:xx:xx:xx |

> 📷 **[CAPTURA: R1_interfaces_status_UP.png]** — Status → Interfaces con las cuatro UP.

### R1.7.2 Validación de aislamiento entre zonas

#### Test 1: VM solo en VMnet3 NO ve VMs de VMnet4 sin pfSense

Si se apaga pfSense, las VMs SRV-AD-DNS y SRV-WEB no se ven entre sí:

```
SRV-AD-DNS (10.0.64.2)  →  ping 10.0.64.18  →  ❌ No responde
```

Esto confirma que **toda la comunicación inter-zona depende exclusivamente del firewall**. No hay paths alternativos.

#### Test 2: Con pfSense activo, la regla de bloqueo DMZ→SERVIDORES funciona

```
# Desde SRV-WEB (DMZ, 10.0.64.18):
juanesot@SRV-WEB:~$ ping -c 2 10.0.64.2
PING 10.0.64.2 (10.0.64.2) 56(84) bytes of data.
^C
--- 10.0.64.2 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1019ms
```

El ping no responde porque la regla `Block DMZ → SERVIDORES` está activa.

Sin embargo, **el tráfico inverso sí funciona** (SERVIDORES iniciando hacia DMZ no está bloqueado para los servicios permitidos):

```
# Desde SRV-AD-DNS (SERVIDORES, 10.0.64.2):
PS C:\> Test-NetConnection 10.0.64.18 -Port 443
ComputerName     : 10.0.64.18
RemotePort       : 443
TcpTestSucceeded : True       # HTTPS hacia SRV-WEB funciona
```

> 📷 **[CAPTURA: R1_dmz_no_alcanza_servidores.png]** — Ping desde SRV-WEB a SRV-AD-DNS sin respuesta.

#### Test 3: LAN sí puede alcanzar SERVIDORES (con servicios permitidos)

```
# Desde PC-Empleado-01 (LAN, 10.0.0.20):
PS C:\> Test-NetConnection 10.0.64.2 -Port 389   # LDAP
TcpTestSucceeded : True

PS C:\> Test-NetConnection 10.0.64.3 -Port 445   # SMB
TcpTestSucceeded : True

PS C:\> Test-NetConnection 10.0.64.2 -Port 1722  # RPC random
TcpTestSucceeded : False     # ✅ Bloqueado por la regla de mínimo privilegio
```

> 📷 **[CAPTURA: R1_lan_a_servidores_permitido_y_bloqueado.png]** — Mezcla de tests TCP exitosos y fallidos según la regla.

---

## R1.8 Análisis por capa TCP/IP

| Capa | Concepto involucrado en R1 |
|---|---|
| **Aplicación** | (No aplica directamente; las restricciones de R1 son a nivel de capas inferiores) |
| **Transporte** | Las reglas filtran por puerto TCP/UDP (445, 3389, 88, etc.) |
| **Internet** | Las reglas filtran por dirección IP origen/destino (subnets de zonas) |
| **Enlace** | La separación física la garantizan las VMnets independientes |

R1 opera principalmente en las **capas 3 y 4 del modelo TCP/IP**: enrutamiento entre subnets (Internet/capa 3) y filtrado por puerto (Transporte/capa 4).

---

## R1.9 Hallazgos y mejoras propuestas

### Hallazgo (positivo): aislamiento de DMZ funciona como diseñado

Las pruebas confirmaron que un atacante que comprometiera SRV-WEB no podría alcanzar SRV-AD-DNS ni SRV-FILES ni PC-Empleado-01.

### Hallazgo (mejora pendiente): un solo firewall = SPOF

Si pfSense cae, **toda la red queda inoperante**. Mejoras propuestas en [9.2 Mejoras Propuestas](9.2-Mejoras-Propuestas):
- Pfsense en alta disponibilidad con CARP (dos firewalls activo-pasivo).
- Switch con detección de loops para evitar ataques L2.

### Hallazgo (mejora pendiente): no hay segregación dentro de la LAN

Los 9 000 empleados conviven en una sola LAN /18. Mejora futura: VLANs por departamento (Desarrollo, Operaciones, Soporte, Cumplimiento), cada una con sus propias reglas.

---

## R1.10 Capturas relacionadas (banco completo)

> 📷 **[CAPTURA: R1_pfSense_interfaces.png]** — Pestaña Interfaces.
> 📷 **[CAPTURA: R1_interfaces_status_UP.png]** — Status → Interfaces.
> 📷 **[CAPTURA: R1_firewall_rules_LAN.png]** — Reglas en LAN.
> 📷 **[CAPTURA: R1_firewall_rules_SERVIDORES.png]** — Reglas en SERVIDORES.
> 📷 **[CAPTURA: R1_firewall_rules_DMZ.png]** — Reglas en DMZ.
> 📷 **[CAPTURA: R1_dmz_no_alcanza_servidores.png]** — Test negativo DMZ→SERVIDORES.
> 📷 **[CAPTURA: R1_lan_a_servidores_permitido_y_bloqueado.png]** — Mezcla LAN→SERVIDORES.

---

## Referencias

- [1] National Institute of Standards and Technology, *NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy*, NIST, 2009.
- [2] National Security Agency, "Defense in Depth: A practical strategy for achieving Information Assurance," 2010.
- [3] J. H. Saltzer y M. D. Schroeder, "The Protection of Information in Computer Systems," *Proc. IEEE*, vol. 63, n.º 9, pp. 1278–1308, 1975.
- [4] Netgate, *pfSense Documentation — Firewall Rules*. [En línea]. Disponible: https://docs.netgate.com/pfsense/en/latest/firewall/

---

⬅ [5.5 Implementación Cliente](5.5-Implementacion-Cliente) · ➡ [R2 Control de Acceso](R2-Control-de-Acceso)
