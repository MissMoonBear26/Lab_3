# 🌸 Laboratorio 3 - Sistema de Admisión (HTML5, Bootstrap y PHP)

<div align="center">

## 💻 Desarrollo Web

**Universidad Tecnológica de Panamá**  
**Facultad de Ingeniería en Sistemas Computacionales**

📚 **Módulo II: Diseño Web con HTML5 y CSS3 (Bootstrap v5.3.8)**  
⚙️ **Módulo III: Programación de Aplicaciones Web (PHP)**

</div>

---

## 🎀 Descripción

Este repositorio contiene los ejercicios y el desarrollo del **Laboratorio #3 de Desarrollo Web** (elaborado por la Ing. Irina Fong), enfocado en la simulación de un **Sistema de Admisión de Aspirantes para la UTP** mediante un formulario HTML5, estilos con **Bootstrap v5.3.8** y procesamiento/validación del lado del servidor con **PHP** sin uso de base de datos[cite: 1].

Durante el laboratorio se aplican conceptos de estructura semántica, componentes responsivos, inclusión modular de archivos, validación y formateo de datos, control de rango de edad y subida segura de archivos[cite: 1].

---

## 🛠️ Tecnologías

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📂 Contenido

| 📁 Recurso | 📝 Descripción |
|---|---|
| `index.php` | Página principal con el formulario visual de registro (`enctype="multipart/form-data"`) |
| `procesar.php` | Backend en PHP que valida, sanitiza, normaliza los datos, verifica la edad y guarda la fotografía |
| `includes/header.php` | Componente modular con `<header>`, `Navbar` y `Breadcrumb` dinámico según la página actual (`basename`) |
| `includes/footer.php` | Componente modular con `<footer>`, eslogan/identificación institucional, enlaces rápidos/contacto y año dinámico (`echo date('Y')`) |
| `uploaded_files/` | Carpeta con permisos de escritura para guardar las fotografías de los aspirantes, protegida contra acceso directo desde el navegador |
| `.gitkeep` | Archivo oculto opcional para mantener la carpeta `uploaded_files/` en Git cuando esté vacía |[cite: 1]

---

## 📚 Temas trabajados

### 🌐 HTML5 y Bootstrap v5.3.8

- 📄 Estructura básica de documentos HTML5 y etiquetas semánticas (`<header>`, `<main>`, `<section>`, `<footer>`)
- ⚙️ Configuración de metadatos (`UTF-8`, `viewport` con `initial-scale=1.0`, `title`, `description`, `author`, `robots` y `theme-color`)
- 📱 Diseño responsivo con **Bootstrap v5.3.8** (`Navbar`, `Breadcrumb`, formulario y pie de página)
- 📝 Campos requeridos de formulario (`type="text"`, `type="date"`, `placeholder`, selección de sexo *Hombre* / *Mujer* y carga de archivo)
- 📤 Envío de archivos mediante `enctype="multipart/form-data"` y botón **Registrar Aspirante**[cite: 1]

### ⚙️ PHP y Seguridad

- 🧩 Modularización mediante `include` para `header.php` y `footer.php`
- 🧭 Detección de página activa con `basename($_SERVER['PHP_SELF'])` para las migas de pan (`Breadcrumb`)
- ✅ Validación de campos obligatorios y verificación de edad en el rango de **18 a 70 años**
- 🛡️ Saneamiento de entradas con `htmlspecialchars()` y `strip_tags()` para prevenir XSS e inyección de etiquetas
- 🔤 Normalización de texto con `trim()`, `ucwords(strtolower())` (formato título en nombre y apellido) y `strtoupper()` (mayúsculas)
- 🖼️ Validación de extensiones de imagen (`jpg`, `jpeg`, `png`, `gif`, `webp`) y almacenamiento seguro en `./uploaded_files/` restringiendo el acceso directo desde el navegador[cite: 1]

---

## 🎯 Objetivo

Desarrollar competencias técnicas en la creación de aplicaciones web con **HTML5**, **Bootstrap v5.3.8** y **PHP**, simulando un sistema de admisión de aspirantes de la UTP con estructuras semánticas, componentes modulares, validación de datos, control de edad y gestión segura de archivos sin base de datos[cite: 1].

---

<div align="center">

## 👩🏻‍💻 Autora

### 🌷 Nohelis Castro

**Universidad Tecnológica de Panamá**  
**Facultad de Ingeniería en Sistemas Computacionales**

</div>
