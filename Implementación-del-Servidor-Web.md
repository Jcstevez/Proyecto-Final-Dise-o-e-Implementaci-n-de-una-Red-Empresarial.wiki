# 5.4 Implementación del Servidor Web (SRV-WEB)

Esta página documenta la implementación del **portal corporativo HTTPS** en la zona DMZ, sobre **Kali Linux 2025.2** con **Nginx 1.26**. Cumple el requerimiento R7.

---

## 5.4.1 Instalación del sistema operativo

### 5.4.1.1 Especificaciones de la VM

| Recurso | Valor |
|---|---|
| Imagen ISO | `kali-linux-2025.2-installer-amd64.iso` |
| vCPU | 1 |
| RAM | 2 GB |
| Disco virtual | 20 GB thin-provisioned |
| Adaptador de red | 1 (VMnet4 — DMZ) |

### 5.4.1.2 Instalación

Instalación gráfica estándar de Kali con las siguientes selecciones:
- Idioma: English
- Región: Colombia
- Teclado: Latin American
- Hostname: `SRV-WEB`
- Dominio: (vacío — el servidor no se une al AD)
- Usuario: `juanesot` (con contraseña fuerte)
- Particionado: Guided — entire disk (LVM)
- Software selection: **Top10 desktop**, sin escritorio adicional pesado (XFCE por defecto está OK)

Tras la instalación, se reinició y se accedió con el usuario `juanesot`.

> 📷 **[CAPTURA: 5.4_kali_uname.png]** — `uname -a` mostrando kernel 6.9 y arquitectura amd64.

---

## 5.4.2 Configuración de red

### 5.4.2.1 IP estática

Mediante NetworkManager CLI:

```bash
sudo nmcli con modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 10.0.64.18/28 \
  ipv4.gateway 10.0.64.17 \
  ipv4.dns 10.0.64.2 \
  ipv6.method disabled

sudo nmcli con down "Wired connection 1"
sudo nmcli con up "Wired connection 1"
```

### 5.4.2.2 Verificación

```bash
$ ip -4 addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 10.0.64.18/28 brd 10.0.64.31 scope global noprefixroute eth0

$ ip route
default via 10.0.64.17 dev eth0 proto static metric 100
10.0.64.16/28 dev eth0 proto kernel scope link src 10.0.64.18 metric 100

$ cat /etc/resolv.conf
search jcsp.local
nameserver 10.0.64.2

$ ping -c 2 10.0.64.17     # Gateway pfSense
$ ping -c 2 10.0.64.2      # DC (resolución DNS)
$ ping -c 2 1.1.1.1        # Internet via NAT
```

Todas las pruebas responden correctamente.

> 📷 **[CAPTURA: 5.4_kali_ip_route_dns.png]** — `ip addr`, `ip route` y `resolv.conf`.

---

## 5.4.3 Hardening básico de Kali

Aunque Kali no es la elección típica para producción, se aplicó hardening básico:

```bash
# Actualización completa
sudo apt update && sudo apt upgrade -y

# Configurar UFW (Uncomplicated Firewall) localmente
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.0.0.0/18 to any port 22 proto tcp comment 'SSH desde LAN'
sudo ufw allow from 10.0.0.0/18 to any port 443 proto tcp comment 'HTTPS desde LAN'
sudo ufw allow from 10.0.0.0/18 to any port 80 proto tcp comment 'HTTP desde LAN (redirect a 443)'
sudo ufw enable

# Verificar
sudo ufw status numbered
```

> 📷 **[CAPTURA: 5.4_ufw_status.png]** — `ufw status numbered` con las reglas activas.

> 📝 **Nota.** La defensa principal está en pfSense; UFW es una **segunda capa** local. Si pfSense fallara, UFW aún limitaría el acceso.

---

## 5.4.4 Configuración del servicio SSH

SSH se usa para administrar el servidor desde la LAN (R2).

```bash
sudo systemctl enable ssh --now
sudo systemctl status ssh
# Output: active (running)
```

Hardening de `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

Cambios aplicados:

```
Port 22
PermitRootLogin no
PasswordAuthentication yes      # En producción se preferiría llaves SSH
AllowUsers juanesot
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Recargar el servicio:

```bash
sudo systemctl restart ssh
```

### 5.4.4.1 Validación desde PC-Empleado-01 (LAN)

Desde Windows (con OpenSSH client):

```powershell
PS> ssh juanesot@10.0.64.18
juanesot@10.0.64.18's password: ********
Linux SRV-WEB 6.9.0-kali ...
juanesot@SRV-WEB:~$ hostname
SRV-WEB
juanesot@SRV-WEB:~$ ip -4 addr show eth0 | grep inet
    inet 10.0.64.18/28 ...
juanesot@SRV-WEB:~$ whoami
juanesot
```

> 📷 **[CAPTURA: R2_SSH_LAN_a_SRV-WEB_exitoso.png]** — Sesión SSH desde la LAN al servidor web.

---

## 5.4.5 Instalación de Nginx

```bash
sudo apt install nginx -y
sudo systemctl enable nginx --now
sudo systemctl status nginx
# Output: active (running)
```

Verificación inicial:

```bash
curl http://localhost
# Output: HTML por defecto de Nginx ("Welcome to nginx!")
```

---

## 5.4.6 Generación del certificado TLS autofirmado

### 5.4.6.1 Crear directorio para certificados

```bash
sudo mkdir -p /etc/nginx/ssl
cd /etc/nginx/ssl
```

### 5.4.6.2 Generar par de claves y certificado

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/jcsp.net.key \
  -out /etc/nginx/ssl/jcsp.net.crt \
  -subj "/C=CO/ST=Bogota/L=Bogota/O=SurConnect IT Solutions/OU=IT/CN=jcsp.net/emailAddress=admin@jcsp.net" \
  -addext "subjectAltName = DNS:jcsp.net,DNS:www.jcsp.net,IP:10.0.64.18"
```

Permisos restrictivos en la clave privada:

```bash
sudo chmod 600 /etc/nginx/ssl/jcsp.net.key
sudo chown root:root /etc/nginx/ssl/jcsp.net.*
```

Validación:

```bash
$ openssl x509 -in /etc/nginx/ssl/jcsp.net.crt -noout -subject -issuer -dates
subject=C=CO, ST=Bogota, L=Bogota, O=SurConnect IT Solutions, OU=IT, CN=jcsp.net
issuer=C=CO, ST=Bogota, L=Bogota, O=SurConnect IT Solutions, OU=IT, CN=jcsp.net
notBefore=May 17 12:00:00 2026 GMT
notAfter=May 17 12:00:00 2027 GMT

$ openssl x509 -in /etc/nginx/ssl/jcsp.net.crt -noout -ext subjectAltName
X509v3 Subject Alternative Name:
    DNS:jcsp.net, DNS:www.jcsp.net, IP Address:10.0.64.18
```

> 📝 **Para producción**: este certificado es **autofirmado**; los navegadores muestran advertencia. En un entorno real se usaría un certificado de una CA interna (Microsoft AD Certificate Services) o una pública (Let's Encrypt si la DMZ tuviera acceso desde Internet). En entornos productivos, la CA raíz se distribuye via GPO para que los clientes confíen automáticamente.

---

## 5.4.7 Configuración del sitio en Nginx

### 5.4.7.1 Crear el directorio del sitio

```bash
sudo mkdir -p /var/www/jcsp.net/html
sudo chown -R www-data:www-data /var/www/jcsp.net
```

### 5.4.7.2 Crear el archivo de configuración del sitio

```bash
sudo nano /etc/nginx/sites-available/jcsp.net
```

Contenido:

```nginx
# Redirección HTTP -> HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name jcsp.net www.jcsp.net;
    return 301 https://$host$request_uri;
}

# Sitio HTTPS
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name jcsp.net www.jcsp.net;

    ssl_certificate     /etc/nginx/ssl/jcsp.net.crt;
    ssl_certificate_key /etc/nginx/ssl/jcsp.net.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Headers de seguridad
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;

    root /var/www/jcsp.net/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/jcsp.net.access.log;
    error_log  /var/log/nginx/jcsp.net.error.log;
}
```

### 5.4.7.3 Habilitar el sitio

```bash
sudo ln -s /etc/nginx/sites-available/jcsp.net /etc/nginx/sites-enabled/

# Deshabilitar el default para evitar conflicto
sudo rm /etc/nginx/sites-enabled/default

# Validar sintaxis
sudo nginx -t
# Output: syntax is ok / test is successful

# Recargar
sudo systemctl reload nginx
```

---

## 5.4.8 Página de inicio del portal

`/var/www/jcsp.net/html/index.html`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SurConnect IT Solutions — Portal Corporativo</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .container {
            text-align: center;
            padding: 3rem;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
            max-width: 800px;
        }
        h1 { font-size: 2.8rem; margin-bottom: 1rem; }
        .subtitle { font-size: 1.2rem; opacity: 0.9; margin-bottom: 2rem; }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-top: 2rem;
        }
        .card {
            background: rgba(255, 255, 255, 0.15);
            padding: 1.5rem;
            border-radius: 8px;
            transition: transform 0.2s;
        }
        .card:hover { transform: translateY(-4px); }
        .footer { margin-top: 2rem; font-size: 0.85rem; opacity: 0.7; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🌐 SurConnect IT Solutions</h1>
        <p class="subtitle">Portal Corporativo Interno · Acceso Seguro HTTPS</p>

        <div class="grid">
            <div class="card">
                <h3>📰 Noticias</h3>
                <p>Comunicaciones internas</p>
            </div>
            <div class="card">
                <h3>📂 Recursos</h3>
                <p>Documentación y manuales</p>
            </div>
            <div class="card">
                <h3>🛠️ Soporte TI</h3>
                <p>Mesa de ayuda y tickets</p>
            </div>
            <div class="card">
                <h3>🔐 Seguridad</h3>
                <p>Políticas y mejores prácticas</p>
            </div>
        </div>

        <p class="footer">
            Portal servido por SRV-WEB · jcsp.net · Proyecto Final RCD 2026-1
        </p>
    </div>
</body>
</html>
```

> 📷 **[CAPTURA: 5.4_portal_navegador.png]** — Portal renderizado en Edge desde PC-Empleado-01.

---

## 5.4.9 Validación HTTPS desde PC-Empleado-01

### 5.4.9.1 Resolución DNS

```powershell
PS> nslookup jcsp.net
Server:  SRV-AD-DNS.jcsp.local
Address: 10.0.64.2

Name:    jcsp.net
Address: 10.0.64.18
```

### 5.4.9.2 Curl con bypass de certificado

```powershell
PS> curl.exe -k https://jcsp.net -I
HTTP/1.1 200 OK
Server: nginx/1.26
Content-Type: text/html
Strict-Transport-Security: max-age=31536000
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
...
```

### 5.4.9.3 Navegador

Abriendo `https://jcsp.net` en Edge:
- Aparece la advertencia clásica de certificado autofirmado.
- Al hacer "Advanced → Proceed", se carga el portal correctamente.

> 📷 **[CAPTURA: 5.4_https_browser_advertencia.png]** — Advertencia de certificado.
> 📷 **[CAPTURA: 5.4_portal_navegador.png]** — Portal cargado tras aceptar.

### 5.4.9.4 Validación de redirect HTTP → HTTPS

```powershell
PS> curl.exe -I http://jcsp.net
HTTP/1.1 301 Moved Permanently
Server: nginx/1.26
Location: https://jcsp.net/
```

---

## 5.4.10 Bloqueo desde fuera de la LAN

Tests de **seguridad perimetral**:

| Origen | Acción | Resultado esperado |
|---|---|---|
| **PC-Empleado-01 (LAN)** | `https://jcsp.net` | ✅ Carga el portal |
| **SRV-AD-DNS (SERVIDORES)** | `curl -k https://10.0.64.18` | ✅ Carga (regla de pfSense permite SERV → DMZ HTTPS si se requiere) |
| **SRV-WEB intentando hacia LAN** | `ping 10.0.0.20` | ❌ Bloqueado por pfSense (DMZ no inicia hacia LAN) |
| **Desde Internet (WAN)** | (no se expone) | N/A en este proyecto |

---

## 5.4.11 Exportación de configuración

| Elemento | Comando | Ubicación |
|---|---|---|
| `nginx.conf` | `cat /etc/nginx/nginx.conf` | `Configuraciones_PF_RCD_jcsp/Web/nginx.conf` |
| Sitio jcsp.net | `cat /etc/nginx/sites-available/jcsp.net` | `Configuraciones_PF_RCD_jcsp/Web/jcsp.net.conf` |
| Certificado público | `cat /etc/nginx/ssl/jcsp.net.crt` | `Configuraciones_PF_RCD_jcsp/Web/jcsp.net.crt` |
| Reglas UFW | `sudo ufw status numbered` | `Configuraciones_PF_RCD_jcsp/Web/ufw_rules.txt` |
| **NO** se exporta | la clave privada `jcsp.net.key` | — (motivo de seguridad) |

---

## 5.4.12 Capturas resumen

> 📷 **[CAPTURA: 5.4_kali_uname.png]** — Versión de Kali.
> 📷 **[CAPTURA: 5.4_kali_ip_route_dns.png]** — Configuración de red.
> 📷 **[CAPTURA: 5.4_ufw_status.png]** — Firewall local.
> 📷 **[CAPTURA: 5.4_nginx_status.png]** — Nginx corriendo.
> 📷 **[CAPTURA: 5.4_cert_validacion.png]** — Validación del certificado.
> 📷 **[CAPTURA: 5.4_portal_navegador.png]** — Portal en el navegador.
> 📷 **[CAPTURA: R2_SSH_LAN_a_SRV-WEB_exitoso.png]** — SSH funcional.

---

## Referencias

- [1] Nginx Inc., *Nginx Documentation*. [En línea]. Disponible: https://nginx.org/en/docs/
- [2] OpenSSL Project, *OpenSSL Documentation*. [En línea]. Disponible: https://www.openssl.org/docs/
- [3] T. Dierks y E. Rescorla, *RFC 5246 — The Transport Layer Security (TLS) Protocol Version 1.2*, IETF, 2008.
- [4] E. Rescorla, *RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3*, IETF, 2018.
- [5] OffSec, *Kali Linux Official Documentation*, 2025.

---

⬅ [5.3 Implementación SMB](5.3-Implementacion-SMB) · ➡ [5.5 Implementación Cliente](5.5-Implementacion-Cliente)
