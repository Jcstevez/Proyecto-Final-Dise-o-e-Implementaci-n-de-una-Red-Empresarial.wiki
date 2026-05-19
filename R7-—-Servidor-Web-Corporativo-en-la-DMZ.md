# R7 — Servidor Web Corporativo en la DMZ

> **Enunciado (R7):** *"La organización requiere un servidor web en la DMZ que aloje el portal corporativo de SurConnect IT Solutions. Los usuarios de la LAN deben poder acceder a este portal desde sus equipos a través de un navegador web. El nombre del sitio web debe seguir el formato: iniciales_estudiantes.net (ej. jmalk.net), resuelto por el servidor de nombres de la red."*

---

## R7.1 Resumen del cumplimiento

| Requisito del enunciado | Estado | Evidencia |
|---|---|---|
| Servidor web alojado en la **DMZ** | ✅ Cumplido | SRV-WEB (10.0.64.18) en zona DMZ (10.0.64.16/28) |
| Acceso **desde la LAN** | ✅ Cumplido | `https://jcsp.net` carga desde PC-Empleado-01 |
| Nombre con formato `iniciales.net` | ✅ Cumplido | **`jcsp.net`** (Juan Camilo + Sofía Prada) |
| Resolución por el **servidor de nombres** | ✅ Cumplido | Zona forward `jcsp.net` en SRV-AD-DNS |
| Acceso **seguro** | ✅ Cumplido | HTTPS con certificado TLS; HTTP redirige a HTTPS |

---

## R7.2 Tecnología del servidor web

### R7.2.1 Selección: Nginx

| Alternativa | Pros | Contras | Decisión |
|---|---|---|---|
| **Nginx 1.26** ✅ | Liviano; configuración declarativa simple; arquitectura event-driven de alto rendimiento; soporte nativo de TLS | Menos módulos dinámicos que Apache | ✅ Seleccionado |
| Apache 2.4 | Más módulos; .htaccess flexible | Modelo prefork más pesado en RAM | Descartado |
| IIS (Windows) | Integración con Windows Auth | Mayor superficie de ataque por defecto; requiere licencia Windows Server | Descartado |
| Caddy | TLS automático con Let's Encrypt | Comunidad menor; menos documentación académica | Descartado |

**Justificación**: Nginx es el servidor web más usado en sitios públicos a nivel mundial [1] y consume mínimos recursos, lo que lo hace adecuado para una VM con 1 vCPU / 2 GB RAM. La configuración por archivos `nginx.conf` es legible y versionable.

### R7.2.2 Versiones exactas

| Componente | Versión | Origen |
|---|---|---|
| Sistema operativo | Kali Linux 2025.2 (rolling) | Debian base |
| Nginx | 1.26.x | Paquete `nginx-full` de Kali repos |
| OpenSSL | 3.3.x | Sistema |

---

## R7.3 Configuración de Nginx

### R7.3.1 Instalación

```bash
sudo apt update
sudo apt install -y nginx-full
sudo systemctl enable nginx
sudo systemctl start nginx
```

### R7.3.2 Estructura de directorios

```
/etc/nginx/
├── nginx.conf                  # Config principal
├── sites-available/
│   └── jcsp.net.conf           # Server block para jcsp.net
├── sites-enabled/
│   └── jcsp.net.conf -> ../sites-available/jcsp.net.conf
└── ssl/
    ├── jcsp.net.crt            # Certificado autofirmado
    └── jcsp.net.key            # Llave privada

/var/www/jcsp.net/
└── html/
    ├── index.html              # Página principal
    ├── css/                    # Hojas de estilo
    └── assets/                 # Imágenes y logos
```

### R7.3.3 Generación del certificado TLS

Certificado **autofirmado** válido por 365 días (suficiente para un proyecto académico):

```bash
sudo mkdir -p /etc/nginx/ssl

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/jcsp.net.key \
    -out /etc/nginx/ssl/jcsp.net.crt \
    -subj "/C=CO/ST=Bogota/L=Bogota/O=SurConnect IT Solutions/OU=IT/CN=jcsp.net"

sudo chmod 600 /etc/nginx/ssl/jcsp.net.key
```

Verificación del certificado:

```bash
openssl x509 -in /etc/nginx/ssl/jcsp.net.crt -noout -subject -dates
# subject= /C=CO/ST=Bogota/L=Bogota/O=SurConnect IT Solutions/OU=IT/CN=jcsp.net
# notBefore=May 18 14:32:11 2026 GMT
# notAfter=May 18 14:32:11 2027 GMT
```

> 💡 **En producción**, se usaría un certificado emitido por una **CA interna** (que el AD podría implementar con AD Certificate Services) y se distribuiría la CA raíz a los clientes vía GPO. Esto eliminaría las advertencias del navegador. En este proyecto académico, se acepta la advertencia *"Your connection is not private"* del navegador como esperada.

### R7.3.4 Server block para jcsp.net

Archivo `/etc/nginx/sites-available/jcsp.net.conf`:

```nginx
# Redireccionar todo el tráfico HTTP a HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name jcsp.net www.jcsp.net;
    return 301 https://$host$request_uri;
}

# Servidor HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name jcsp.net www.jcsp.net;

    # Certificado TLS
    ssl_certificate     /etc/nginx/ssl/jcsp.net.crt;
    ssl_certificate_key /etc/nginx/ssl/jcsp.net.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Cabeceras de seguridad básicas
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000" always;

    # Raíz del sitio
    root /var/www/jcsp.net/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Ocultar la versión de Nginx en errores
    server_tokens off;
}
```

### R7.3.5 Habilitar el sitio

```bash
sudo ln -s /etc/nginx/sites-available/jcsp.net.conf /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default       # Eliminar el sitio por defecto
sudo nginx -t                                      # Test de sintaxis
sudo systemctl reload nginx
```

Output esperado de `nginx -t`:
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

> 📷 **[CAPTURA: R7_nginx_t_OK.png]** — Output de `nginx -t` exitoso.

---

## R7.4 Contenido del portal corporativo

Página `index.html` con información de SurConnect IT Solutions:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SurConnect IT Solutions — Portal Corporativo</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>SurConnect IT Solutions</h1>
        <p>Outsourcing de TI · Sudamérica</p>
    </header>

    <main>
        <section>
            <h2>Acerca de Nosotros</h2>
            <p>SurConnect IT Solutions es una empresa con sede en Colombia
               que ofrece servicios de outsourcing de TI a lo largo de Sudamérica.</p>
        </section>

        <section>
            <h2>Servicios</h2>
            <ul>
                <li>Desarrollo de software</li>
                <li>Operaciones de ciberseguridad</li>
                <li>Centros de datos</li>
                <li>Operaciones en la nube</li>
                <li>Infraestructura de TI</li>
            </ul>
        </section>

        <section>
            <h2>Información Corporativa</h2>
            <p>9 000+ empleados · Crecimiento proyectado del 30 % en 5 años</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 SurConnect IT Solutions · Portal interno</p>
    </footer>
</body>
</html>
```

(Diseñado con CSS simple para verse profesional; ver capturas).

> 📷 **[CAPTURA: R7_portal_jcsp_net.png]** — Portal cargando en el navegador.

---

## R7.5 Resolución DNS del dominio jcsp.net

Para que `jcsp.net` resuelva desde la LAN, se configuró una **zona forward autoritativa** en SRV-AD-DNS.

### R7.5.1 Pregunta clave del enunciado

> ❓ *"¿Debe el servidor DNS que resuelve el dominio corporativo estar en la DMZ o en la zona de servidores internos? ¿Qué implicaciones de seguridad tiene esta decisión?"*

**Respuesta:** **en la zona de servidores internos**, por las siguientes razones:

1. **El DNS interno ya existe** (SRV-AD-DNS sirve también a AD). Crear otro DNS en DMZ duplicaría infraestructura sin razón.
2. **Confidencialidad del namespace interno**: si el DNS estuviera en DMZ y expuesto a Internet, atacantes podrían enumerar nuestros recursos internos (`SRV-AD-DNS`, `SRV-FILES`, etc.).
3. **Split-horizon DNS**: en escenarios productivos, se implementa una vista interna (con todos los registros) y una vista externa (solo lo público). Aquí simplificamos y usamos solo vista interna porque el portal **solo se accede desde LAN**.
4. **Solo los hosts internos necesitan resolver `jcsp.net`**: la LAN consulta a SRV-AD-DNS (anunciado por DHCP), SRV-WEB (en DMZ) tiene a SRV-AD-DNS como DNS por su configuración estática.

### R7.5.2 Configuración de la zona

En el DNS Manager de SRV-AD-DNS:

1. `Forward Lookup Zones → New Zone → Primary Zone`
2. Zone name: `jcsp.net`
3. Storage: **AD-integrated** (zona se replica con DCs futuros)
4. Dynamic update: **Secure only**

### R7.5.3 Registros A creados

| Nombre | Tipo | TTL | Datos |
|---|---|---|---|
| `(same as parent folder)` | SOA | — | SRV-AD-DNS.jcsp.local. hostmaster.jcsp.net. ... |
| `(same as parent folder)` | NS | — | SRV-AD-DNS.jcsp.local. |
| `(same as parent folder)` | **A** | 3600 | **10.0.64.18** |
| `www` | **A** | 3600 | **10.0.64.18** |

Equivalente PowerShell:

```powershell
Add-DnsServerPrimaryZone -Name "jcsp.net" -ReplicationScope "Domain"

Add-DnsServerResourceRecordA -ZoneName "jcsp.net" `
                              -Name "@" `
                              -IPv4Address "10.0.64.18"

Add-DnsServerResourceRecordA -ZoneName "jcsp.net" `
                              -Name "www" `
                              -IPv4Address "10.0.64.18"
```

> 📷 **[CAPTURA: R7_DNS_zona_jcsp_net.png]** — DNS Manager mostrando la zona `jcsp.net` con sus registros A.

---

## R7.6 Reglas de firewall asociadas

Para que el tráfico HTTPS llegue desde LAN a DMZ:

`Firewall → Rules → LAN`:

| # | Action | Proto | Source | Dest | Port | Description |
|---|---|---|---|---|---|---|
| 9 | ✅ Pass | TCP | LAN net | DMZ net | **443** | HTTPS hacia portal corporativo (R7) |
| (extra) | ✅ Pass | TCP | LAN net | DMZ net | **80** | HTTP → permite el redirect a HTTPS |
| (extra) | ✅ Pass | TCP | LAN net | DMZ net | **22** | SSH para administración (R2) |

> ⚠️ **Internet NO accede al portal**: no hay regla de port-forward desde WAN. Si en el futuro se publicara, se haría con `Firewall → NAT → Port Forward` con destino 10.0.64.18:443. Esto se discute en [9.2 Mejoras Propuestas](9.2-Mejoras-Propuestas).

---

## R7.7 Validación funcional

### R7.7.1 Resolución DNS

Desde PC-Empleado-01 (LAN):

```cmd
> nslookup jcsp.net
Server:  SRV-AD-DNS.jcsp.local
Address: 10.0.64.2

Name:    jcsp.net
Address: 10.0.64.18
```

```cmd
> nslookup www.jcsp.net
Server:  SRV-AD-DNS.jcsp.local
Address: 10.0.64.2

Name:    www.jcsp.net
Address: 10.0.64.18
```

> 📷 **[CAPTURA: R7_nslookup_jcsp_net.png]** — Resolución exitosa de `jcsp.net` a `10.0.64.18`.

### R7.7.2 Conectividad TCP/443

```cmd
> Test-NetConnection -ComputerName jcsp.net -Port 443

ComputerName     : jcsp.net
RemoteAddress    : 10.0.64.18
RemotePort       : 443
TcpTestSucceeded : True
```

> 📷 **[CAPTURA: R7_Test-NetConnection_443.png]** — Test exitoso al puerto 443.

### R7.7.3 Acceso desde el navegador

Abrir Edge en PC-Empleado-01 → escribir `https://jcsp.net` → press Enter:

1. **Advertencia del navegador**: *"Your connection is not private"* (esperada por certificado autofirmado).
2. Click en `Advanced → Continue to jcsp.net (unsafe)`.
3. Carga el portal con HTML/CSS de SurConnect IT Solutions.

> 📷 **[CAPTURA: R7_portal_carga_edge.png]** — Portal `jcsp.net` cargando en Edge.
> 📷 **[CAPTURA: R7_HTTPS_padlock.png]** — Pestaña del navegador con icono HTTPS (aunque sea autofirmado).

### R7.7.4 Redirección HTTP → HTTPS

Probar `http://jcsp.net` en el navegador → automáticamente redirige a `https://jcsp.net`.

```cmd
> curl -I http://jcsp.net
HTTP/1.1 301 Moved Permanently
Server: nginx
Location: https://jcsp.net/
```

> 📷 **[CAPTURA: R7_curl_redirect_301.png]** — `curl` mostrando redirect 301 HTTP→HTTPS.

---

## R7.8 Validación de seguridad de la DMZ

Como verificación de la segmentación, se confirmó que:

| Prueba | Resultado |
|---|---|
| LAN → `https://jcsp.net` | ✅ Carga |
| LAN → `ssh juanesot@10.0.64.18` | ✅ Conecta (admin remoto) |
| **SRV-WEB → SRV-FILES (445)** | ❌ Bloqueado por firewall (regla en DMZ) |
| **SRV-WEB → PC-Empleado-01 (cualquier puerto)** | ❌ Bloqueado por firewall |
| Internet (simulado) → puerto 443 de SRV-WEB | ❌ Bloqueado (no hay port-forward) |

Esto confirma que la DMZ está **aislada según diseño**: si SRV-WEB se compromete (hipotéticamente), el atacante no puede pivotear hacia SERVIDORES ni LAN.

---

## R7.9 Capturas de evidencia

| # | Archivo | Descripción |
|---|---|---|
| 1 | `R7_nginx_t_OK.png` | Test de configuración de Nginx exitoso |
| 2 | `R7_DNS_zona_jcsp_net.png` | DNS Manager mostrando la zona jcsp.net con registros A |
| 3 | `R7_nslookup_jcsp_net.png` | `nslookup jcsp.net` resolviendo a 10.0.64.18 |
| 4 | `R7_Test-NetConnection_443.png` | Test TCP/443 exitoso a jcsp.net |
| 5 | `R7_portal_carga_edge.png` | Portal `https://jcsp.net` cargando en Edge desde LAN |
| 6 | `R7_HTTPS_padlock.png` | Padlock/info del navegador mostrando conexión HTTPS |
| 7 | `R7_curl_redirect_301.png` | Redirección HTTP → HTTPS validada con curl |
| 8 | `R7_portal_jcsp_net.png` | Página principal del portal con información de SurConnect |

---

## R7.10 Pregunta guía del enunciado (recap)

> ❓ *"¿Qué protocolo garantiza la confidencialidad del tráfico web entre el cliente y el servidor?"*

**Respuesta:** **HTTPS** = HTTP sobre TLS (Transport Layer Security). TLS cifra el contenido del tráfico HTTP, previniendo *eavesdropping* (espionaje) y *tampering* (manipulación) en tránsito. Se usa el puerto **TCP 443** por convención. En este proyecto se implementa TLS 1.2 y 1.3 con un certificado autofirmado.

> ❓ *"¿Cómo se gestiona la resolución del nombre del dominio corporativo dentro de la red?"*

**Respuesta:** mediante una **zona DNS forward autoritativa** alojada en el DNS interno (SRV-AD-DNS). Los clientes de la LAN reciben la IP de SRV-AD-DNS como su DNS preferido (via DHCP). Al consultar `jcsp.net`, el flujo es:

```
PC-Empleado-01 → "¿quién es jcsp.net?" → SRV-AD-DNS
SRV-AD-DNS (autoritativo de jcsp.net) → "10.0.64.18"
PC-Empleado-01 → conecta a 10.0.64.18:443
```

Como `jcsp.net` no está delegado en Internet, esta resolución **solo funciona dentro de la red corporativa**. Es una característica deseable: el dominio corporativo no es resoluble por terceros.

---

## Referencias

- [1] Netcraft, "May 2025 Web Server Survey," *netcraft.com*, 2025.
- [2] T. Dierks y E. Rescorla, *RFC 5246 — The Transport Layer Security (TLS) Protocol Version 1.2*, IETF, ago. 2008.
- [3] E. Rescorla, *RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, ago. 2018.
- [4] P. Mockapetris, *RFC 1035 — Domain names — implementation and specification*, IETF, nov. 1987.
- [5] Nginx, *Nginx Documentation*. [En línea]. Disponible: https://nginx.org/en/docs/

---

⬅ [R6 Distribución de Software](R6-Distribucion-de-Software) · ➡ [7.1 Validación por Rol](7.1-Validacion-por-Rol)
