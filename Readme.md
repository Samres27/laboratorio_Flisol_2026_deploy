
#  Client-Side Vulnerabilities Workshop
### Instructor: Samuel Navia Peña (@samres27)

Bienvenido al taller práctico de seguridad en el cliente. Este entorno contiene una serie de laboratorios desarrollados en **Python (Flask)** diseñados para explotar vulnerabilidades críticas en el navegador.

##  Infraestructura de Red
Todos los laboratorios corren localmente. Asegúrate de tener acceso a los siguientes puertos:

| Servicio | URL Local | Descripción |
| :--- | :--- | :--- |
| **Mail Server** | `http://127.0.0.1:1000` | Servidor de correo para interceptar tokens y registros. |
| **Flag Submission** | `http://127.0.0.1:1001` | Plataforma para validar las flags encontradas. |

---

##  Laboratorios de Entrenamiento

### 1. XSS (Cross-Site Scripting)
* **Target:** Tienda Web (E-commerce).
* **Puerto:** `80`
* **Objetivo:** Encontrar **5 Flags**.
* **Enfoque:** Inyecciones persistentes, reflejadas y variantes que afectan la integridad de la tienda.

### 2. CSRF (Cross-Site Request Forgery)
* **Target:** Blog.
* **Puerto:** `81`
* **Objetivo:** Encontrar **3 Flags**.
* **Enfoque:** Forzar acciones a otros usuarios (subida de blogs, borrado de posts) sin el consentimiento del usuario.

### 3. Clickjacking (UI Redressing)
* **Target:** Plataforma de Música.
* **Puerto:** `82`
* **Objetivo:** Encontrar **2 Flags**.
* **Enfoque:** Uso de iframes invisibles para engañar al usuario y forzar el cambio de correo o borrado de cuenta.

### 4. DOM-Based Vulnerabilities
* **Target:** Plataforma de Cursos Online (E-learning).
* **Puerto:** `83`
* **Objetivo:** Encontrar **3 Flags**.
* **Enfoque:** Manipulación de fuentes (*sources*) y sumideros (*sinks*) directamente en la lógica de JavaScript del lado del cliente.

---

##  Cómo empezar

1.  Asegúrate de que el **Docker Compose** esté corriendo correctamente.
```
docker compose up
```
2.  Accede al **Mail Server (Puerto 1000)**; será tu herramienta principal para ver qué ocurre en el "mundo exterior" de las apps.
3.  Explora cada sitio web buscando vectores de entrada.
4.  Cuando encuentres una flag (formato `FLAG{...}`), regístrala en el portal de **Flag Submission (Puerto 1001)**.

---

** Disclaimer:**
Este entorno ha sido creado con fines exclusivamente educativos. El uso de estas técnicas fuera de este laboratorio es responsabilidad única del usuario. 

**Happy Hacking!** 