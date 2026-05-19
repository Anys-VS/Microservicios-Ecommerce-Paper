# 🛒 Proyecto Ecommerce — Arquitectura de Microservicios

> Solución de **e-commerce** desarrollada bajo una arquitectura de **microservicios**, donde cada servicio es independiente y se comunica mediante APIs REST y autenticación con JWT.

---

# 📦 Microservicios

## 🔐 `autenticacion-service-ecommerce`
Servicio encargado de la autenticación y autorización de usuarios.

### Funcionalidades
- Login de usuarios
- Generación de tokens JWT
- Validación de autenticación
- Seguridad entre microservicios

---

## 👤 `usuario-service`
Gestión completa de usuarios de la plataforma.

### Funcionalidades
- Registro de usuarios
- Consulta de usuarios
- Actualización de información
- Validación de email único

---

## 🛒 `carrito-service`
Administración de carritos de compra por usuario.

### Funcionalidades
- Crear carrito
- Agregar productos
- Eliminar productos
- Consultar carrito activo
- Integración con productos y usuarios

---

## 📦 `producto`
Microservicio encargado de la gestión de productos.

### Funcionalidades
- CRUD de productos
- Consulta de stock
- Validación de disponibilidad
- Búsqueda de productos

---

## 📄 `ecommerce-orden-feature-logica-orden`
Servicio responsable de la lógica de órdenes.

### Funcionalidades
- Creación de órdenes
- Validación de carrito
- Integración con usuario y productos
- Gestión del estado de órdenes

---

## 💳 `ecommerce-pago-feature-logica-pago`
Procesamiento de pagos del sistema.

### Funcionalidades
- Validación de órdenes
- Validación de usuario
- Procesamiento de pagos
- Confirmación de transacciones

---

# 🔄 Flujo General del Sistema

```text
1. El usuario se registra y autentica
   → autenticacion-service-ecommerce
   → usuario-service

2. El usuario agrega productos al carrito
   → carrito-service
   → producto

3. Se genera una orden a partir del carrito
   → ecommerce-orden-feature-logica-orden

4. El usuario realiza el pago
   → ecommerce-pago-feature-logica-pago
```

---

# 🧰 Tecnologías Utilizadas

| Tecnología | Descripción |
|---|---|
| Java 17 | Lenguaje principal |
| Spring Boot | Framework backend |
| Maven | Gestión de dependencias |
| Oracle DB | Base de datos |
| JWT | Autenticación segura |
| REST API | Comunicación entre servicios |

---

# ▶️ Ejecución de los Microservicios

Cada microservicio puede ejecutarse de forma independiente con:

```bash
./mvnw spring-boot:run
```

> ⚠️ En macOS puede ser necesario dar permisos de ejecución:

```bash
chmod +x mvnw
```

Luego ejecutar nuevamente:

```bash
./mvnw spring-boot:run
```

---

# ⚙️ Configuración

Configurar las credenciales de Oracle y el Wallet en:

```text
src/main/resources/application.properties
```

Ejemplo:

```properties
spring.datasource.url=
spring.datasource.username=
spring.datasource.password=
```

---

# 🏗️ Diagrama de Arquitectura

```mermaid
graph TD;

  A[👤 Usuario] -->|Login / Registro| B(🔐 autenticacion-service-ecommerce)

  A -->|Gestión de usuarios| C(👤 usuario-service)

  A -->|Carrito de compras| D(🛒 carrito-service)

  D -->|Consulta productos| E(📦 producto)

  A -->|Genera órdenes| F(📄 ecommerce-orden-feature-logica-orden)

  F -->|Consulta carrito| D
  F -->|Consulta usuario| C
  F -->|Consulta productos| E

  F -->|Procesa pago| G(💳 ecommerce-pago-feature-logica-pago)

  G -->|Valida usuario| C
  G -->|Valida orden| F
```

---

# 📝 Notas Importantes

- Cada microservicio posee su propio `README.md`.
- Los servicios son independientes y escalables.
- Es necesario configurar Oracle Wallet en cada servicio.
- La comunicación entre servicios se realiza mediante APIs REST.
- JWT se utiliza para proteger endpoints y validar sesiones.

---

# 🚀 Objetivo del Proyecto

Este proyecto busca implementar una arquitectura moderna basada en microservicios para un sistema e-commerce, aplicando:

- Separación de responsabilidades
- Escalabilidad
- Seguridad con JWT
- Comunicación REST
- Buenas prácticas con Spring Boot


# 👥 Colaboradores del Proyecto

Este proyecto fue desarrollado de manera colaborativa por:

| Integrante | GitHub |
|---|---|
| 👩‍💻 Anys | [@Anys-VS](https://github.com/Anys-VS) |
| 👩‍💻 Carolina | [@CaroCatF](https://github.com/CaroCatF) |
| 👨‍💻 Pablo | [@Pab-Gom](https://github.com/Pab-Gom) |


---

## 🤝 Trabajo Colaborativo

Cada integrante participó en distintas áreas del desarrollo del sistema, incluyendo:

- Diseño de arquitectura de microservicios
- Desarrollo backend con Spring Boot
- Integración entre servicios
- Configuración de Oracle DB
- Implementación de autenticación JWT


✨ Proyecto académico desarrollado utilizando metodologías colaborativas y control de versiones con Git y GitHub.
