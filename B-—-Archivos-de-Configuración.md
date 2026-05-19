# B — Archivos de Configuración

Este anexo documenta los archivos de configuración exportados de cada equipo de la infraestructura. Es el insumo necesario para **reproducir la implementación** desde cero o auditar el estado actual.

> 📦 **Ubicación de los archivos en el repositorio**: `/configs/<equipo>/` dentro del repo de GitHub. La estructura espejo la sección B.1.

---

## B.1 Estructura del directorio de configuraciones

```
configs/
├── pfSense/
│   ├── config.xml                          ← Configuración completa exportada de pfSense
│   ├── squid.conf                          ← Config Squid (puede regenerarse vía GUI)
│   ├── squidGuard.conf                     ← Config SquidGuard
│   └── README.md                           ← Instrucciones de restauración
│
├── SRV-AD-DNS/
│   ├── ad_users.csv                        ← Export de usuarios del AD
│   ├── ad_groups.csv                       ← Export de grupos
│   ├── ad_ous.csv                          ← Export de OUs
│   ├── GPO_Empleados_backup.zip            ← Backup-GPO de GPO_Empleados
│   ├── GPO_Restriccion_Software_backup.zip ← Backup-GPO de SRP
│   ├── DNS_zones_export.txt                ← Zonas DNS (jcsp.local, jcsp.net)
│   └── DefaultDomainPolicy_settings.txt    ← Policies de password y lockout
│
├── SRV-FILES/
│   ├── smbshare_config.txt                 ← Output de Get-SmbShare + Get-SmbShareAccess
│   ├── ntfs_acl_export.txt                 ← Output de Get-Acl en C:\Shares\SoftwareAutorizado
│   └── README.md                           ← Procedimiento de re-creación
│
├── SRV-WEB/
│   ├── nginx.conf                          ← Config principal de Nginx
│   ├── sites-available_jcsp.net.conf       ← Server block para jcsp.net
│   ├── jcsp.net.crt                        ← Certificado público (NO subir la .key)
│   ├── jcsp.net.key.gpg                    ← Llave privada cifrada con GPG
│   ├── ip_configuration.txt                ← Output de `ip addr` y `ip route`
│   └── README.md
│
└── PC-Empleado-01/
    ├── ipconfig_output.txt                 ← Output de `ipconfig /all`
    ├── gpresult_empleado01.html            ← gpresult del usuario empleado01
    ├── gpresult_soporte01.html             ← gpresult del usuario soporte01
    └── README.md
```

---

## B.2 pfSense — config.xml

### B.2.1 Cómo se obtuvo

`Diagnostics → Backup & Restore → Download configuration as XML`:

```
[Encryption: deshabilitado para versión de respaldo]
[Backup area: ALL]
[Do not backup package information: ☐ unchecked]
[Do not backup RRD data: ☑ checked (no relevante para nosotros)]
```

Resultado: archivo `config-pfsense-jcsp-<fecha>.xml`.

### B.2.2 Contenido

El XML contiene **toda** la configuración:
- Interfaces (em0–em3) con sus IPs y opciones.
- Reglas de firewall por interfaz (todas las que están en `Firewall → Rules`).
- NAT (Outbound, Port Forward, 1:1).
- Servicios (DHCP Server, DNS Resolver, NTP).
- Configuración de Squid y SquidGuard (paquetes).
- Usuarios y certificados.
- Reservas DHCP estáticas.

### B.2.3 Restauración

En una nueva instancia de pfSense:

1. Instalar pfSense CE 2.7.2 sobre VMware (1 vCPU, 1 GB RAM, 4 NICs como en sección 5.1).
2. Asignar interfaces por consola con la opción 1.
3. Acceder a la GUI vía 192.168.1.1 (default) desde un equipo conectado al em1.
4. `Diagnostics → Backup & Restore → Restore configuration` y subir el `config.xml`.
5. Reiniciar pfSense.

Tras el reinicio, el firewall queda exactamente como estaba. **Excepción**: el bug `dns_v4_first` puede requerir aplicar el workaround sed después.

### B.2.4 Archivos adicionales

- `squid.conf` — generado en `/usr/local/etc/squid/squid.conf`. Útil para revisión manual.
- `squidGuard.conf` — generado en `/usr/local/etc/squidGuard/squidGuard.conf`.

---

## B.3 SRV-AD-DNS — Active Directory + DNS

### B.3.1 Export de usuarios

```powershell
Get-ADUser -Filter * -Properties * | Select-Object SamAccountName, Name, Enabled, MemberOf, DistinguishedName |
    Export-Csv -Path C:\export\ad_users.csv -NoTypeInformation -Encoding UTF8
```

### B.3.2 Export de grupos

```powershell
Get-ADGroup -Filter * -Properties * | Select-Object Name, GroupCategory, GroupScope, Members |
    Export-Csv -Path C:\export\ad_groups.csv -NoTypeInformation
```

### B.3.3 Export de OUs

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName |
    Export-Csv -Path C:\export\ad_ous.csv -NoTypeInformation
```

### B.3.4 Backup de GPOs

```powershell
# Backup completo de todas las GPOs custom
Backup-Gpo -All -Path C:\export\GPOs

# O específicas:
Backup-Gpo -Name "GPO_Empleados" -Path C:\export\GPOs
Backup-Gpo -Name "GPO_Restriccion_Software" -Path C:\export\GPOs
```

El backup genera un directorio con XML y archivos auxiliares, comprimible a `.zip`.

### B.3.5 Restauración de GPOs

```powershell
Restore-Gpo -Name "GPO_Empleados" -Path C:\export\GPOs
Restore-Gpo -Name "GPO_Restriccion_Software" -Path C:\export\GPOs
```

### B.3.6 Export de zonas DNS

```powershell
dnscmd /ZoneExport jcsp.local jcsp.local.dns
dnscmd /ZoneExport jcsp.net   jcsp.net.dns

# Los archivos resultantes están en:
# C:\Windows\System32\dns\jcsp.local.dns
# C:\Windows\System32\dns\jcsp.net.dns
```

### B.3.7 Default Domain Policy settings

```powershell
Get-ADDefaultDomainPasswordPolicy | Out-File C:\export\DefaultDomainPolicy_settings.txt
```

Output guardado:

```
ComplexityEnabled           : True
LockoutDuration             : 00:30:00
LockoutObservationWindow    : 00:30:00
LockoutThreshold            : 3
MinPasswordAge              : 1.00:00:00
MaxPasswordAge              : 42.00:00:00
MinPasswordLength           : 10
PasswordHistoryCount        : 24
ReversibleEncryptionEnabled : False
```

---

## B.4 SRV-FILES — Configuración SMB

### B.4.1 Export del share

```powershell
Get-SmbShare -Name "SoftwareAutorizado" | Format-List * > C:\export\smbshare_config.txt
Get-SmbShareAccess -Name "SoftwareAutorizado" >> C:\export\smbshare_config.txt
```

Output:
```
Name              : SoftwareAutorizado
Path              : C:\Shares\SoftwareAutorizado
Description       : Repositorio centralizado de software autorizado
EncryptData       : False
CurrentUsers      : 0
...

Name              ScopeName AccountName            AccessControlType AccessRight
----              --------- -----------            ----------------- -----------
SoftwareAutorizado *         JCSP\Soporte-tecnico   Allow             Full
SoftwareAutorizado *         JCSP\Domain Admins     Allow             Full
```

### B.4.2 Export NTFS

```powershell
Get-Acl C:\Shares\SoftwareAutorizado | Format-List * > C:\export\ntfs_acl_export.txt
(Get-Acl C:\Shares\SoftwareAutorizado).Access | Format-Table -AutoSize >> C:\export\ntfs_acl_export.txt
```

### B.4.3 Re-creación rápida del share

```powershell
# Suponiendo que SRV-FILES está unido al dominio:
New-Item -Path C:\Shares\SoftwareAutorizado -ItemType Directory -Force

New-SmbShare -Name "SoftwareAutorizado" `
             -Path "C:\Shares\SoftwareAutorizado" `
             -FullAccess "JCSP\Soporte-tecnico","JCSP\Domain Admins"

Revoke-SmbShareAccess -Name "SoftwareAutorizado" -AccountName "Everyone" -Force
```

---

## B.5 SRV-WEB — Nginx

### B.5.1 Archivos clave

```
/etc/nginx/nginx.conf                    # Configuración global de Nginx
/etc/nginx/sites-available/jcsp.net.conf # Server block para jcsp.net
/etc/nginx/sites-enabled/jcsp.net.conf   # Symlink al anterior
/etc/nginx/ssl/jcsp.net.crt              # Certificado público
/etc/nginx/ssl/jcsp.net.key              # ⚠️ Llave privada — NO subir al repo público
/var/www/jcsp.net/html/                  # Contenido del portal
```

### B.5.2 Export por scp

Desde un cliente con acceso SSH al servidor:

```bash
scp juanesot@10.0.64.18:/etc/nginx/nginx.conf                       ./configs/SRV-WEB/
scp juanesot@10.0.64.18:/etc/nginx/sites-available/jcsp.net.conf    ./configs/SRV-WEB/
scp juanesot@10.0.64.18:/etc/nginx/ssl/jcsp.net.crt                 ./configs/SRV-WEB/

# La llave privada se cifra antes de subir al repo:
scp juanesot@10.0.64.18:/etc/nginx/ssl/jcsp.net.key                  /tmp/
gpg --symmetric --cipher-algo AES256 -o ./configs/SRV-WEB/jcsp.net.key.gpg /tmp/jcsp.net.key
shred -u /tmp/jcsp.net.key
```

### B.5.3 Información de red

```bash
ssh juanesot@10.0.64.18 "ip addr show eth0; ip route; cat /etc/resolv.conf" > ./configs/SRV-WEB/ip_configuration.txt
```

### B.5.4 Restauración

En un nuevo Kali Linux:

```bash
sudo apt update && sudo apt install -y nginx-full openssl
sudo mkdir -p /etc/nginx/ssl /var/www/jcsp.net/html

# Copiar configuración
sudo cp configs/SRV-WEB/jcsp.net.conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/jcsp.net.conf /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default

# Descifrar y copiar TLS
gpg --decrypt configs/SRV-WEB/jcsp.net.key.gpg | sudo tee /etc/nginx/ssl/jcsp.net.key > /dev/null
sudo cp configs/SRV-WEB/jcsp.net.crt /etc/nginx/ssl/
sudo chmod 600 /etc/nginx/ssl/jcsp.net.key

# Copiar contenido del portal
sudo cp -r configs/SRV-WEB/www/* /var/www/jcsp.net/html/

# Validar y arrancar
sudo nginx -t && sudo systemctl reload nginx
```

---

## B.6 PC-Empleado-01 — Cliente

### B.6.1 Export de la configuración de red

```cmd
ipconfig /all > C:\export\ipconfig_output.txt
```

### B.6.2 gpresult

```cmd
gpresult /h C:\export\gpresult_empleado01.html
runas /user:JCSP\soporte01 "cmd /c gpresult /h C:\export\gpresult_soporte01.html"
```

Estos HTML muestran exactamente qué GPOs aplican a cada usuario, incluyendo los Security Filtering.

### B.6.3 Re-creación del cliente

Para un nuevo PC en producción:
1. Instalar Windows 11 Pro 24H2.
2. Configurar DHCP → recibirá IP de pfSense, DNS = 10.0.64.2.
3. Renombrar el equipo a `PC-Empleado-XX`.
4. Unirlo al dominio: `Add-Computer -DomainName "jcsp.local" -Credential JCSP\Administrator -Restart`.
5. Al reiniciar, las GPOs aplican automáticamente.

---

## B.7 Política de manejo de los archivos sensibles

### Archivos seguros para repo público
- `config.xml` de pfSense (sin passwords en claro; pfSense las guarda con bcrypt).
- Configuraciones de Nginx (sin llaves privadas).
- Outputs de `Get-SmbShare`, `gpresult`, `ipconfig`.
- Exports de CSV de usuarios/grupos (los hashes de password NUNCA aparecen).

### Archivos que NUNCA suben directamente al repo
- Llaves privadas TLS (.key) → siempre cifradas con GPG.
- Backups completos del DC con NTDS.dit → NUNCA (contiene hashes de passwords).
- Archivos con tokens o tokens de API.

### Recomendación
Usar **`.gitignore`** estricto y revisar cada commit con `git diff --stat` antes de push.

```
# .gitignore propuesto
*.key
*.pfx
*.p12
ntds.dit
NTDS/
*backup-full*
*.bak
```

---

## B.8 Inventario de archivos a entregar al docente

Como parte del entregable en MS Teams:

| Archivo / Carpeta | Equipo origen | Tamaño aprox | Observaciones |
|---|---|---|---|
| `pfSense_config.xml` | pfSense | ~50 KB | Configuración completa |
| `ad_users.csv` + `ad_groups.csv` + `ad_ous.csv` | SRV-AD-DNS | ~10 KB | Sin hashes de password |
| `GPO_*_backup/` | SRV-AD-DNS | ~500 KB | Backups de las 2 GPOs custom |
| `*.dns` | SRV-AD-DNS | ~5 KB | Zonas DNS |
| `DefaultDomainPolicy_settings.txt` | SRV-AD-DNS | ~1 KB | Policies activas |
| `smbshare_config.txt` + `ntfs_acl_export.txt` | SRV-FILES | ~3 KB | ACL del share |
| `nginx.conf` + `jcsp.net.conf` + `jcsp.net.crt` | SRV-WEB | ~10 KB | Sin llave privada |
| `ipconfig_output.txt` + `gpresult_*.html` | PC-Empleado-01 | ~50 KB | Evidencia de GPOs aplicadas |
| **Total** | | **~700 KB** | Cabe en un .zip pequeño |

> 📦 **Empaquetar todo en**: `configs_PF_RCD_jcsp_2026-1.zip` y subir como **archivo separado** en MS Teams.

---

⬅ [A. Uso de IA](A-Uso-de-IA) · ➡ [C. Referencias IEEE](C-Referencias-IEEE)
