# ?? Abarrotes "El Trébol" ? Sistema Punto de Venta (POS) e Inventario

## 1. Resumen Ejecutivo

### Descripción del Proyecto
**Abarrotes "El Trébol" POS** es una aplicación web empresarial desarrollada en **Java 17 y Spring Boot**, diseñada para digitalizar y automatizar la gestión de ventas en mostrador, el control de existencias en almacén y el corte de caja diario de una PyME del sector comercio minorista.

### Problema Identificado
Previamente, el establecimiento administraba sus precios, inventario y ventas diarias únicamente en un cuaderno físico. Esto provocaba desabasto inesperado en productos de alta rotación, errores de suma manual durante horas pico, falta de visibilidad financiera al cierre de jornada y pérdida de tiempo en conteos físicos.

### Solución Implementada
Se desarrolló una aplicación web responsiva de despliegue ágil (local o en la nube) estructurada en tres módulos funcionales desacoplados:
1. **Seguridad y Control de Acceso (`auth`):** Autenticación mediante **JSON Web Tokens (JWT)**, cifrado de contraseñas con **BCrypt** y separación de privilegios por roles (`ADMIN` y `CAJERO`).
2. **Catálogo e Inventario (`inventory`):** Gestión CRUD de artículos, búsqueda instantánea por nombre o código de barras, registro de entradas por resurtido y alertas visuales de stock mínimo.
3. **Ventas y Corte Diario (`sales`):** Carrito de cobro en mostrador, cálculo automático de cambio, descuento transaccional de inventario y reporte consolidado de ventas por fecha.

### Arquitectura de la Solución
La solución sigue una arquitectura cliente-servidor en capas sobre **Spring Boot 3.3.5** con servidor embebido **Apache Tomcat**:
- **Capa de Presentación:** Interfaz web ligera (`HTML5 / CSS3 / JavaScript Vanilla`) servida de forma estática desde el servidor web embebido, adaptable a PC, laptop o tableta.
- **Capa de Seguridad y API REST:** Controladores RESTful protegidos mediante filtros `Spring Security + JWT` que intercambian datos en formato `JSON` sobre HTTP/HTTPS.
- **Capa de Negocio y Persistencia:** Servicios transaccionales (`@Transactional`) comunicados con **Spring Data JPA / Hibernate** hacia una base de datos **H2** persistida en archivo local (`./data/eltrebol_db`) en modo de compatibilidad **MySQL**.

---

## 2. Tabla de Contenidos (Documentación Técnica)

Consulta cada sección detallada en la **Wiki oficial del repositorio**:

- [1. Requerimientos Técnicos del Sistema](https://github.com/pastelin/abarrotes-eltrebol/wiki/1.-Requerimientos-Tecnicos)
- [2. Guía de Instalación y Despliegue (Desarrollo y Producción)](https://github.com/pastelin/abarrotes-eltrebol/wiki/2.-Instalacion-y-Despliegue)
- [3. Configuración del Producto y Requerimientos](https://github.com/pastelin/abarrotes-eltrebol/wiki/3.-Configuracion)
- [4. Manual de Uso (Usuario Final / Cajero y Administrador)](https://github.com/pastelin/abarrotes-eltrebol/wiki/4.-Manual-de-Uso)
- [5. Guía de Contribución (Gitflow y Pull Requests)](https://github.com/pastelin/abarrotes-eltrebol/wiki/5.-Guia-de-Contribucion)
- [6. Roadmap (Funcionalidades Futuras V2.0)](https://github.com/pastelin/abarrotes-eltrebol/wiki/6.-Roadmap)