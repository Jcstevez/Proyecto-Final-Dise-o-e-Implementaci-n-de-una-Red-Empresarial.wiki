# 1.3 Metodología

> *"Sin metodología no hay ingeniería; sin ingeniería no hay infraestructura confiable."*

Esta página describe el enfoque metodológico adoptado por el equipo **jcsp** para el diseño, implementación, validación y documentación de la infraestructura de red empresarial de SurConnect IT Solutions. La metodología se inspira en buenas prácticas de la industria (ciclo de vida PPDIOO de Cisco) y en los principios del diseño estructurado de redes (Top-Down Network Design [1]).

---

## 1.3.1 Marco metodológico: PPDIOO adaptado al ámbito académico

El ciclo **PPDIOO** (Prepare, Plan, Design, Implement, Operate, Optimize) [2] fue adaptado al contexto académico del proyecto, condensando las seis fases en cinco etapas alineadas con la rúbrica de evaluación:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  Análisis  →  Diseño  →  Implementación  →  Validación  →  Documentación
│   (Plan)     (Design)    (Implement)        (Operate)      (Optimize)
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tabla 1.3.1. Mapeo PPDIOO → Fases del proyecto

| Fase PPDIOO | Fase del proyecto | Entregables | Sección de la wiki |
|---|---|---|---|
| Prepare + Plan | **1. Análisis** | Requerimientos, contexto, objetivos | 2.1, 2.2 |
| Design | **2. Diseño** | Topología, VLSM, inventario | 3.x, 4.x |
| Implement | **3. Implementación** | Servicios configurados | 5.x |
| Operate | **4. Validación** | Pruebas funcionales por requerimiento | R1–R7, 7.x |
| Optimize | **5. Documentación + Análisis** | Wiki, conclusiones, mejoras | 8.x, 9.x |

---

## 1.3.2 Detalle de las fases

### Fase 1 — Análisis (Prepare + Plan)

**Objetivo.** Comprender la problemática del negocio (Gerente de TI) y traducirla en requerimientos técnicos formales.

**Actividades.**
- Lectura y descomposición del enunciado del proyecto. Identificación de los siete requerimientos R1–R7.
- Análisis del contexto empresarial: tamaño (9 000 empleados), crecimiento proyectado (30 % a 5 años), naturaleza de las operaciones (outsourcing TI, ciberseguridad, nube).
- Identificación de los servicios obligatorios: autenticación centralizada, distribución de software, portal web, filtrado, control remoto.
- Mapeo de requerimientos a indicadores de la rúbrica.

**Resultado.** Una matriz de trazabilidad **Problema de negocio → Requerimiento → Diseño → Validación → Evidencia**, que guía toda la wiki.

---

### Fase 2 — Diseño (Design)

**Objetivo.** Producir una propuesta de arquitectura justificada técnicamente antes de tocar un solo bit del hipervisor.

**Actividades.**
- **Segmentación lógica** en zonas de seguridad (LAN, SERVIDORES, DMZ) bajo el principio de mínimo privilegio [3].
- **Direccionamiento IP** mediante VLSM, partiendo del bloque privado RFC 1918 (10.0.0.0/16) considerando el crecimiento proyectado del 30 %.
- **Selección de hipervisor** (VMware Workstation Pro 17) y comparación contra alternativas (VirtualBox, Hyper-V).
- **Selección del dispositivo de control de acceso** (pfSense CE 2.7.2) comparado contra alternativas (OPNsense, VyOS).
- **Selección de sistemas operativos** para cada rol: Windows Server 2025 para DC y FS, Kali Linux para servidor web, Windows 11 Pro para cliente.
- **Diseño del diagrama lógico** con nomenclatura formal de interfaces y zonas.

**Resultado.** Documento de arquitectura aprobado internamente y la **Tabla de Direccionamiento** congelada (criterio del enunciado: el direccionamiento no puede modificarse durante implementación).

---

### Fase 3 — Implementación (Implement)

**Objetivo.** Trasladar fielmente el diseño al entorno virtualizado.

**Actividades.**
- **Configuración del hipervisor**: cuatro redes virtuales (VMnet0 Bridged, VMnet3 Host-only para SERVIDORES, VMnet4 Host-only para DMZ).
- **Despliegue de pfSense** y asignación de las cuatro interfaces (WAN, LAN, SERVIDORES, DMZ).
- **Configuración de reglas de firewall** por zona, aplicando mínimo privilegio.
- **Instalación y configuración de Active Directory + DNS** en SRV-AD-DNS.
- **Implementación de SMB share** restringido por grupo en SRV-FILES.
- **Instalación de Nginx con TLS** en SRV-WEB (DMZ).
- **Despliegue del cliente** Windows 11, unión al dominio y aplicación de GPOs.
- **Activación de Squid + SquidGuard** sobre pfSense para filtrado web.

**Resultado.** Topología funcional, levantada en VMware Workstation, lista para validación. Todas las configuraciones se exportaron como respaldo (sección B).

---

### Fase 4 — Validación (Operate)

**Objetivo.** Demostrar empíricamente que la infraestructura cumple cada requerimiento.

**Actividades.**
- **Pruebas funcionales por requerimiento**: cada uno de los R1–R7 cuenta con pruebas planificadas, ejecutadas y documentadas con captura de pantalla.
- **Pruebas negativas**: validar que lo prohibido efectivamente está bloqueado (Telnet, VNC, FTP, sitios filtrados, instalación por usuarios normales).
- **Validación dual por rol**: cada política se prueba con un usuario `empleado01` (cuenta normal) y un usuario `soporte01` (cuenta del grupo de soporte técnico).
- **Documentación inmediata**: cada captura se nombra con la convención `Rx_descripcion_resultado.png` y se almacena en la carpeta `/Evidencias_PF_RCD_jcsp/`.

**Resultado.** Banco de evidencia de ~30 capturas distribuidas por requerimiento, junto con un informe de incidencias resueltas (sección 8).

---

### Fase 5 — Documentación + Análisis (Optimize)

**Objetivo.** Producir la wiki en GitHub, el video demostrativo y la sustentación oral.

**Actividades.**
- **Estructuración de la wiki** según los requerimientos del enunciado (sección 7) y los indicadores de la rúbrica.
- **Redacción técnica** en formato académico, con citas IEEE [4].
- **Análisis causa-raíz** de los retos por capa TCP/IP (sección 8).
- **Propuesta de mejoras arquitectónicas** (sección 9.2) para una eventual segunda iteración.
- **Producción del video** de 10 minutos demostrando la solución.

**Resultado.** Wiki completa, video subido, configuraciones empaquetadas y entregables cargados en MS Teams.

---

## 1.3.3 Herramientas de gestión del proyecto

| Herramienta | Uso |
|---|---|
| **GitHub Wiki** | Documentación técnica (este documento) |
| **GitHub Issues** | Seguimiento de tareas y bugs durante implementación |
| **VMware Workstation Pro 17** | Entorno de virtualización |
| **MS Teams (chat de equipo)** | Comunicación diaria del equipo |
| **WhatsApp** | Comunicación rápida fuera de horario |
| **Google Docs (compartido)** | Borradores colaborativos antes de subir a la wiki |
| **Microsoft Clipchamp** | Edición del video demostrativo |
| **OBS Studio** | Grabación de pantalla con cámara para el video |

---

## 1.3.4 Principios de ingeniería aplicados

Durante todo el proyecto se respetaron los siguientes principios:

1. **Mínimo privilegio (Least Privilege)** [3]. Cada zona, usuario y servicio recibe únicamente los permisos estrictamente necesarios.
2. **Defensa en profundidad (Defense in Depth)** [5]. Múltiples capas de control: firewall + GPOs + SRP + UAC + autenticación de dominio.
3. **Separación de funciones (Separation of Duties)**. Cada servidor cumple un único rol crítico (DC, FS, Web). No hay "servidores todo-en-uno".
4. **Mediación completa (Complete Mediation)** [6]. Todo el tráfico inter-zona pasa por el firewall; no existen rutas alternas.
5. **Diseño abierto y verificable**. Se documentan todas las configuraciones para que el diseño pueda ser revisado o reproducido.
6. **Trazabilidad**. Cada decisión de diseño tiene una justificación documentada y, donde aplica, una referencia bibliográfica.

---

## 1.3.5 Gestión del riesgo

Durante el proyecto se identificaron y mitigaron los siguientes riesgos técnicos:

| Riesgo | Probabilidad | Impacto | Mitigación adoptada |
|---|---|---|---|
| Pérdida de configuración por reinstalación de VM | Media | Alto | Snapshots periódicos antes de cambios mayores; exportación XML de pfSense |
| Bloqueo accidental al firewall | Alta | Alto | Regla "anti-lockout" habilitada en pfSense; consola física de respaldo |
| Política de password no aplica al dominio | Alta | Alto | Aplicar policies en *Default Domain Policy* (ver sección 8.1) |
| Filtrado web falla por bug de SquidGuard | Media | Medio | Workaround documentado: regenerar squid.conf sin directiva obsoleta |
| Pérdida de evidencia (capturas) | Baja | Alto | Convención de nombres + respaldo en repositorio Git |

---

## Referencias

- [1] P. Oppenheimer, *Top-Down Network Design*, 3.ª ed. Indianapolis, IN: Cisco Press, 2010.
- [2] Cisco Systems, "PPDIOO Network Lifecycle Approach," *Cisco Press*, 2007.
- [3] J. H. Saltzer y M. D. Schroeder, "The Protection of Information in Computer Systems," *Proc. IEEE*, vol. 63, n.º 9, pp. 1278–1308, sep. 1975.
- [4] IEEE, *IEEE Editorial Style Manual for Authors*, IEEE, 2024.
- [5] National Security Agency, "Defense in Depth: A practical strategy for achieving Information Assurance," *NSA Information Assurance Solutions Technical Directors*, 2010.
- [6] National Institute of Standards and Technology, *NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy*, NIST, 2009.

📚 Ver lista completa en [C. Referencias IEEE](C-Referencias-IEEE).

---

⬅ [1.2 Actas de Reunión](1.2-Actas-de-Reunion) · ➡ [2.1 Contexto de Negocio](2.1-Contexto-de-Negocio)
