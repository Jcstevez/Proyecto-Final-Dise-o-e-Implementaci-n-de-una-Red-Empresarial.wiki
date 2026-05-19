# 2.1 Contexto de Negocio

> *"No se puede diseñar una red sin entender primero a la organización que la va a usar."*

Esta sección caracteriza a **SurConnect IT Solutions** como organización cliente y extrae, a partir de su descripción, los **drivers de negocio** que condicionan el diseño de la infraestructura.

---

## 2.1.1 Caracterización de la organización

| Atributo | Valor | Implicaciones para el diseño |
|---|---|---|
| **Nombre** | SurConnect IT Solutions | — |
| **País sede** | Colombia | DNS interno en español, husos horarios LATAM |
| **Cobertura geográfica** | Sudamérica | Múltiples sedes futuras → arquitectura debe ser replicable |
| **Empleados actuales** | ~9 000 | LAN debe soportar mínimo ~9 000 hosts simultáneos |
| **Crecimiento proyectado** | +30 % en 5 años | Diseño escalable a ~11 700 hosts |
| **Industria** | Outsourcing de TI | Personal técnico, alta exigencia de seguridad |
| **Líneas de negocio** | Desarrollo de software, ciberseguridad, data centers, cloud, infraestructura | Multiplicidad de perfiles técnicos: desarrolladores, analistas SOC, ingenieros de cloud, ingenieros de redes |

---

## 2.1.2 Problemas identificados por el Gerente de TI

El enunciado del proyecto presenta **cinco problemas críticos** declarados por el Gerente de TI. La siguiente tabla traduce cada problema en su requerimiento técnico asociado y la solución implementada:

| # | Problema declarado | Requerimiento | Solución implementada |
|---|---|---|---|
| 1 | Servidores no segmentados → expuestos | **R1** | Firewall pfSense con 4 zonas (WAN/LAN/SERVIDORES/DMZ) |
| 2 | Sin autenticación centralizada | **R5** | Active Directory + 7 políticas por GPO |
| 3 | Internet sin filtrado | **R3** | Squid + SquidGuard con blacklist UT1 |
| 4 | Administración remota sin control | **R2** | Reglas de firewall: solo SSH (22) y RDP (3389); bloqueo explícito de Telnet/VNC/AnyDesk |
| 5 | Sin portal corporativo interno | **R7** | Nginx con HTTPS en DMZ, dominio `jcsp.net` |

A estos cinco problemas se suman dos requerimientos adicionales derivados del análisis:

| # | Necesidad detectada | Requerimiento | Solución |
|---|---|---|---|
| 6 | Distribución controlada de software autorizado | **R6** | SMB Share `\\SRV-FILES\SoftwareAutorizado` con ACL por grupo `Soporte-tecnico` |
| 7 | Plataformas heterogéneas justificadas | **R4** | Mix Windows Server + Kali + Win11 según rol |

---

## 2.1.3 Drivers de negocio extraídos

### 2.1.3.1 Escalabilidad

El crecimiento proyectado del **30 % en 5 años** obliga al diseño a contemplar margen de holgura. Considerando 9 000 empleados → 11 700, la LAN debe alojar **al menos 11 700 hosts simultáneos** (esto sin contar impresoras, teléfonos VoIP, IoT, equipos visitantes, etc.). El cálculo conservador exige una subred LAN con capacidad para ~16 000 hosts, lo que se logra con un prefijo **/18** (16 382 hosts útiles).

> **Cálculo de capacidad — ver detalle en [4.2 Diseño VLSM](4.2-Diseno-VLSM).**

### 2.1.3.2 Seguridad multicapa

La organización es proveedor de servicios de **ciberseguridad**, por lo que su propia infraestructura debe servir de carta de presentación. El diseño aplica **defensa en profundidad**:

```
Internet  →  Firewall pfSense (capa 3-4)
                     ↓
            Filtrado web Squid (capa 7)
                     ↓
            Autenticación de dominio (capa 7)
                     ↓
            GPOs + SRP (capa de aplicación)
                     ↓
            UAC + control de cuenta (capa de SO)
```

Cinco capas de control que un atacante debe sortear para comprometer un equipo cliente.

### 2.1.3.3 Disponibilidad

Aunque el proyecto académico no exige alta disponibilidad (HA), el diseño contempla **puntos únicos de fallo (SPOF)** como hallazgo crítico. La sección [9.2 Mejoras Propuestas](9.2-Mejoras-Propuestas) detalla la propuesta de DC secundario, balanceo en pfSense (CARP), y replicación de SRV-FILES.

### 2.1.3.4 Cumplimiento

Aunque el enunciado no menciona explícitamente cumplimiento normativo, una empresa de outsourcing TI con operaciones en Sudamérica está sujeta a:

- **Ley 1581 de 2012** (Colombia, Protección de Datos Personales)
- **ISO/IEC 27001:2022** (recurrente en clientes empresariales)
- **NIST SP 800-53** (controles aplicables en clientes US)

El diseño facilita el cumplimiento al implementar:
- Control de acceso por rol (NIST AC-3)
- Autenticación centralizada (NIST IA-2)
- Auditoría centralizada vía DC (NIST AU-2, AU-3)
- Filtrado de contenido inapropiado (ISO A.8.20)

---

## 2.1.4 Stakeholders del proyecto

| Stakeholder | Interés principal | Forma de comunicación |
|---|---|---|
| **Gerente de TI** (docentes) | Que la solución cumpla los 7 requerimientos y sea defendible técnicamente | Sustentación oral + wiki |
| **Empleados (usuarios finales)** | Acceso al portal, correos, software autorizado, internet funcional | Validado mediante el rol `empleado01` |
| **Equipo de soporte técnico** | Capacidad de administrar, instalar, desbloquear cuentas | Validado mediante el rol `soporte01` (grupo `Soporte-tecnico`) |
| **CISO / Oficial de seguridad** | Que los controles estén implementados y auditables | GPOs documentadas + logs centralizados |
| **Equipo de implementación (jcsp)** | Entrega oportuna y de calidad | Actas en sección 1.2 |

---

## 2.1.5 Restricciones y supuestos del proyecto

### Restricciones

- **Académico**: el proyecto se desarrolla en **entorno virtualizado**, no en infraestructura física real. Esto impone limitaciones en pruebas de rendimiento bajo carga.
- **Temporal**: entrega 19/05/2026, sustentación 20/05/2026.
- **De equipo**: dos integrantes (Juan Camilo Sánchez + Sofía Prada).
- **Económica**: solo software gratuito o de licencia académica (VMware Workstation con licencia de estudiante, pfSense CE, Kali Linux, evaluation de Windows Server).
- **Direccionamiento congelado**: una vez establecido el esquema IP, no se puede modificar durante implementación (criterio del enunciado).

### Supuestos

- El proveedor de servicios de internet ofrece una IP pública via DHCP (modelo "ISP residencial / pequeña sede").
- El reloj del sistema está sincronizado por NTP, lo que es prerrequisito para autenticación Kerberos en AD.
- Los hosts cliente confían en la CA interna usada para firmar el certificado del portal `jcsp.net` (al ser cuenta del dominio, el certificado autofirmado puede importarse vía GPO en un escenario real).
- Los usuarios cooperan con las políticas de seguridad y no intentan eludirlas (modelo de amenaza orientado al *insider negligente*, no al *insider malicioso*).

---

## Referencias

- [1] National Institute of Standards and Technology, *NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations*, NIST, 2020.
- [2] International Organization for Standardization, *ISO/IEC 27001:2022 – Information security, cybersecurity and privacy protection — Information security management systems — Requirements*, ISO, 2022.
- [3] Congreso de la República de Colombia, *Ley 1581 de 2012 — Régimen General de Protección de Datos Personales*, Diario Oficial 48 587, 18 oct. 2012.

---

⬅ [1.3 Metodología](1.3-Metodologia) · ➡ [2.2 Objetivos del Proyecto](2.2-Objetivos-del-Proyecto)
