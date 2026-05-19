# 5.1 Implementación pfSense

Esta página documenta la implementación del firewall perimetral **pfSense Community Edition 2.7.2**, dispositivo central que materializa la segmentación de zonas y aplica todas las políticas de control de acceso del proyecto.

---

## 5.1.1 Instalación de la VM

### 5.1.1.1 Especificaciones

| Recurso | Valor |
|---|---|
| Imagen ISO | `netgate-installer-amd64.iso` (pfSense CE 2.7.2-RELEASE) |
| vCPU | 1 |
| RAM | 1 024 MB |
| Disco virtual | 8 GB thin-provisioned |
| Adaptadores de red | **4** (em0, em1, em2, em3) |
| Firmware | BIOS (no UEFI) — recomendación oficial Netgate para pfSense |

### 5.1.1.2 Asignación de NICs en VMware

Antes de arrancar la VM, se configuraron los cuatro adaptadores de red:

| NIC | Mapeo VMware | Zona |
|---|---|---|
| Network Adapter 1 | **Bridged (VMnet0)** | WAN |
| Network Adapter 2 | **Bridged (VMnet0)** | LAN |
| Network Adapter 3 | **Custom: VMnet3 (Host-only)** | SERVIDORES |
| Network Adapter 4 | **Custom: VMnet4 (Host-only)** | DMZ |

> ⚠️ **Importante**: el orden de los adaptadores en VMware corresponde a `em0`, `em1`, `em2`, `em3` dentro de pfSense (en BSD el nombrado es por orden de detección PCI, no aleatorio).

### 5.1.1.3 Proceso de instalación

Durante el primer arranque, el instalador de pfSense pidió:

1. **Aceptar copyright notice** → OK
2. **Install** → Install pfSense
3. **Keymap selection** → Continue with default (US)
4. **Partitioning** → Auto (ZFS) → Stripe (un solo disco)
5. **Disk selection** → da0
6. **Confirmation** → YES
7. Tras la instalación → **Reboot**

> 📷 **[CAPTURA: 5.1_instalacion_completada.png]** — Pantalla de finalización del instalador con mensaje "pfSense is now rebooting".

---

## 5.1.2 Configuración inicial por consola

Al primer arranque, pfSense entra en el menú interactivo de consola. Se asignaron interfaces y direcciones IP **manualmente** para evitar la auto-detección imprecisa.

### 5.1.2.1 Asignación de interfaces (opción 1 del menú)

```
Do VLANs need to be set up first?       → n
Enter the WAN interface name:            → em0
Enter the LAN interface name:            → em1
Enter the Optional 1 interface name:     → em2
Enter the Optional 2 interface name:     → em3
Do you want to proceed?                  → y
```

### 5.1.2.2 Asignación de IPs (opción 2 del menú)

Para cada interfaz se configuró:

| Interfaz | IPv4 | Prefijo | DHCP en interfaz |
|---|---|---|---|
| WAN (em0) | DHCP | — | — |
| LAN (em1) | 10.0.0.1 | /18 | Habilitado (entrega 10.0.0.21–10.0.63.254) |
| OPT1 → SERVIDORES (em2) | 10.0.64.1 | /28 | **Deshabilitado** (servidores con IP estática) |
| OPT2 → DMZ (em3) | 10.0.64.17 | /28 | **Deshabilitado** (servidor con IP estática) |

> 📷 **[CAPTURA: 5.1_consola_interfaces_asignadas.png]** — Pantalla de consola mostrando las 4 interfaces con sus IPs.

---

## 5.1.3 Acceso al webConfigurator

Desde un cliente conectado a la LAN, se accedió a:

```
URL:      https://10.0.0.1/
Usuario:  admin
Password: pfsense (cambiada inmediatamente)
```

> 🔐 **Acción de seguridad**: la contraseña por defecto se cambió a una de 14 caracteres con complejidad alta como primera acción tras login.

### 5.1.3.1 Setup Wizard (omitido)

Se omitió el asistente porque las interfaces ya estaban configuradas por consola. Se navegó directamente al dashboard.

---

## 5.1.4 Renombrado de interfaces (OPT1 → SERVIDORES, OPT2 → DMZ)

`Interfaces → OPT1 → Description: SERVIDORES`
`Interfaces → OPT2 → Description: DMZ`

Tras aplicar el cambio, el menú de pfSense muestra **WAN, LAN, SERVIDORES, DMZ** en lugar de los nombres por defecto.

> 📷 **[CAPTURA: 5.1_interfaces_renombradas.png]** — Pestaña Interfaces con los nombres correctos.

---

## 5.1.5 Configuración del DNS resolver (Unbound)

`Services → DNS Resolver → General Settings`

| Parámetro | Valor |
|---|---|
| **Enable DNS Resolver** | ✅ Marcado |
| **Listen Port** | 53 |
| **Network Interfaces** | LAN, SERVIDORES, DMZ, Localhost |
| **Outgoing Network Interfaces** | WAN |
| **Enable DNSSEC Support** | ✅ Marcado |
| **Enable Forwarding Mode** | ✅ Marcado (delegar consultas externas a forwarders) |

`System → General Setup → DNS Servers`:

| DNS | Gateway | Override por DHCP |
|---|---|---|
| 8.8.8.8 | WAN | No |
| 1.1.1.1 | WAN | No |

---

## 5.1.6 Reglas de firewall (vista general)

Las reglas se documentan **en detalle** en las páginas R1, R2, R3 y R7. Esta sección presenta el resumen.

### 5.1.6.1 Filosofía aplicada

1. **Default deny**: en pfSense las interfaces sin reglas explícitas bloquean por defecto.
2. **Mínimo privilegio**: cada zona recibe solo el tráfico estrictamente necesario.
3. **Orden de evaluación**: las reglas se evalúan **top-down**, se aplica la primera coincidencia.
4. **Stateful**: una vez permitida una conexión, el tráfico de respuesta es permitido automáticamente.

### 5.1.6.2 Reglas en LAN (Firewall → Rules → LAN)

| # | Acción | Protocolo | Origen | Destino | Puerto destino | Descripción |
|---|---|---|---|---|---|---|
| 1 | **Pass** | TCP/UDP | LAN net | This Firewall | 443 (HTTPS) | webConfigurator anti-lockout |
| 2 | **Pass** | TCP | LAN net | LAN address | 3128 | Squid proxy |
| 3 | **Pass** | UDP/TCP | LAN net | This Firewall | 53 | DNS resolver |
| 4 | **Pass** | TCP | LAN net | 10.0.64.0/28 | 88, 389, 445, 636, 3268, 3389 | Acceso a SERVIDORES (Kerberos, LDAP, SMB, RDP) |
| 5 | **Pass** | TCP | LAN net | 10.0.64.18 | 443 | Acceso al portal web (DMZ) |
| 6 | **Pass** | TCP | LAN net | 10.0.64.18 | 22 | SSH al servidor web (admin) |
| 7 | **Block** | Any | LAN net | 10.0.64.0/28 | Any | Bloquea cualquier otro acceso a SERVIDORES |
| 8 | **Block** | Any | LAN net | 10.0.64.16/28 | Any | Bloquea cualquier otro acceso a DMZ |
| 9 | **Pass** | Any | LAN net | Any | Any | Salida a Internet (será filtrada por Squid) |

### 5.1.6.3 Reglas en SERVIDORES

| # | Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|---|
| 1 | **Block** | Any | SERVIDORES net | LAN net | Any | DMZ-style isolation: no iniciar tráfico hacia clientes |
| 2 | **Block** | Any | SERVIDORES net | DMZ net | Any | Servidores no inician hacia DMZ (excepto el DNS que se permite) |
| 3 | **Pass** | UDP/TCP | SERVIDORES net | 10.0.64.18 | 53 | Resolución DNS hacia DMZ si se requiere (opcional) |
| 4 | **Pass** | Any | SERVIDORES net | Any | Any | Salida a Internet (Windows Update, NTP) |

### 5.1.6.4 Reglas en DMZ

| # | Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|---|
| 1 | **Block** | Any | DMZ net | LAN net | Any | DMZ NO puede iniciar tráfico hacia LAN |
| 2 | **Block** | Any | DMZ net | SERVIDORES net | Any | DMZ NO puede iniciar tráfico hacia SERVIDORES |
| 3 | **Pass** | UDP/TCP | DMZ net | This Firewall | 53 | DNS resolver del firewall (consultas externas) |
| 4 | **Pass** | Any | DMZ net | Any | Any | Salida a Internet (updates de paquetes) |

### 5.1.6.5 Reglas en WAN

Por defecto, todas las reglas en WAN están en **deny**. No se abrieron puertos hacia Internet en este proyecto.

| # | Acción | Descripción |
|---|---|---|
| (default) | **Block** | Bloquea TODO el tráfico entrante desde Internet |

---

## 5.1.7 NAT (Network Address Translation)

`Firewall → NAT → Outbound`

| Modo seleccionado | **Hybrid Outbound NAT** |
|---|---|

**Razón:** Hybrid permite que pfSense haga NAT automático para LAN, SERVIDORES y DMZ saliendo hacia Internet, y al mismo tiempo permite agregar reglas manuales si se requirieran (no es el caso aquí).

> 📷 **[CAPTURA: 5.1_NAT_outbound.png]** — Pestaña Firewall → NAT → Outbound en modo Hybrid.

---

## 5.1.8 Instalación de paquetes (Squid + SquidGuard)

`System → Package Manager → Available Packages`

Se instalaron, en orden:

1. **squid** versión 6.3 (último estable para pfSense 2.7.x)
2. **squidGuard** versión 1.4

Una vez instalados, aparecen bajo `Services`:
- Services → Squid Proxy Server
- Services → SquidGuard Proxy Filter

Detalle de configuración en [R3 - Filtrado Web](R3-Filtrado-Web).

> 📷 **[CAPTURA: 5.1_package_manager_installed.png]** — Lista de paquetes instalados.

---

## 5.1.9 Verificación de la configuración

### 5.1.9.1 Dashboard

`Status → Dashboard` muestra:

- **System Information**: pfSense 2.7.2-RELEASE, uptime, CPU, RAM
- **Interfaces**: WAN, LAN, SERVIDORES, DMZ con IPs y estado UP
- **Services**: dhcpd, unbound, squid, squidGuard corriendo

> 📷 **[CAPTURA: 5.1_dashboard_completo.png]** — Dashboard con todas las interfaces UP y servicios running.

### 5.1.9.2 Tabla de estado de tráfico (state table)

`Diagnostics → States` permite ver conexiones activas. Esto se usa para troubleshoot:

```
Interface  Proto  Source -> Destination                 State
LAN        TCP    10.0.0.20:54321 -> 10.0.64.2:3389    ESTABLISHED:ESTABLISHED
LAN        TCP    10.0.0.20:54322 -> 10.0.64.18:443    ESTABLISHED:ESTABLISHED
```

### 5.1.9.3 Logs

`Status → System Logs → Firewall` registra cada evento de **block** o **pass** explícito. Útil para depurar reglas:

```
Apr 17 18:32:15  Block  LAN  TCP  10.0.0.20:51234 -> 10.0.64.3:135 (rule "Bloquea RPC innecesario")
```

---

## 5.1.10 Exportación y respaldo de la configuración

`Diagnostics → Backup & Restore`

- Se exportó `config-pfSense-YYYYMMDD-HHMMSS.xml` cada vez que se hicieron cambios significativos.
- Los archivos se guardan en `/Configuraciones_PF_RCD_jcsp/pfSense/`.

> 📷 **[CAPTURA: 5.1_backup_restore.png]** — Pantalla de backup mostrando exportación exitosa.

---

## 5.1.11 Anti-lockout protection

pfSense activa por defecto una regla "anti-lockout" en la interfaz LAN que permite acceso al webConfigurator desde la propia red LAN, **incluso si todas las demás reglas bloquean tráfico**. Esto previene quedar bloqueado tras un error de configuración.

Esta regla se mantuvo **activa** durante todo el proyecto como red de seguridad.

`System → Advanced → Admin Access → Anti-lockout`: ✅ Marcado.

---

## 5.1.12 Hostname y dominio del firewall

`System → General Setup`

| Parámetro | Valor |
|---|---|
| Hostname | `pfsense` |
| Domain | `jcsp.local` |
| Timezone | `America/Bogota` |
| Time Servers | `pool.ntp.org` |

---

## 5.1.13 Capturas resumen

> 📷 **[CAPTURA: 5.1_dashboard_completo.png]** — Dashboard
> 📷 **[CAPTURA: 5.1_consola_interfaces_asignadas.png]** — Consola con interfaces
> 📷 **[CAPTURA: 5.1_interfaces_renombradas.png]** — Interfaces con nombres
> 📷 **[CAPTURA: 5.1_NAT_outbound.png]** — NAT outbound
> 📷 **[CAPTURA: 5.1_package_manager_installed.png]** — Paquetes instalados
> 📷 **[CAPTURA: 5.1_firewall_rules_LAN.png]** — Reglas LAN
> 📷 **[CAPTURA: 5.1_firewall_rules_SERVIDORES.png]** — Reglas SERVIDORES
> 📷 **[CAPTURA: 5.1_firewall_rules_DMZ.png]** — Reglas DMZ
> 📷 **[CAPTURA: 5.1_backup_restore.png]** — Backup

---

## Referencias

- [1] Netgate, *pfSense 2.7 Documentation*. [En línea]. Disponible: https://docs.netgate.com/pfsense/en/latest/
- [2] D. Reynolds y J. Pingle, *The Definitive Guide to pfSense*, 3.ª ed. Netgate, 2018.
- [3] National Institute of Standards and Technology, *NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy*, NIST, 2009.

---

⬅ [4.4 Tabla de Direccionamiento](4.4-Tabla-de-Direccionamiento) · ➡ [5.2 Implementación AD + DNS](5.2-Implementacion-AD-DNS)
