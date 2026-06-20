# GameStore - E-commerce de Videojuegos

![Angular](https://img.shields.io/badge/Angular-21-red?style=for-the-badge&logo=angular)
![Node.js](https://img.shields.io/badge/Node.js-18-green?style=for-the-badge&logo=node.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-blue?style=for-the-badge&logo=postgresql)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue?style=for-the-badge&logo=typescript)

---

## Descripción

**GameStore** es una plataforma de venta de videojuegos para PC desarrollada como proyecto universitario. Es una aplicación **Full Stack** que permite a los usuarios explorar un catálogo de videojuegos, buscar por nombre o categoría, y comprar juegos de forma sencilla.

Los usuarios pueden **crear una cuenta**, **iniciar sesión** y gestionar su **carrito de compras** con opción de confirmar o cancelar la compra antes de finalizar. La plataforma mantiene un historial de compras por usuario y actualiza el stock automáticamente.

---

## ¿Cómo funciona?

1. El usuario explora el catálogo de videojuegos.
2. Puede buscar juegos por **nombre** o filtrar por **categoría**.
3. Para comprar, debe **iniciar sesión** o **registrarse**.
4. Al comprar un juego, se agrega automáticamente al **carrito**.
5. El usuario puede **confirmar** la compra o **cancelarla** antes de finalizar.
6. Una vez confirmada, la compra queda registrada en su **historial** y el stock se actualiza.

A continuación, está adjuntado un gif mostrando el funcionamiento de la página web en funcionamiento:
<img width="692" height="388" alt="GifEcoVG-ezgif com-optimize" src="https://github.com/user-attachments/assets/25986f72-61bd-4a5c-bc15-463565c7661b" />

---

## Tecnologías Utilizadas

### Backend

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **Node.js** | v18.x | Entorno de ejecución JavaScript |
| **Express.js** | v5.x | Framework web para Node.js |
| **PostgreSQL** | v14+ | Base de datos relacional |
| **Knex.js** | v3.x | Query builder para SQL |
| **Objection.js** | v3.x | ORM ligero para Node.js |
| **JWT (jsonwebtoken)** | v9.x | Autenticación con tokens |
| **bcryptjs** | v3.x | Encriptación de contraseñas |
| **CORS** | v2.x | Middleware para peticiones entre orígenes |
| **dotenv** | v17.x | Manejo de variables de entorno |
| **TypeScript** | v5.x | Superset de JavaScript con tipado |

### Frontend

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **Angular** | v21.x | Framework para aplicaciones SPA |
| **TypeScript** | v5.x | Superset de JavaScript tipado |
| **SCSS** | - | Preprocesador CSS |
| **Angular Router** | - | Sistema de navegación |
| **Angular HttpClient** | - | Peticiones HTTP al backend |
| **Angular Forms** | - | Manejo de formularios reactivos |
| **RxJS** | ~7.8.x | Programación reactiva |
| **Zone.js** | ~0.15.x | Detección de cambios en Angular |

### Herramientas de Desarrollo

| Herramienta | Descripción |
|-------------|-------------|
| **Visual Studio Code** | Editor de código |
| **Postman** | Pruebas de API |
| **Git & GitHub** | Control de versiones |
| **Angular CLI** | Generación de componentes y servicios |
| **pgAdmin** | Administración de PostgreSQL |
| **npm** | Gestor de dependencias |

---

## ¿Cómo ejecutarlo?

### Requisitos previos
- Node.js (v18 o superior)
- PostgreSQL (v14 o superior)
- **Angular CLI** (instalar con `npm install -g @angular/cli`)

(Los archivos no vienen con angular integrado debido al peso que contenia y no permitía subirlo a github de esa manera)
