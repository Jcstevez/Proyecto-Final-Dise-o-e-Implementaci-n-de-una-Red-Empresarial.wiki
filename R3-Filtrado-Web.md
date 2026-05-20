# R3 — Acceso Restringido y Filtrado a Internet

> **Enunciado del requerimiento:**
> *"Los dispositivos de la LAN deben tener acceso a Internet, pero este acceso debe filtrarse por categorías de contenido. Específicamente, deben bloquearse los sitios web no autorizados. El equipo debe proponer e implementar el mecanismo de filtrado adecuado."*
---

## R3.1 Resumen ejecutivo

✅ **Estado:** Implementado y validado.

Se implementó **Squid 6.3 + SquidGuard 1.4** sobre pfSense, en modo **transparente**. El filtrado utiliza la blacklist pública **UT1** (Université Toulouse 1, mantenida por Fabrice Prigent) [1], que clasifica millones de dominios en más de **70 categorías**. Las categorías bloqueadas en este proyecto son: **adult, gambling, malware, phishing, redirector, warez**.

---

## R3.2 ¿Por qué un proxy y no solo un firewall?

| Capa | Filtrado posible con... | Limitación |
|---|---|---|
| **L3-L4 (firewall)** | Bloquear por IP / puerto | ❌ No conoce el dominio; bloquear `www.xvideos.com` por IP exige conocer todas sus IPs (CDNs cambian constantemente) |
| **L7 (proxy)** | Bloquear por dominio, URL, categoría, palabra clave | ✅ Filtrado preciso |

Para implementar **filtrado por categorías**, se requiere un proxy de capa 7 (HTTP/HTTPS) que vea el dominio solicitado por el cliente.

### R3.2.1 Comparación de mecanismos

| Mecanismo | Implementado | Pros | Contras |
|---|---|---|---|
| **Squid + SquidGuard** | ✅ Sí | Open source, integra con pfSense, blacklists UT1 gratuitas | Configuración inicial compleja; HTTPS requiere CONNECT inspection |
| **DNS RPZ (Response Policy Zone)** | ❌ No (mejora futura) | Bloqueo a nivel DNS, transparente, sin proxy explícito | Solo bloquea por nombre, no por URL específica |
| **Cisco Umbrella / Cloud DNS Filtering** | ❌ No (comercial) | Hosted, sin mantenimiento | Costo, dependencia de proveedor |
| **NextDNS / Pi-hole** | ❌ No | Open source, fácil | Diseñado para tráfico DNS, no inspecciona contenido |

---

## R3.3 Arquitectura del filtrado

```
PC-Empleado-01 (LAN)
    │
    │ HTTP / HTTPS hacia Internet
    ▼
pfSense (em1: LAN, 10.0.0.1)
    │
    │ Redirección transparente puerto 80/443
    ▼
Squid en pfSense (puerto 3128)
    │
    │ Cada petición consulta...
    ▼
SquidGuard (helper de Squid)
    │
    │ Consulta blacklist UT1 indexada en /var/db/squidGuard/
    ▼
    ¿Dominio en blacklist?  ─ SÍ ─→ Bloqueado: ERR_TUNNEL_CONNECTION_FAILED
                            └── NO ─→ Permitido: solicitud sale a Internet
```

---

## R3.4 Instalación de paquetes

`pfSense → System → Package Manager → Available Packages`:

1. Buscar y **instalar `squid`** (versión 6.3).
2. Buscar y **instalar `squidGuard`** (versión 1.4).

> 📷 **[CAPTURA: R3_packages_instalados.png]** — Paquetes Squid y SquidGuard instalados.

---

## R3.5 Configuración de Squid

`pfSense → Services → Squid Proxy Server → General`

| Parámetro | Valor | Justificación |
|---|---|---|
| **Enable Squid Proxy** | ✅ | Activa el proxy |
| **Proxy Interface(s)** | LAN | Solo escuchar en la interfaz LAN |
| **Allow Users on Interface** | ✅ | Permite que clientes en LAN usen el proxy automáticamente |
| **Transparent HTTP Proxy** | ✅ | Modo transparente HTTP |
| **HTTPS/SSL Interception** | ✅ (activado) | Permite ver el dominio solicitado vía SNI sin descifrar el contenido (CONNECT method) |
| **SSL/MITM Mode** | **Splice All** | No descifra el tráfico HTTPS; solo lee el SNI para filtrar por dominio |
| **Bypass Proxy for Source IPs** | (vacío) | Ningún cliente bypass |
| **Bypass Proxy for Destination IPs** | (vacío) | — |
| **Proxy Port** | 3128 | Puerto estándar |
| **Visible Hostname** | proxy.jcsp.local | Aparece en mensajes de error |

> 📝 **Decisión técnica clave**: se usa **"Splice All"** en SSL/MITM. Esto significa que Squid lee el **Server Name Indication (SNI)** del handshake TLS para conocer el dominio solicitado, pero **no descifra el contenido del tráfico** (no se hace inspección MITM real). Esto cumple R3 (bloqueo por dominio/categoría) sin requerir desplegar certificados MITM en los clientes.

> 📷 **[CAPTURA: R3_squid_general.png]** — Configuración general de Squid.

### R3.5.1 Logging

`Squid → ACLs → Logging`:

- ✅ Enabled
- Log Store Directory: `/var/squid/logs`

Esto permite ver el log de tráfico en:

```
pfSense → Services → Squid Proxy Server → Real Time
```

> 📷 **[CAPTURA: R3_squid_real_time.png]** — Log en tiempo real mostrando peticiones permitidas y denegadas.

---

## R3.6 Configuración de SquidGuard

`pfSense → Services → SquidGuard Proxy Filter → General settings`

| Parámetro | Valor |
|---|---|
| **Enable** | ✅ |
| **Blacklist** | ✅ |
| **Blacklist URL** | `https://dsi.ut-capitole.fr/blacklists/download/blacklists.tar.gz` |
| **Log enabled** | ✅ |

### R3.6.1 Descargar blacklist

`SquidGuard → Blacklist → Download`:

Se hace clic en `Download` y se espera a que el sistema descomprima los más de **100 MB** de listas. Las categorías quedan disponibles en:

```
/var/db/squidGuard/blacklists.tar.gz
/var/db/squidGuard/blacklists/   <— directorios por categoría
```

Las categorías más relevantes:

| Categoría UT1 | Descripción | Bloqueada en este proyecto |
|---|---|---|
| `adult` | Pornografía | ✅ |
| `gambling` | Apuestas | ✅ |
| `malware` | Sitios distribuyendo malware | ✅ |
| `phishing` | Sitios de phishing | ✅ |
| `redirector` | Redirectores anónimos | ✅ |
| `warez` | Software pirata | ✅ |
| `proxy` | Proxies y anonimizadores | (opcional, considerado para 9.2) |
| `social_networks` | Redes sociales | ❌ No bloqueado (permitido por política) |

### R3.6.2 Crear ACLs

`SquidGuard → Common ACL → Target Rules List`:

Para cada categoría a bloquear:

| Target | Acción |
|---|---|
| blk_BL_adult | **deny** |
| blk_BL_gambling | **deny** |
| blk_BL_malware | **deny** |
| blk_BL_phishing | **deny** |
| blk_BL_redirector | **deny** |
| blk_BL_warez | **deny** |
| Default access [all] | **allow** |

> 📷 **[CAPTURA: R3_squidguard_common_acl.png]** — Common ACL con las categorías bloqueadas.

### R3.6.3 Mensaje de bloqueo personalizado

`SquidGuard → General settings → Redirect`:

```
Mode: ext url err
URL:  https://proxy.jcsp.local/sgerror.php?....
```

Cuando un usuario intenta acceder a un sitio bloqueado, recibe un mensaje personalizado (la página por defecto de SquidGuard, que puede personalizarse).

### R3.6.4 Aplicar cambios

Cada cambio en SquidGuard requiere clic en **"Apply"** para regenerar la configuración.

---

## R3.7 Reto técnico documentado: el bug `dns_v4_first`

Durante la implementación se observó un **comportamiento anómalo** de SquidGuard:

| Síntoma | Cada vez que se hacía clic en "Apply", el servicio Squid se detenía inmediatamente |
|---|---|
| Causa raíz | El paquete `squidGuard` en pfSense 2.7.x escribe la directiva `dns_v4_first on` en `/usr/local/etc/squid/squid.conf` al regenerar la configuración. Esta directiva fue **deprecada y eliminada** en Squid 6.x [3]; Squid se rehúsa a iniciar al encontrarla |
| Workaround aplicado | Comando manual tras cada "Apply": eliminar la línea y reiniciar Squid |

### R3.7.1 Workaround documentado

```bash
# En la shell de pfSense (vía SSH al firewall o consola):
sed -i '' '/dns_v4_first/d' /usr/local/etc/squid/squid.conf
service squid.sh start
```

O alternativamente:

```bash
grep -v 'dns_v4_first' /usr/local/etc/squid/squid.conf > /tmp/squid.conf.new && \
  mv /tmp/squid.conf.new /usr/local/etc/squid/squid.conf && \
  service squid.sh restart
```

> 📝 **Análisis causa-raíz por capa TCP/IP** (ver sección 8.1): Este es un problema de **capa de aplicación (capa 7)**: incompatibilidad de versión entre el helper SquidGuard y el binario Squid. No es un problema de red.

> 📷 **[CAPTURA: R3_bug_dns_v4_first.png]** — Log de Squid al fallar antes del workaround.
> 📷 **[CAPTURA: R3_workaround_aplicado.png]** — Salida del comando sed exitoso y Squid iniciado.

---

## R3.8 Validación funcional

### R3.8.1 ✅ Sitios permitidos (control negativo del filtro)

Desde PC-Empleado-01:

| URL | Resultado | Captura |
|---|---|---|
| `https://www.google.com` | ✅ Carga normal | R3_google_OK.png |
| `https://www.youtube.com` | ✅ Carga normal | R3_youtube_OK.png |
| `https://jcsp.net` | ✅ Carga el portal interno | R3_portal_interno_OK.png |
| `https://es.wikipedia.org` | ✅ Carga normal | — |

### R3.8.2 ❌ Sitios bloqueados

| URL | Resultado | Captura |
|---|---|---|
| `https://www.playboy.com` | ❌ `ERR_TUNNEL_CONNECTION_FAILED` | R3_playboy_bloqueado.png |
| `https://www.xvideos.com` | ❌ `ERR_TUNNEL_CONNECTION_FAILED` | R3_xvideos_bloqueado.png |
| `https://www.pornhub.com` | ❌ `ERR_TUNNEL_CONNECTION_FAILED` | — |

> 📷 **[CAPTURA: R3_navegador_bloqueado_xvideos.png]** — Edge mostrando el error de bloqueo.

### R3.8.3 ¿Por qué `ERR_TUNNEL_CONNECTION_FAILED` y no `403 Forbidden`?

El navegador realiza un `CONNECT www.xvideos.com:443 HTTP/1.1` hacia el proxy. Squid evalúa el dominio en el SNI/CONNECT y, al estar en la blacklist, **rechaza el CONNECT** (responde con `403`). El navegador interpreta esto como una falla del túnel TLS, no como un bloqueo HTTP, y muestra `ERR_TUNNEL_CONNECTION_FAILED`. Si fuera HTTP plain (puerto 80), el navegador mostraría una página de bloqueo HTML.

### R3.8.4 Validación en logs del proxy

`pfSense → Services → Squid Proxy Server → Real Time`:

```
2026-05-18 23:30:14 10.0.0.20  TCP_DENIED/403  0 CONNECT www.xvideos.com:443  - HIER_NONE/- text/html
2026-05-18 23:30:15 10.0.0.20  TCP_DENIED/403  0 CONNECT www.playboy.com:443  - HIER_NONE/- text/html
2026-05-18 23:30:25 10.0.0.20  TCP_MISS/200 4523 CONNECT www.google.com:443    - HIER_DIRECT/...
```

> 📷 **[CAPTURA: R3_squid_log_bloqueos.png]** — Log de Squid mostrando entradas DENIED para sitios bloqueados.

---

## R3.9 Cómo se relaciona con otras capas

| Capa | Mecanismo en R3 |
|---|---|
| **Aplicación** | Squid inspecciona dominio en CONNECT/SNI; SquidGuard consulta blacklist de dominios |
| **Transporte** | NAT outbound + redirect transparente hacia puerto 3128 |
| **Internet** | NAT en pfSense (LAN → WAN) |
| **Enlace** | (No aplica directamente) |

---

## R3.10 Análisis: ¿qué pasa con HTTPS de sitios bloqueados?

Caso: un usuario intenta `https://www.xvideos.com`.

1. El navegador envía un `CONNECT www.xvideos.com:443` al proxy (porque es modo transparente y pfSense redirige).
2. Squid extrae el nombre del dominio del SNI.
3. SquidGuard consulta el dominio en la blacklist `BL_adult`.
4. Match → **Squid rechaza el CONNECT con HTTP 403**.
5. El navegador no logra establecer el túnel TLS → muestra `ERR_TUNNEL_CONNECTION_FAILED`.

**No se descifra el tráfico**, solo se inspecciona el SNI. Esto preserva la confidencialidad del tráfico permitido (gmail, banca, etc.) y al mismo tiempo permite bloquear lo prohibido.

---

## R3.11 Limitaciones identificadas

1. **Sitios sin SNI**: si un cliente usa ESNI (Encrypted SNI) o ECH (Encrypted Client Hello), el filtrado por SNI deja de funcionar. **Mitigación**: en redes empresariales se bloquea ESNI/ECH explícitamente, o se hace SSL Bump real con CA empresarial.
2. **Bypass por VPN**: si un usuario instala una VPN y la usa, su tráfico va cifrado hacia el VPN provider, evadiendo Squid. **Mitigación**: bloquear puertos típicos de VPN (1194 OpenVPN, 51820 WireGuard, etc.) y dominios de VPN providers en la blacklist (`BL_proxy`).
3. **Aplicaciones que usan DoH**: navegadores que usan DNS over HTTPS pueden bypass el DNS interno. **Mitigación**: bloquear los servidores DoH conocidos.
4. **Tunneling sobre 443**: aplicaciones como Tor pueden tunneling por puerto 443. **Mitigación**: SSL Bump real con inspección de tráfico (mejora propuesta).

---

## R3.12 Capturas resumen

> 📷 **[CAPTURA: R3_packages_instalados.png]** — Squid y SquidGuard instalados.
> 📷 **[CAPTURA: R3_squid_general.png]** — Configuración de Squid.
> 📷 **[CAPTURA: R3_squidguard_common_acl.png]** — ACLs de SquidGuard.
> 📷 **[CAPTURA: R3_blacklist_descargada.png]** — Categorías UT1 disponibles.
> 📷 **[CAPTURA: R3_bug_dns_v4_first.png]** — Log del bug.
> 📷 **[CAPTURA: R3_workaround_aplicado.png]** — Workaround.
> 📷 **[CAPTURA: R3_playboy_bloqueado.png]** — Bloqueo de playboy.com.
> 📷 **[CAPTURA: R3_xvideos_bloqueado.png]** — Bloqueo de xvideos.com.
> 📷 **[CAPTURA: R3_google_OK.png]** — google.com permitido.
> 📷 **[CAPTURA: R3_portal_interno_OK.png]** — jcsp.net permitido.
> 📷 **[CAPTURA: R3_squid_log_bloqueos.png]** — Log de Squid con bloqueos.

---

## Referencias

- [1] F. Prigent, *Université Toulouse 1 Capitole Blacklists*. [En línea]. Disponible: https://dsi.ut-capitole.fr/blacklists/
- [2] Squid Cache Project, *Squid Documentation*. [En línea]. Disponible: http://www.squid-cache.org/Doc/
- [3] Squid Cache Project, "Squid 6.0 Release Notes — Removed Directives," 2023.
- [4] D. Wessels, *Squid: The Definitive Guide*. O'Reilly, 2004.
- [5] National Institute of Standards and Technology, *NIST SP 800-189: Resilient Interdomain Traffic Exchange*, NIST, 2019.

---

⬅ [R2 Control de Acceso](R2-Control-de-Acceso) · ➡ [R4 Plataformas y OS](R4-Plataformas-y-OS)
