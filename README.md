# Lab_3# 🎓 Laboratorio #3 - Sistema de Admisión (HTML5, Bootstrap y PHP)

<div align="center">

## 💻 Desarrollo Web

**Universidad Tecnológica de Panamá**  
**Facultad de Ingeniería de Sistemas Computacionales**

📚 **Módulo II: Diseño Web con HTML5 y CSS3 (Bootstrap v5.3.8)**  
⚙️ **Módulo III: Programación de Aplicaciones Web (PHP)**

</div>

---

## 📋 Descripción

Este repositorio contiene el desarrollo del **Laboratorio #3 de Desarrollo Web** (elaborado por la Ing. Irina Fong), enfocado en la simulación de un **Sistema de Admisión de Aspirantes para la UTP** mediante formularios HTML5, diseño responsivo con **Bootstrap v5.3.8** y procesamiento/validación del lado del servidor con **PHP** (sin uso de base de datos)[cite: 1].

---

## 🛠️ Tecnologías y Herramientas

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📂 Estructura del Proyecto

| 📁 Recurso / Archivo | 📝 Descripción |
|---|---|
| `index.php` | Página principal con el formulario visual de registro (`enctype="multipart/form-data"`) |
| `procesar.php` | Script backend que valida, sanitiza, formatea los datos, verifica la edad y gestiona la carga segura de la fotografía |
| `includes/header.php` | Componente modular con `<header>`, barra de navegación (`Navbar`) y `Breadcrumb` dinámico según la página actual (`basename`) |
| `includes/footer.php` | Componente modular con `<footer>`, identificación institucional, enlaces rápidos/contacto y año dinámico (`echo date('Y')`) |
| `uploaded_files/` | Directorio con permisos de escritura para almacenar las fotografías de los aspirantes de forma segura (protegido contra acceso directo desde el navegador) |
| `.gitkeep` | Archivo opcional en `uploaded_files/` para mantener la carpeta rastreada en Git si está vacía |

---

## 📝 Especificaciones del Formulario y Procesamiento

### 1. Interfaz y Metadatos (`index.php` y `header.php`)
- Uso de etiquetas semánticas HTML5 (`<header>`, `<main>`, `<section>`, `<footer>`) y componentes de **Bootstrap v5.3.8**[cite: 1].
- Inclusión de metadatos esenciales: `charset="UTF-8"`, `viewport` (`width=device-width, initial-scale=1.0`), `title`, `description`, `author`, `robots` (`noindex, nofollow`) y `theme-color`[cite: 1].
- Campos requeridos del aspirante:
  - **Nombre** (`type="text"`, requerido, con `placeholder`)[cite: 1]
  - **Apellido** (`type="text"`, requerido, con `placeholder`)[cite: 1]
  - **Identificación** (`type="text"`, requerido, con `placeholder`)[cite: 1]
  - **Fecha de Nacimiento** (`type="date"`, requerido)[cite: 1]
  - **Sexo** (requerido: *Hombre* / *Mujer*)[cite: 1]
  - **Fotografía del Aspirante** (formatos permitidos: `jpg`, `jpeg`, `png`, `gif`, `webp`)[cite: 1]
  - Botón de envío: **Registrar Aspirante**[cite: 1]

### 2. Validaciones, Seguridad y Formato (`procesar.php`)
- Verificación de campos obligatorios no vacíos mediante estructuras condicionales (`if`)[cite: 1].
- **Seguridad y saneamiento:** aplicación de `htmlspecialchars()` y `strip_tags()` para prevenir inyección de código/XSS[cite: 1].
- **Normalización de texto:**
  - `trim()` para eliminar espacios sobrantes al inicio y final[cite: 1].
  - `ucwords(strtolower())` en **Nombre** y **Apellido** para estandarizar a formato tipo título (ej. `"sofia"` $\rightarrow$ `"Sofía"`, `"norma"` $\rightarrow$ `"Norma"`)[cite: 1].
  - `strtoupper()` para campos de identificación o códigos en mayúsculas
