# 7.2 Acceso al Portal Web

> *"El control de acceso perimetral no se mide solo por lo que permite, sino por lo que niega."*

Esta sección documenta la validación del **acceso permitido y denegado** al portal corporativo `jcsp.net` desde diferentes orígenes, demostrando que el control de acceso perimetral funciona según el diseño.

---

## 7.2.1 Casos de prueba diseñados

| # | Origen | Destino | Protocolo/Puerto | Resultado esperado | Captura |
|---|---|---|---|---|---|
| **A** | PC-Empleado-01 (LAN) | `https://jcsp.net` (443) | HTTPS | ✅ ALLOW — carga |
| **B** | PC-Empleado-01 (LAN) | `http://jcsp.net` (80) | HTTP | ✅ ALLOW — redirect 301 a HTTPS |
| **C** | PC-Empleado-01 (LAN) | `ssh juanesot@jcsp.net` (22) | SSH | ✅ ALLOW — login interactivo |
| **D** | SRV-AD-DNS (SERVIDORES) | `https://jcsp.net` (443) | HTTPS | ❌ DENY — bloqueado por regla SERVIDORES |
| **E** | SRV-WEB (DMZ) | `\\SRV-FILES\SoftwareAutorizado` | SMB (445) | ❌ DENY — bloqueado por regla DMZ |
| **F** | SRV-WEB (DMZ) | `10.0.0.20` (LAN, ping) | ICMP | ❌ DENY — bloqueado por regla DMZ |
| **G** | Internet simulado | `https://jcsp.net` (443) externo | HTTPS | ❌ DENY — no hay port-forward configurado |

---

## 7.2.2 Caso A — Acceso desde LAN (debe funcionar)

### Procedimiento

Desde **PC-Empleado-01** (10.0.0.20, sesión cualquiera):

1. Abrir Edge.
2. Escribir `https://jcsp.net` y presionar Enter.

### Resultado observado

1. Edge muestra advertencia de certificado (autofirmado): *"Your connection is not private"*.
2. Click en `Advanced → Continue to jcsp.net (unsafe)`.
3. Carga el portal corporativo de SurConnect IT Solutions.
4. Padlock del navegador en estado "Not secure" pero con conexión HTTPS activa.

### Trazas de red (capa por capa)

| Capa TCP/IP | Evento observado |
|---|---|
| Aplicación | `GET / HTTP/1.1 Host: jcsp.net` → respuesta `200 OK` con HTML |
| Transporte | TLS 1.3 handshake exitoso, sesión sobre TCP/443 |
| Internet | Origen 10.0.0.20 → Destino 10.0.64.18 (resuelto por DNS) |
| Enlace | Trama Ethernet pasa por pfSense, regla LAN→DMZ permite |

> 📷 **[CAPTURA: 7.2_caso_A_LAN_acceso_portal.png]** — Edge con `https://jcsp.net` cargado.
> 📷 **[CAPTURA: 7.2_caso_A_padlock.png]** — Padlock del navegador mostrando "Not secure" pero conexión HTTPS.

---

## 7.2.3 Caso B — Redirección HTTP→HTTPS (debe funcionar)

### Procedimiento

Desde PC-Empleado-01:

```cmd
> curl -I http://jcsp.net
```

### Resultado observado

```
HTTP/1.1 301 Moved Permanently
Server: nginx
Date: Tue, 19 May 2026 03:14:22 GMT
Content-Type: text/html
Content-Length: 169
Connection: keep-alive
Location: https://jcsp.net/
```

El servidor responde con redirect 301 a HTTPS, evidenciando que la configuración `return 301 https://$host$request_uri;` opera correctamente.

> 📷 **[CAPTURA: 7.2_caso_B_curl_redirect.png]** — Output de `curl -I` con 301 Moved Permanently.

---

## 7.2.4 Caso C — SSH desde LAN al SRV-WEB (debe funcionar)

### Procedimiento

Desde PC-Empleado-01:

```cmd
> ssh juanesot@10.0.64.18
```

### Resultado observado

```
The authenticity of host '10.0.64.18 (10.0.64.18)' can't be established.
ED25519 key fingerprint is SHA256:abc...
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes

juanesot@10.0.64.18's password: ****

Linux SRV-WEB 6.9.0-kali-amd64 #1 SMP PREEMPT_DYNAMIC ...
Last login: Tue May 19 02:34:11 2026 from 10.0.0.20

juanesot@SRV-WEB:~$ hostname
SRV-WEB

juanesot@SRV-WEB:~$ ip -4 addr show eth0 | grep inet
    inet 10.0.64.18/28 brd 10.0.64.31 scope global eth0

juanesot@SRV-WEB:~$ whoami
juanesot
```

> 📷 **[CAPTURA: 7.2_caso_C_SSH_LAN_a_DMZ.png]** — Sesión SSH establecida desde PC-Empleado-01 hacia SRV-WEB.

---

## 7.2.5 Caso D — Acceso desde SERVIDORES al portal (debe fallar)

> *Este caso valida que SERVIDORES no inicia tráfico hacia DMZ, según el principio de mínimo privilegio.*

### Procedimiento

Desde **SRV-AD-DNS** (RDP-conectado, sesión Administrator):

```powershell
PS C:\> Test-NetConnection jcsp.net -Port 443
```

### Resultado observado

```
WARNING: TCP connect to (10.0.64.18 : 443) failed
WARNING: Ping to 10.0.64.18 failed with status: TimedOut

ComputerName     : jcsp.net
RemoteAddress    : 10.0.64.18
RemotePort       : 443
InterfaceAlias   : Ethernet0
SourceAddress    : 10.0.64.2
TcpTestSucceeded : False
```

✅ **Resultado conforme al diseño.** SERVIDORES no inicia tráfico hacia DMZ. La regla del firewall en interfaz SERVIDORES bloquea el tráfico saliente hacia DMZ.

### En los logs de pfSense

`Status → System Logs → Firewall`:
```
@N block drop in log inet proto tcp from 10.0.64.2 to 10.0.64.18 port = 443
                  [SRV-AD-DNS intentando alcanzar SRV-WEB:443]
```

> 📷 **[CAPTURA: 7.2_caso_D_SERV_a_DMZ_bloqueado.png]** — Test-NetConnection fallido + log en pfSense.

---

## 7.2.6 Caso E — Acceso desde DMZ a SMB en SERVIDORES (debe fallar)

> *Crítico: si SRV-WEB se compromete (peor escenario), el atacante NO puede tocar SRV-FILES.*

### Procedimiento

Desde **SRV-WEB** (SSH-conectado como juanesot):

```bash
juanesot@SRV-WEB:~$ smbclient -L //10.0.64.3 -U "JCSP\Administrator"
```

### Resultado observado

```
Enter JCSP\Administrator's password: 
do_connect: Connection to 10.0.64.3 failed (Error NT_STATUS_CONNECTION_REFUSED)
```

O alternativamente con netcat:

```bash
juanesot@SRV-WEB:~$ nc -vz 10.0.64.3 445
nc: connect to 10.0.64.3 port 445 (tcp) failed: Connection refused
```

✅ **Resultado conforme al diseño.** DMZ no puede iniciar tráfico hacia SERVIDORES (regla en interfaz DMZ bloquea destino SERVIDORES net excepto puerto 53/DNS).

> 📷 **[CAPTURA: 7.2_caso_E_DMZ_a_SERV_bloqueado.png]** — `nc -vz` fallido desde SRV-WEB hacia SRV-FILES:445.

---

## 7.2.7 Caso F — Ping desde DMZ a LAN (debe fallar)

### Procedimiento

Desde **SRV-WEB**:

```bash
juanesot@SRV-WEB:~$ ping -c 4 10.0.0.20
```

### Resultado observado

```
PING 10.0.0.20 (10.0.0.20) 56(84) bytes of data.
^C
--- 10.0.0.20 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3074ms
```

✅ **Resultado conforme al diseño.** DMZ no puede iniciar tráfico hacia LAN.

### En los logs de pfSense

```
@N block drop in log inet proto icmp from 10.0.64.18 to 10.0.0.20
                  [SRV-WEB intentando ping a PC-Empleado-01]
```

> 📷 **[CAPTURA: 7.2_caso_F_DMZ_a_LAN_bloqueado.png]** — Ping fallido desde SRV-WEB a PC-Empleado-01.

---

## 7.2.8 Caso G — Acceso desde Internet (debe fallar)

### Contexto

El proyecto **no expone** el portal a Internet (no hay port-forward configurado). Esto es una decisión deliberada documentada en R1: el portal es **intranet corporativa**.

### Validación

No es posible probar acceso "real" desde Internet sin exponer el laboratorio. Como prueba representativa, se verifica que **no exista** una regla NAT inbound:

`Firewall → NAT → Port Forward`:
- **Lista vacía** (sin port-forwards).

`Firewall → NAT → 1:1`:
- **Lista vacía**.

Adicionalmente, las reglas en WAN no permiten tráfico entrante:

`Firewall → Rules → WAN`:
- Sin reglas custom; tráfico bloqueado por regla implícita.

> 📷 **[CAPTURA: 7.2_caso_G_pfSense_NAT_vacio.png]** — `Firewall → NAT → Port Forward` mostrando lista vacía.

### ¿Cómo se publicaría en una segunda iteración?

Si se quisiera exponer el portal a Internet (escenario futuro, [9.2 Mejoras Propuestas](9.2-Mejoras-Propuestas)):

1. **Port-forward** en `Firewall → NAT → Port Forward`:
   - Interface: WAN
   - Protocol: TCP
   - Destination: WAN address
   - Destination port: 443
   - Redirect target IP: 10.0.64.18
   - Redirect target port: 443
2. **Regla de firewall WAN** automáticamente generada para permitir el tráfico entrante.
3. **Certificado emitido por CA pública** (Let's Encrypt) en lugar del autofirmado, para evitar advertencias en navegadores externos.
4. **WAF** opcional (ModSecurity sobre Nginx, o servicio cloud).

---

## 7.2.9 Resumen de validación

### Tabla 7.2.1 — Consolidado de resultados

| Caso | Origen | Destino | Esperado | Observado | Conclusión |
|---|---|---|---|---|---|
| A | LAN (PC-Empleado-01) | DMZ (jcsp.net:443) | ✅ ALLOW | ✅ Carga | ✅ Cumple |
| B | LAN | DMZ (jcsp.net:80) | ✅ ALLOW + Redirect | ✅ Redirect 301 | ✅ Cumple |
| C | LAN | DMZ (SRV-WEB:22 SSH) | ✅ ALLOW | ✅ Login | ✅ Cumple |
| D | SERVIDORES | DMZ | ❌ DENY | ❌ TimedOut | ✅ Cumple |
| E | DMZ | SERVIDORES (445) | ❌ DENY | ❌ Refused | ✅ Cumple |
| F | DMZ | LAN (ICMP) | ❌ DENY | ❌ 100% loss | ✅ Cumple |
| G | Internet | DMZ | ❌ DENY (no expuesto) | ❌ Sin NAT | ✅ Cumple |

**Resultado:** **7/7 casos pasan**. El control de acceso perimetral opera estrictamente según el diseño.

---

## 7.2.10 Métricas e interpretación

Aunque el proyecto académico no exige métricas de performance, se documentan algunas observaciones para análisis de juicio de ingeniería:

| Métrica | Valor observado |
|---|---|
| Tiempo de respuesta HTTPS (LAN→DMZ) | ~5–15 ms (latencia despreciable, mismo host físico) |
| Throughput SSH (LAN→DMZ) | Suficiente para administración (no se hizo prueba de carga) |
| Tasa de paquetes bloqueados en pfSense durante pruebas | ~30 bloqueos registrados en logs durante 1 hora de pruebas |

---

## 7.2.11 Capturas consolidadas

| # | Archivo | Caso |
|---|---|---|
| 1 | `7.2_caso_A_LAN_acceso_portal.png` | A: portal carga desde LAN |
| 2 | `7.2_caso_A_padlock.png` | A: HTTPS activo (cert autofirmado) |
| 3 | `7.2_caso_B_curl_redirect.png` | B: redirect 301 HTTP→HTTPS |
| 4 | `7.2_caso_C_SSH_LAN_a_DMZ.png` | C: sesión SSH desde LAN a SRV-WEB |
| 5 | `7.2_caso_D_SERV_a_DMZ_bloqueado.png` | D: SERVIDORES no llega a DMZ |
| 6 | `7.2_caso_E_DMZ_a_SERV_bloqueado.png` | E: DMZ no llega a SERVIDORES |
| 7 | `7.2_caso_F_DMZ_a_LAN_bloqueado.png` | F: DMZ no llega a LAN (ping fail) |
| 8 | `7.2_caso_G_pfSense_NAT_vacio.png` | G: no hay port-forward |
| 9 | `7.2_pfSense_firewall_logs.png` | Logs de bloqueos durante pruebas |

---

## 7.2.12 Conclusión

El portal corporativo `https://jcsp.net` es **accesible exclusivamente desde la LAN**, conforme al diseño. La validación demuestra empíricamente que:

1. Los usuarios de la LAN acceden sin restricciones funcionales (solo la advertencia esperada de certificado autofirmado).
2. Los servidores internos no pueden iniciar tráfico hacia DMZ (defensa contra lateral movement).
3. La DMZ no puede tocar SERVIDORES ni LAN (contención del blast radius).
4. Internet no tiene acceso al portal (deliberado).

Estas propiedades cumplen los requerimientos del Gerente de TI y aplican el principio de mínimo privilegio en toda la matriz inter-zona.

---

⬅ [7.1 Validación por Rol](7.1-Validacion-por-Rol) · ➡ [7.3 Escenario de Falla Simulada](7.3-Escenario-de-Falla-Simulada)
