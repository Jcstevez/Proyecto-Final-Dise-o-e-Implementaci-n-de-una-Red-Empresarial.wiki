# Diseño e Implementación de una Red Empresarial — SurConnect IT Solutions

**Proyecto Final · Redes y Comunicación de Datos · 2026-1**
**Universidad de los Andes · Departamento de Ingeniería de Sistemas y Computación**

> *"La infraestructura de red corporativa es el sistema nervioso de la organización: si está bien diseñada, se vuelve invisible; si está mal diseñada, paraliza la operación."*

---

## 👥 Equipo de Trabajo

| Integrante | Código | Rol Principal | Contribuciones |
|---|---|---|---|
| **Juan Camilo Estevez Otalora** | 0000343423 | Arquitectura de red, perimetría, virtualización | pfSense, segmentación, control de acceso, filtrado web, integración general |
| **Sofy Alejandra Prada Murillo** | 0000336152 | Servicios empresariales, autenticación, documentación | Active Directory, GPOs, SMB, servidor web, redacción técnica |

📋 Ver detalle de contribuciones verificables en **[Integrantes y Roles](1.1-Integrantes-y-Roles)**

---

## 🎯 Resumen Ejecutivo

Este proyecto implementa una infraestructura de red empresarial completa para **SurConnect IT Solutions**, una empresa de outsourcing de TI con 9 000 empleados y proyección de crecimiento del 30 % a 5 años. La solución resuelve cinco problemáticas identificadas por el Gerente de TI:

1. **Ausencia de segmentación** entre servidores y red de usuarios
2. **Falta de autenticación centralizada**
3. **Acceso a Internet sin filtrado**
4. **Administración remota sin control de protocolos**
5. **Inexistencia de portal corporativo interno**

La arquitectura propuesta se basa en **cuatro zonas de seguridad diferenciadas** (WAN, LAN, SERVIDORES, DMZ) interconectadas por un firewall **pfSense Community Edition 2.7.2** que implementa el principio de mínimo privilegio. Los servicios se distribuyen en:

- **Active Directory + DNS** sobre Windows Server 2025 — autenticación y resolución de nombres
- **SMB Share** con autenticación integrada al directorio — distribución de software autorizado
- **Servidor web HTTPS Nginx sobre Kali Linux** — portal corporativo en DMZ
- **Cliente Windows 11 Pro** unido al dominio — equipo de empleados

La implementación se realizó en un entorno virtualizado **VMware Workstation Pro 17** con redes virtuales aisladas por zona. La solución fue validada contra los siete requerimientos de negocio (R1–R7) mediante pruebas funcionales documentadas.

---

## 📂 Navegación Rápida

### 🏗️ Diseño
| Sección | Descripción |
|---|---|
| [Arquitectura](3.1-Diagrama-de-Topologia) | Topología, zonas, dispositivos |
| [Direccionamiento IP](4.1-Analisis-de-Requisitos-IP) | VLSM, subneteo, justificación |
| [Inventario](3.5-Inventario-de-Equipos) | Servidores, OS, servicios |

### ⚙️ Implementación
| Sección | Descripción |
|---|---|
| [pfSense](5.1-Implementacion-pfSense) | Configuración firewall/router |
| [Active Directory](5.2-Implementacion-AD-DNS) | Dominio, OUs, GPOs |
| [SMB](5.3-Implementacion-SMB) | Repositorio de software |
| [Web HTTPS](5.4-Implementacion-Web) | Portal jcsp.net |

### ✅ Validación
| Requerimiento | Estado |
|---|---|
| [R1 - Segmentación](R1-Segmentacion-de-Red) | ✅ Validado |
| [R2 - Control de Acceso](R2-Control-de-Acceso) | ✅ Validado |
| [R3 - Filtrado Web](R3-Filtrado-Web) | ✅ Validado |
| [R4 - Plataformas](R4-Plataformas-y-OS) | ✅ Justificado |
| [R5 - Autenticación](R5-Autenticacion-Centralizada) | ✅ Validado (7 sub-políticas) |
| [R6 - Distribución de Software](R6-Distribucion-de-Software) | ✅ Validado |
| [R7 - Portal Web](R7-Portal-Web-Corporativo) | ✅ Validado |

### 🔬 Análisis
| Sección | Descripción |
|---|---|
| [Validación por Rol](7.1-Validacion-por-Rol) | Empleado vs Soporte Técnico |
| [Falla Simulada](7.3-Escenario-de-Falla-Simulada) | Comportamiento ante caída de servicios |
| [Retos por Capa TCP/IP](8.1-Retos-por-Capa-TCP-IP) | Análisis causa-raíz |
| [Conclusiones](9.1-Conclusiones) | Hallazgos y recomendaciones |

### 📎 Anexos
| Sección | Descripción |
|---|---|
| [Uso de IA](A-Uso-de-IA) | Transcripciones y validación |
| [Configuraciones](B-Archivos-de-Configuracion) | Archivos exportados |
| [Referencias](C-Referencias-IEEE) | Normas IEEE |

---

## 🎥 Video del Proyecto

[Enlace al video demostrativo de 10 min — completar al subir]

---