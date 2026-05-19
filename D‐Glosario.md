# D — Glosario

Definiciones de los términos técnicos, acrónimos y conceptos utilizados a lo largo de la wiki. Ordenados alfabéticamente.

---

## A

**ACL — Access Control List.** Lista que especifica los permisos de acceso a un recurso (archivo, share, objeto del directorio). En SMB hay ACL a nivel de share y a nivel de NTFS.

**AD DS — Active Directory Domain Services.** Servicio de directorio de Microsoft que gestiona la autenticación, autorización y políticas de equipos y usuarios en un dominio.

**Anti-lockout rule.** Regla de firewall que evita que el administrador se bloquee a sí mismo del acceso a la GUI del firewall. pfSense la crea automáticamente al configurar una LAN.

**Apply (en pfSense).** Acción que confirma y aplica los cambios de configuración pendientes. Algunos servicios (como Squid) se reinician al aplicar.

---

## B

**Bridged (red virtual).** Modo de red en VMware en el que la VM comparte la NIC física del host. Equivale a estar en el mismo segmento físico que el host.

**Blacklist UT1.** Conjunto de listas de dominios mantenidas por la Université Toulouse 1 Capitole, organizadas por categorías (adult, gambling, malware, etc.) y usadas por SquidGuard para filtrado.

---

## C

**CA — Certificate Authority.** Autoridad que emite y firma certificados digitales. Puede ser pública (Let's Encrypt) o interna (ADCS).

**CARP — Common Address Redundancy Protocol.** Protocolo que permite a múltiples firewalls compartir una IP virtual para alta disponibilidad. Originario de FreeBSD/OpenBSD, soportado por pfSense.

**CIDR — Classless Inter-Domain Routing.** Notación que combina la dirección IP con el prefijo de la máscara (ej. 10.0.0.0/18). Reemplaza la antigua notación de clases A/B/C.

**CMD.** Símbolo del sistema (`cmd.exe`) de Windows. R5.2 exige bloquearlo para usuarios normales.

---

## D

**DC — Domain Controller.** Servidor que almacena la base de datos de AD y procesa las solicitudes de autenticación.

**Default Domain Policy.** GPO especial vinculada al objeto del dominio que controla las **Account Policies** (password, lockout, Kerberos). Es la única GPO desde la cual estas policies tienen efecto real.

**Defense in Depth.** Estrategia de seguridad que apila múltiples controles independientes. Si uno falla, los demás siguen protegiendo.

**DMZ — Demilitarized Zone.** Zona de red intermedia entre Internet y la red interna, donde se ubican servicios accesibles externamente. En este proyecto: 10.0.64.16/28.

**DHCP — Dynamic Host Configuration Protocol.** Protocolo que asigna automáticamente configuración de red (IP, máscara, gateway, DNS) a hosts en una red.

**DNS — Domain Name System.** Sistema que traduce nombres de dominio (jcsp.net) a direcciones IP (10.0.64.18).

**dns_v4_first (directiva).** Directiva obsoleta de Squid 5.x, **eliminada en Squid 6.x**. SquidGuard 1.4 la inserta incorrectamente en `squid.conf`, causando el bug documentado en 8.2.B.

---

## F

**FreeBSD.** Sistema operativo Unix-like sobre el cual está construido pfSense.

**FQDN — Fully Qualified Domain Name.** Nombre de dominio completo, incluyendo el sufijo del dominio (ej. `SRV-AD-DNS.jcsp.local`).

**fDenyTSConnections.** Valor de registro en Windows que controla si Remote Desktop acepta conexiones. Valor `1` deshabilita; `0` habilita.

---

## G

**GPO — Group Policy Object.** Conjunto de configuraciones aplicables a usuarios y/o equipos de un dominio AD.

**GPMC — Group Policy Management Console.** Herramienta de Windows Server para crear, editar y vincular GPOs.

---

## H

**Hipervisor.** Software que ejecuta máquinas virtuales sobre un hardware físico. Tipo 1 (bare-metal: ESXi, Hyper-V Server) o Tipo 2 (hosted: VMware Workstation, VirtualBox).

**Host-only (red virtual).** Modo de red en VMware donde la VM se comunica solo con el host físico y otras VMs en la misma red virtual; **no tiene salida directa a la red física**. Usado en este proyecto para VMnet3 (SERVIDORES) y VMnet4 (DMZ).

**HTTPS — HTTP over TLS.** HTTP cifrado mediante el protocolo TLS. Puerto estándar TCP 443.

---

## I

**ICMP — Internet Control Message Protocol.** Protocolo usado para mensajería de red (ping, traceroute, error reporting).

**IDS / IPS — Intrusion Detection / Prevention System.** Sistemas que monitorean tráfico de red en busca de patrones sospechosos. IDS detecta y alerta; IPS detecta y bloquea. Suricata es un ejemplo open source.

---

## K

**Kerberos.** Protocolo de autenticación usado por AD. Funciona con tickets cifrados; puerto TCP/UDP 88.

---

## L

**LAN — Local Area Network.** Red local de la empresa, donde están los equipos de los empleados. En este proyecto: 10.0.0.0/18.

**LDAP / LDAPS — Lightweight Directory Access Protocol.** Protocolo para consultar y modificar directorios. LDAPS es LDAP sobre TLS. Puertos TCP 389 / 636.

**Lockout.** Bloqueo automático de una cuenta tras varios intentos fallidos de autenticación. R5.6 exige umbral de 3 intentos.

---

## M

**MFA — Multi-Factor Authentication.** Autenticación con dos o más factores (contraseña + token + biometría). Propuesta como mejora futura (M7).

**Mínimo privilegio (Least Privilege).** Principio que dicta otorgar a cada entidad (usuario, proceso, zona) solo los permisos estrictamente necesarios. Saltzer y Schroeder (1975) [1].

---

## N

**NAT — Network Address Translation.** Técnica para traducir direcciones IP privadas a una IP pública compartida al salir a Internet. pfSense lo implementa como **outbound NAT**.

**NGFW — Next-Generation Firewall.** Firewall que combina filtrado tradicional con inspección de capa 7 (filtrado de aplicaciones, IDS/IPS, antimalware). pfSense actúa como NGFW open source.

**Nginx.** Servidor web open source de alto rendimiento. Usado en este proyecto en SRV-WEB para servir jcsp.net.

**NLA — Network Level Authentication.** Requisito que obliga a autenticarse antes de establecer la sesión RDP. Mitiga ataques contra el servicio RDP.

**NTFS — New Technology File System.** Sistema de archivos de Windows. Soporta ACL granulares por usuario/grupo.

---

## O

**OU — Organizational Unit.** Contenedor lógico dentro de AD que agrupa usuarios, grupos y equipos. Permite vincular GPOs y delegar administración.

**OpenSSL.** Herramienta y biblioteca para criptografía. Usada en este proyecto para generar el certificado autofirmado de jcsp.net.

---

## P

**pfSense.** Distribución de firewall open source basada en FreeBSD. Edición Community Edition (CE) gratuita.

**Port Forward.** Regla NAT que redirige tráfico entrante desde la WAN hacia un host interno específico. **No usada en este proyecto** (decisión deliberada).

**Principio de mediación completa.** Cada acceso a un recurso pasa por el mecanismo de control. En este proyecto: todo el tráfico inter-zona pasa por pfSense, sin excepciones.

**Proxy.** Servidor intermediario que actúa en nombre de los clientes para acceder a recursos remotos. Squid es un proxy HTTP/HTTPS.

**pwdProperties.** Atributo del objeto Domain en AD que contiene las Account Policies del dominio entero. Solo modificable desde la Default Domain Policy o `Set-ADDefaultDomainPasswordPolicy`.

---

## R

**RDP — Remote Desktop Protocol.** Protocolo de Microsoft para acceso remoto a escritorio. Puerto TCP 3389. R2 lo permite explícitamente entre LAN y SERVIDORES.

**Replicación AD.** Proceso por el cual los cambios en un DC se propagan a otros DCs del dominio. En este proyecto solo hay un DC (mejora propuesta M1).

**RFC 1918.** Estándar que define los rangos de direcciones IP privadas: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. El bloque del proyecto (10.0.0.0/16) pertenece al primero.

**RUNAS.** Comando de Windows que ejecuta un programa con credenciales distintas a las de la sesión actual. Usado en este proyecto para alternar entre empleado01 y soporte01 sin cerrar sesión.

---

## S

**SMB — Server Message Block.** Protocolo para acceso a archivos compartidos en red. Puerto TCP 445. Versión actual: SMB 3.1.1 con cifrado opcional.

**SNI — Server Name Indication.** Extensión de TLS que permite al cliente indicar el hostname en el handshake. Es **legible en texto claro**, lo que permite filtrado por dominio sin descifrar el tráfico.

**SOC — Security Operations Center.** Equipo o área dedicada al monitoreo y respuesta a incidentes de seguridad.

**SPOF — Single Point of Failure.** Componente cuya falla causa interrupción total del sistema. En el proyecto, SRV-AD-DNS y pfSense son SPOFs (mejoras M1, M2).

**SRP — Software Restriction Policy.** Tecnología de Windows que restringe la ejecución de programas según reglas (path, hash, certificado). R5.7 la usa para bloquear instalaciones por usuarios normales.

**SSH — Secure Shell.** Protocolo para acceso remoto seguro a sistemas Unix-like. Puerto TCP 22. R2 lo permite explícitamente entre LAN y servidores Linux.

**Squid.** Proxy HTTP/HTTPS open source.

**SquidGuard.** Plugin para Squid que añade filtrado por categorías mediante blacklists.

**Stateful Firewall.** Firewall que mantiene tabla de conexiones activas. Permite el tráfico de retorno automáticamente para sesiones establecidas, sin necesidad de reglas inversas explícitas.

---

## T

**TCP/IP.** Conjunto de protocolos que sustenta Internet. Modelo de 4 capas: Aplicación, Transporte, Internet, Enlace.

**TLS — Transport Layer Security.** Protocolo de cifrado y autenticación que sucede a SSL. Versiones modernas: TLS 1.2 y 1.3.

**Transparent Proxy.** Configuración de proxy en la que el cliente no necesita configurarlo explícitamente; el firewall redirige el tráfico automáticamente. Usado en este proyecto.

---

## U

**UAC — User Account Control.** Mecanismo de Windows que solicita confirmación o credenciales de administrador para realizar acciones privilegiadas.

**UT1.** Université Toulouse 1 Capitole, mantenedora de las blacklists de filtrado web usadas por SquidGuard.

---

## V

**VLAN — Virtual LAN.** Mecanismo (802.1Q) para separar lógicamente un switch físico en múltiples redes. Propuesto como mejora futura (M11).

**VLSM — Variable-Length Subnet Mask.** Técnica de subneteo que asigna a cada subred la máscara que mejor se ajusta a su tamaño, en lugar de usar una máscara fija.

**VMnet.** Identificador de red virtual en VMware Workstation. VMnet0 = Bridged, VMnet8 = NAT, VMnet1-7 y 9-19 = customizables.

**VMware Workstation Pro.** Hipervisor de Tipo 2 de VMware. Usado en el proyecto en versión 17.

---

## W

**WAF — Web Application Firewall.** Firewall que opera en capa 7 inspeccionando tráfico HTTP/HTTPS para mitigar ataques web (SQLi, XSS, etc.). Propuesto como M13.

**WAN — Wide Area Network.** En el contexto de pfSense, la interfaz que conecta a Internet.

**Windows Server 2025.** Versión del SO de servidor de Microsoft, edición Evaluation usada en este proyecto.

---

## X

**XML (config.xml de pfSense).** Formato del archivo de configuración completa de pfSense. Exportable e importable para respaldos.

---

## Z

**Zero Trust.** Arquitectura de seguridad que parte del supuesto de que ninguna red interna es confiable por defecto; cada acceso debe ser autenticado y autorizado. NIST SP 800-207 [2].

**Zona de seguridad.** Segmento de red lógico con un nivel de confianza específico. En este proyecto hay 4: WAN, DMZ, SERVIDORES, LAN.

---

## Referencias

- [1] J. H. Saltzer y M. D. Schroeder, "The Protection of Information in Computer Systems," *Proc. IEEE*, vol. 63, n.º 9, 1975.
- [2] NIST, *NIST SP 800-207: Zero Trust Architecture*, 2020.

---

⬅ [C. Referencias IEEE](C-Referencias-IEEE) · 🏠 [Inicio](Home)
