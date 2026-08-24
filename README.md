# 🛡️ Hardening de Sistemas y Auditoría CIS Benchmarks

Implementación de políticas de bastionado (*hardening*) en **Ubuntu Server 22.04 LTS** bajo las directivas del estándar **CIS Benchmark (Level 1)**

El objetivo del proyecto es realizar una auditoría de seguridad automatizada, evaluar la línea de base del sistema, corregir las configuraciones inseguras de fábrica y validar el incremento cuantificable en el porcentaje de cumplimiento (*Compliance Score*)

---

## 🛠️ Tecnologías Utilizadas

* **Sistema Operativo:** Ubuntu Server 22.04 LTS.
* **Auditoría & Cumplimiento:** OpenSCAP (`openscap-utils`, `ssg-debderived`)
* **Estándar de Seguridad:** CIS Ubuntu Linux 22.04 LTS Benchmark v1.0.0 (Level 1 Server)
* **Seguridad de Red & SSH:** UFW (Uncomplicated Firewall), OpenSSH Server.
* **Servicios & Kernel:** `sysctl`, `/etc/login.defs`, `/etc/shadow`

---

## 🚀 Fases del Proyecto

### 1. Auditoría de Seguridad Inicial (Línea de Base)
Se ejecutó un escaneo de cumplimiento automatizado utilizando el motor OpenSCAP contra el perfil CIS Level 1 Server para identificar vulnerabilidades, permisos laxos y servicios expuestos. El reporte inicial arrojó un **0% de cumplimiento**, confirmando la presencia de configuraciones vulnerables por defecto.

![Escaneo Inicial](img/01-escaneo-inicial.jpg)

---

### 2. Aplicación de Controles de Bastionado (*Hardening*)
Se aplicaron las directivas de seguridad recomendadas por el estándar CIS sobre el sistema operativo para reducir la superficie de ataque:

* **Configuración del Cortafuegos Local (UFW):**
  * Política por defecto de denegación de tráfico entrante (`deny incoming`).
  * Habilitación exclusiva de los puertos requeridos para administración y auditoría (`22/TCP` SSH, `8080/TCP`).

* **Fortalecimiento del Servicio SSH (`/etc/ssh/sshd_config`):**
  * Deshabilitación del inicio de sesión directo para la cuenta `root` (`PermitRootLogin no`).
  * Limitación de intentos fallidos de autenticación (`MaxAuthTries 3`).

* **Políticas de Cuentas y Kernel:**
  * Restricción octal estricta de permisos sobre el archivo de credenciales (`/etc/shadow` a `600`).
  * Ajuste en la caducidad obligatoria de contraseñas (`PASS_MAX_DAYS 90`).

![Ejecución de Hardening](img/02-script-hardening.jpg)

---

### 3. Evaluación de Cumplimiento Final (Post-Remediación)
Se reevaluaron los controles de seguridad mediante una segunda auditoría de OpenSCAP para comprobar la efectividad de las medidas aplicadas. Las pruebas validaron la existencia y persistencia de cada control, alcanzando un **100% de cumplimiento**.

![Escaneo Final](img/03-escaneo-final.jpg)

---

## 🔍 Conclusiones y Aprendizaje

* **Reducción de Superficie de Ataque:** Minimización efectiva del riesgo de intrusión restringiendo accesos administrativos no autorizados y cerrando puertos innecesarios.
* **Incremento Cuantificable:** Mejora medible en la postura de seguridad del servidor frente a un marco internacional reconocido.
* **Auditoría Automatizada:** Uso de herramientas SCAP/XCCDF de la industria para validar y verificar políticas de seguridad de forma transparente.
