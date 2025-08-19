
# Sistema de Gestión de Contactos 📂

Bienvenido al repositorio del proyecto **"Sistema de Gestión de Contactos"**. Esta es una aplicación web full-stack desarrollada para gestionar contactos de manera eficiente, permitiendo operaciones CRUD (Crear, Leer, Actualizar y Borrar).

---

## 🛠️ Tecnologías Utilizadas

Este proyecto fue construido utilizando un stack de tecnologías robusto y moderno:

### Backend
- **Spring Boot 3.5.3:** Un framework que simplifica la creación de aplicaciones stand-alone y de grado de producción basadas en Spring.
- **Spring Data JPA:** Proporciona un soporte avanzado para la capa de persistencia con JPA.
- **Spring Web:** Facilita la creación de aplicaciones web, incluyendo APIs RESTful.
- **MySQL Connector/J:** El controlador JDBC necesario para conectarse a la base de datos MySQL.
- **Lombok:** Una herramienta que reduce el código repetitivo, como getters, setters y constructores, mediante anotaciones.

### Frontend
- **Thymeleaf:** Un motor de plantillas del lado del servidor que se integra perfectamente con Spring, permitiendo la creación de vistas dinámicas.

---

## 🚀 Requisitos del Sistema

Para ejecutar este proyecto, asegúrate de tener instaladas las siguientes herramientas:
- **JDK (Java Development Kit) 24** o superior
- **Maven** para la gestión de dependencias y el `build`.
- **MySQL Server** para la base de datos.

---

## ⚙️ Configuración y Ejecución

1.  **Clona el repositorio:**
    ```bash
    git clone [https://github.com/tu-usuario/nombre-del-repositorio.git](https://github.com/tu-usuario/nombre-del-repositorio.git)
    cd nombre-del-repositorio
    ```

2.  **Configura la base de datos:**
    Asegúrate de tener un servidor MySQL en ejecución.
    - Crea una base de datos con el nombre que prefieras (ej. `contactos_db`).
    - Configura la conexión a la base de datos en el archivo `src/main/resources/application.properties` (o `application.yml`):
    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/contactos_db
    spring.datasource.username=tu-usuario
    spring.datasource.password=tu-contraseña
    ```

3.  **Ejecuta la aplicación:**
    Puedes usar tu IDE (IntelliJ IDEA) o la línea de comandos de Maven:
    ```bash
    mvn spring-boot:run
    ```

4.  **Accede a la aplicación:**
    Una vez que la aplicación se inicie, podrás acceder a ella en tu navegador en la siguiente URL:
    ```
    http://localhost:8080
    ```

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si encuentras un error o tienes alguna sugerencia, por favor, abre un "issue" o envía un "pull request".
