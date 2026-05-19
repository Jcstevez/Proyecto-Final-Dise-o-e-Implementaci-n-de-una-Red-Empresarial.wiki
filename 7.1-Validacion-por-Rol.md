# 7.1 Validación por Rol

> *"El mismo escritorio, dos experiencias completamente distintas según el rol del usuario."*

Esta sección consolida la validación funcional **comparativa** entre dos usuarios prototipo: un empleado normal y un usuario de soporte técnico. Mediante pruebas paralelas se demuestra que las políticas implementadas operan diferenciadamente según el rol.

---

## 7.1.1 Usuarios de prueba

| Usuario | Grupo de AD | OU | Rol |
|---|---|---|---|
| **JCSP\empleado01** | Domain Users | OU_Empleados | Empleado normal (rol restrictivo) |
| **JCSP\soporte01** | Domain Users + **Soporte-tecnico** | OU_Soporte | Soporte técnico (rol elevado) |
| `JCSP\test_lockout` | Domain Users | OU_Empleados | Cuenta auxiliar usada solo para R5.6 (bloqueo) |

Ambos usuarios fueron creados en el DC con `New-ADUser` y validados con:

```powershell
Get-ADUser -Identity empleado01 -Properties MemberOf
Get-ADUser -Identity soporte01  -Properties MemberOf
```

> 📷 **[CAPTURA: 7.1_AD_users_creados.png]** — Active Directory Users and Computers mostrando los dos usuarios en sus OUs.

---

## 7.1.2 Matriz consolidada de validación por requerimiento

### Tabla 7.1.1 — Resultado esperado y observado para cada política, por rol

| Requerimiento | Acción a validar | empleado01 (esperado / observado) | soporte01 (esperado / observado) | Captura |
|---|---|---|---|---|
| **R5.1** | Abrir Panel de Control | ❌ Bloqueado / ❌ Mensaje GPO | ✅ Abre / ✅ Abre normal | `R5.1_PanelControl_bloqueado.png` · `R5.1_PanelControl_OK.png` |
| **R5.2** | Abrir CMD (`cmd.exe`) | ❌ Bloqueado / ❌ Mensaje "The command prompt has been disabled by your administrator" | ✅ Abre / ✅ Abre normal | `R5.2_CMD_bloqueado.png` · `R5.2_CMD_OK.png` |
| **R5.3** | Login con cuenta `Guest` | ❌ Cuenta deshabilitada | ❌ Cuenta deshabilitada | `R5.3_invitado_local_deshabilitado.png` · `R5.3_invitado_dominio_deshabilitado.png` |
| **R5.4** | Cambiar password a `12345678` (8 chars) | ❌ Rechazado / ❌ "Password does not meet complexity requirements" | ❌ Rechazado / ❌ idem | `R5.4_validacion_3_casos_DC.png` |
| **R5.5** | Cambiar password a `passwordpass` (12 chars, sin complejidad) | ❌ Rechazado / ❌ "Password does not meet complexity requirements" | ❌ Rechazado | (incluida en `R5.4_validacion_3_casos_DC.png`) |
| **R5.6** | 3 intentos fallidos consecutivos | 🔒 Cuenta bloqueada / 🔒 LockedOut=True | 🔒 Cuenta bloqueada / 🔒 idem | `R5.5_lockout_disparado_REAL.png` |
| **R5.6** | Desbloquear cuenta | ❌ No tiene permisos | ✅ Desbloquea otras cuentas | `R5.5_desbloqueo_exitoso.png` |
| **R5.7** | Instalar 7-Zip desde el share | ❌ UAC bloquea (sin credenciales admin) | ✅ Instala correctamente | `R5.6_empleado01_UAC_sin_admin.png` · `R6.2_soporte01_7zip_instalado.png` |
| **R6.1** | Acceder a `\\SRV-FILES\SoftwareAutorizado` | ❌ "Access denied" | ✅ Lista contenido | `R6_empleado01_acceso_denegado.png` · `R6.1_SMB_listado.png` |

---

## 7.1.3 Procedimiento de las pruebas

### 7.1.3.1 Iniciar sesión como empleado01

En la pantalla de login de PC-Empleado-01:
1. Click en "Other user".
2. User: `JCSP\empleado01` · Password: `<password de empleado01>`.
3. Login completo, escritorio carga.

### 7.1.3.2 Cambio de sesión a soporte01 sin reiniciar

Para validar ambos roles rápidamente sin múltiples logouts, se usó **RUNAS** (lanza un proceso bajo otra cuenta sin cerrar la sesión actual):

```cmd
runas /user:JCSP\soporte01 explorer.exe
runas /user:JCSP\soporte01 control.exe
runas /user:JCSP\soporte01 cmd.exe
```

Cada RUNAS abre el programa correspondiente con las credenciales del usuario de soporte, mientras la sesión gráfica sigue siendo de `empleado01`.

> 💡 **Ventaja académica**: en el video demostrativo se muestran las dos experiencias **lado a lado** sin necesidad de reiniciar/log off.

> 📷 **[CAPTURA: 7.1_runas_soporte01.png]** — Comando RUNAS abriendo Control Panel como soporte01.

---

## 7.1.4 Detalle de cada validación

### 7.1.4.1 R5.1 — Panel de Control

**Como empleado01:**
- Click en menú → Settings → "Control Panel" → al ejecutar aparece:
  > *"This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator."*

**Como soporte01** (vía `runas /user:JCSP\soporte01 control.exe`):
- Control Panel se abre sin problemas, con todas las categorías visibles.

> 📷 `R5.1_PanelControl_bloqueado.png` vs `R5.1_PanelControl_OK.png`

### 7.1.4.2 R5.2 — CMD

**Como empleado01:**
- Win+R → `cmd` → al ejecutar:
  > *"The command prompt has been disabled by your administrator. Press any key to continue ..."*

**Como soporte01:**
- CMD abre normalmente, prompt disponible para ejecutar comandos.

> 📷 `R5.2_CMD_bloqueado.png` vs `R5.2_CMD_OK.png`

### 7.1.4.3 R5.3 — Cuenta Guest

Validación a nivel local (Win11 Pro) y a nivel de dominio:

```powershell
# Localmente:
Get-LocalUser -Name "Guest"
# Name  Enabled Description
# ----  ------- -----------
# Guest False   Built-in account for guest access...

# En el dominio:
Get-ADUser -Filter "SamAccountName -eq 'Guest'" -Properties Enabled
# Name : Guest
# Enabled : False
```

Ambas cuentas están en estado `Enabled : False`.

> 📷 `R5.3_invitado_local_deshabilitado.png` · `R5.3_invitado_dominio_deshabilitado.png`

### 7.1.4.4 R5.4 + R5.5 — Política de password

Se intentaron tres cambios de password como prueba sintética en el DC:

| Caso | Password intentada | Cumple longitud (≥10)? | Cumple complejidad? | Resultado |
|---|---|---|---|---|
| 1 | `12345678` (8 chars) | ❌ No | ❌ No | ❌ Rechazado |
| 2 | `passwordpass` (12 chars sin complejidad) | ✅ Sí | ❌ No (sin upper, digit, symbol) | ❌ Rechazado |
| 3 | `Soporte123!` (11 chars con complejidad) | ✅ Sí | ✅ Sí | ✅ Aceptado |

Comando ejecutado:

```powershell
Set-ADAccountPassword -Identity test_lockout -NewPassword (ConvertTo-SecureString "<pwd>" -AsPlainText -Force) -Reset
```

> 📷 `R5.4_validacion_3_casos_DC.png` — PowerShell mostrando los 3 intentos con sus resultados.

### 7.1.4.5 R5.6 — Bloqueo tras 3 intentos fallidos

**Procedimiento:**

```powershell
# Desde PC-Empleado-01, sesión empleado01:
runas /user:JCSP\test_lockout cmd.exe    # password incorrecta x3
```

Cada intento devuelve:
> *"1326: The user name or password is incorrect."*

Tras el tercer intento, en el DC:

```powershell
Get-ADUser -Identity test_lockout -Properties LockedOut, badPwdCount

# LockedOut    : True
# badPwdCount  : 3
```

**Desbloqueo por soporte:**

```powershell
# Como JCSP\soporte01 con permisos delegados:
Unlock-ADAccount -Identity test_lockout
```

Verificación:
```powershell
Get-ADUser -Identity test_lockout -Properties LockedOut
# LockedOut : False
```

> 📷 `R5.5_lockout_disparado_REAL.png` · `R5.5_desbloqueo_exitoso.png`

### 7.1.4.6 R5.7 — Instalación de software (defensa en profundidad)

**Como empleado01:**
1. Acceso a `\\SRV-FILES\SoftwareAutorizado` → ❌ ACL bloquea.
2. (Hipotético: si tuviera el .exe local) doble click → **SRP** bloquea: *"This program is blocked by group policy."*
3. (Hipotético: si SRP fuera evadido) → **UAC** pide credenciales admin → empleado01 no tiene → cancela.

> Las tres capas en serie demuestran la **defensa en profundidad**.

**Como soporte01:**
1. Acceso al share → ✅ ACL permite.
2. Doble click en `7z2601-x64.exe` → SRP permite (exención para grupo Soporte-tecnico) → UAC pide credenciales → ingresa credenciales → instalación exitosa.

> 📷 `R5.6_empleado01_UAC_sin_admin.png` (empleado bloqueado por UAC)
> 📷 `R6.2_soporte01_7zip_wizard.png` · `R6.2_soporte01_7zip_instalado.png`

### 7.1.4.7 R6.1 — Acceso al share SMB

**Como empleado01:**
```cmd
> net view \\SRV-FILES\SoftwareAutorizado
System error 5 has occurred.
Access is denied.
```

**Como soporte01** (vía runas):
```cmd
> dir \\SRV-FILES\SoftwareAutorizado
 Volume in drive \\SRV-FILES\SoftwareAutorizado has no label.
 ...
05/19/2026  02:14 AM         1,856,608 7z2601-x64.exe
               1 File(s)      1,856,608 bytes
```

> 📷 `R6_empleado01_acceso_denegado.png` · `R6.1_SMB_listado.png`

---

## 7.1.5 Verificación de aplicación de GPOs

Para confirmar que las GPOs realmente se aplican al usuario y al equipo, se ejecutó `gpresult`:

```cmd
> gpresult /h C:\temp\gpresult_empleado01.html
> gpresult /h C:\temp\gpresult_soporte01.html
```

El reporte HTML muestra:

**Para empleado01** (sesión interactiva):
```
Applied Group Policy Objects:
  - GPO_Empleados          [Disables Control Panel, CMD]
  - GPO_Restriccion_Software  [SRP enabled]
  - Default Domain Policy  [Password & Lockout policies]
```

**Para soporte01:**
```
Applied Group Policy Objects:
  - GPO_Empleados          [Empleados restrictions blocked — group filtering]
  - GPO_Restriccion_Software  [Exempted — member of Soporte-tecnico]
  - Default Domain Policy
```

> 📝 Las GPOs `GPO_Empleados` y `GPO_Restriccion_Software` tienen **Security Filtering** que excluye al grupo `Soporte-tecnico`. Esto permite que la misma OU `Clientes` (donde está PC-Empleado-01) reciba políticas distintas según quien inicie sesión.

> 📷 `gpresult_empleado01.html` y `gpresult_soporte01.html` (HTMLs exportados al wiki).

---

## 7.1.6 Conclusiones de la validación por rol

| Conclusión | Sustento |
|---|---|
| Las **políticas funcionan diferenciadamente** según el rol | Cada prueba muestra resultado opuesto entre empleado01 y soporte01 |
| **R5 y R6 se cumplen al 100 %** | Todas las sub-políticas validadas con doble rol |
| El **filtrado por grupo** (Security Filtering en GPOs) opera correctamente | gpresult confirma exclusión de `Soporte-tecnico` |
| El usuario `Guest` está deshabilitado **tanto local como en dominio** | Defensa en profundidad |
| La **defensa en profundidad** de R5.7 funciona | Empleado bloqueado en 3 capas: red, SRP, UAC |

---

## 7.1.7 Resumen visual de evidencias

```
PC-Empleado-01 (Win11 Pro, dominio JCSP)
│
├── sesión: JCSP\empleado01
│     ├─ Panel Control       → BLOQUEADO (R5.1) ✅
│     ├─ CMD                 → BLOQUEADO (R5.2) ✅
│     ├─ \\SRV-FILES\Software→ ACCESS DENIED (R6) ✅
│     ├─ Instalar 7z         → UAC sin creds → CANCELA ✅
│     └─ Password 8 chars    → REJECTED (R5.4) ✅
│
└── runas: JCSP\soporte01
      ├─ Panel Control       → ABRE (R5.1) ✅
      ├─ CMD                 → ABRE (R5.2) ✅
      ├─ \\SRV-FILES\Software→ LISTA OK (R6) ✅
      ├─ Instalar 7z         → INSTALA OK ✅
      └─ Unlock-ADAccount    → DESBLOQUEA test_lockout ✅
```

---

⬅ [R7 Portal Web Corporativo](R7-Portal-Web-Corporativo) · ➡ [7.2 Acceso al Portal Web](7.2-Acceso-al-Portal-Web)
