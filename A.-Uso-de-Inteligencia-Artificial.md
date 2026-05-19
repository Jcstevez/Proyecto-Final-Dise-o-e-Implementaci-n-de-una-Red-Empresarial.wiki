# A. Uso de Inteligencia Artificial

> **Requerimiento del enunciado**: *"En caso de que el equipo utilice herramientas de Inteligencia Artificial (Gemini, ChatGPT, Claude, etc.) para el desarrollo del laboratorio, es obligatorio incluir una sección específica en la Wiki detallando lo siguiente: (a) qué IA se consultó, (b) enlace de conversación o transcripción de las preguntas, (c) cómo se validó la veracidad de la respuesta y cómo se aplicó específicamente a la solución alcanzada."*

---

## 🤖 Asistente de IA utilizado

**Herramienta**: **Claude** (Sonnet 4.5 / Opus 4.5)
**Proveedor**: Anthropic
**Modalidad de uso**: asistente conversacional para resolución de incidencias técnicas, sugerencia de comandos, redacción de la documentación y planificación del proyecto.

---

## 📋 Áreas de consulta y validación

A continuación se detalla cada categoría de consulta, junto con la metodología de validación aplicada.

### 1. Diagnóstico de incidencias técnicas

**Tipo de consultas**: troubleshooting de servicios (pfSense, Active Directory, Squid, RDP, SSH, DNS).

**Ejemplo representativo**:

> *Prompt*: "Cuando ejecuto `net user Invitado /domain` desde una estación Windows unida al dominio, obtengo `Error de sistema 1722. El servidor RPC no está disponible`. ¿Por qué pasa esto si el cliente está correctamente autenticado al dominio?"

> *Respuesta de Claude* (resumida): identificó que `net user /domain` usa SAMR sobre RPC con puertos dinámicos altos (135 + 49152-65535), y que dichos puertos están siendo bloqueados por el firewall entre LAN y SERVIDORES. Re-interpretó el error como evidencia positiva del cumplimiento del principio de mínimo privilegio para R2.

**Validación aplicada**: 
1. Consulta cruzada en documentación oficial de Microsoft: [*Service overview and network port requirements for Windows*](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements) — confirmó el uso de puertos dinámicos por SAMR.
2. Verificación empírica: conexión RDP exitosa al DC permitió ejecutar `Get-ADUser` localmente, confirmando que el problema era de red, no de identidad.
3. Análisis lógico del firewall: la regla LAN→SERVIDORES estaba configurada con `any/any` pero el comportamiento observado sugiere stateful filtering rechazando los puertos dinámicos no establecidos.

**Aplicación a la solución**: el hallazgo se documentó en [Reto 5 — capa de Transporte](8.1-Retos-por-Capa-TCP-IP) como un comportamiento esperado y positivo del firewall, reforzando la narrativa de mínimo privilegio.

---

### 2. Política de contraseñas en Active Directory

**Tipo de consultas**: comportamiento de GPOs aplicadas a usuarios del dominio.

**Ejemplo representativo**:

> *Prompt*: "Configuré una GPO llamada `GPO_Password_Policy` con MinPasswordLength=10 y LockoutThreshold=3, linkeada a una OU. Pero al probar con un usuario del dominio, la política no se aplica. ¿Por qué?"

> *Respuesta de Claude*: explicó que las políticas de contraseña y bloqueo de cuenta para usuarios del dominio solo aplican cuando están en el Default Domain Policy linkeado a la raíz del dominio, o vía PSO. Las GPOs custom en OUs aplican solo a cuentas locales de los equipos. Sugirió usar `Set-ADDefaultDomainPasswordPolicy`.

**Validación aplicada**:
1. Confirmación en Microsoft Learn: [*Password Policy*](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh994572(v=ws.11)) — explícito que estas políticas requieren estar en el Default Domain Policy.
2. Validación empírica: tras aplicar `Set-ADDefaultDomainPasswordPolicy`, los tests de R5.5 y R5.7 funcionaron correctamente.
3. Comparación con la PowerShell Reference oficial de `Set-ADDefaultDomainPasswordPolicy`.

**Aplicación a la solución**: la corrección se aplicó al dominio y se documentó en [Reto 3 — capa de Aplicación](8.1-Retos-por-Capa-TCP-IP). Se considera una de las "lecciones aprendidas" más valiosas del proyecto.

---

### 3. Workaround del bug de Squid en pfSense

**Tipo de consultas**: resolución de incompatibilidad de directivas obsoletas.

**Ejemplo representativo**:

> *Prompt*: "Cada vez que aplico cambios al filtrado web en pfSense, Squid no levanta. Los logs muestran `FATAL: Bungled squid.conf line: dns_v4_first on`. ¿Cómo resolver sin recompilar Squid?"

> *Respuesta de Claude*: identificó que la directiva `dns_v4_first` fue removida en Squid 6.x pero el paquete de pfSense aún la genera. Sugirió un workaround con `sed` para eliminar la línea problemática post-apply.

**Validación aplicada**:
1. Búsqueda en el bug tracker oficial de Netgate (Redmine pfSense): se confirma el bug reportado.
2. Verificación en el changelog de Squid 6.0 — la directiva efectivamente fue removida.
3. Prueba empírica: tras el workaround, Squid arranca y el filtrado funciona como se esperaba.

**Aplicación a la solución**: documentado en [Reto 2](8.1-Retos-por-Capa-TCP-IP) y aplicado tras cada *Apply* del webConfigurator.

---

## 🎯 Criterios generales de validación

Para todas las consultas a la IA, se aplicaron los siguientes criterios:

1. **Confirmación cruzada con fuente oficial**: documentación de Microsoft, Netgate, Squid Foundation, RFCs IETF, según corresponda.
2. **Verificación empírica**: cualquier comando o configuración sugerida se probó en el entorno virtualizado antes de adoptarla como solución.
3. **Análisis crítico**: las sugerencias se contrastaron con conocimiento previo del curso y con literatura de referencia (Tanenbaum, Stallings, Forouzan).
4. **Documentación del razonamiento**: cuando una sugerencia se aceptó, se documentó el porqué; cuando se rechazó, también.

---

## ⚠️ Limitaciones encontradas

Durante el uso de Claude se identificaron las siguientes limitaciones que requirieron validación adicional:

1. **Versiones específicas de software**: ocasionalmente Claude referenciaba comportamientos de versiones anteriores de pfSense, Windows Server o Squid. Se validó siempre contra la versión exacta usada en el proyecto.
2. **Comandos específicos del entorno**: algunos atajos sugeridos (por ejemplo, sintaxis de FreeBSD vs Linux para `sed`) requirieron ajuste al shell específico de pfSense (tcsh).
3. **Detalles de configuración propietaria**: el comportamiento exacto de GPOs en Windows Server 2025 (recién liberado) requirió validación con la documentación oficial y pruebas empíricas.

---

## 🎓 Reflexión sobre el uso ético de IA

El equipo considera que el uso de asistentes de IA es válido y productivo cuando:

- Se utiliza como **herramienta de aceleración**, no como sustituto del aprendizaje.
- Cada sugerencia se **valida críticamente** antes de aplicarla.
- Las **decisiones de diseño finales** son del equipo, no de la IA.
- La **documentación es transparente** sobre el uso.

El proyecto refleja decisiones de ingeniería del equipo, fundamentadas en el material del curso y en estándares de la industria; la IA sirvió para acelerar diagnóstico y redacción, no para reemplazar el pensamiento crítico.

---
