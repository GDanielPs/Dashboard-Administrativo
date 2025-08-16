# 📊 Dashboard Administrativo

Este proyecto corresponde al **dashboard administrativo** desarrollado como parte de la guía de laboratorio de Diseño Web.  
Incluye un panel de control con sidebar, tarjetas, gráficas, tabla de ventas y un footer, implementado con **HTML5, CSS Grid y Flexbox**.

---

## 🚀 Tecnologías usadas
- **HTML5** → estructura semántica y etiquetas con roles ARIA.  
- **CSS3** → Grid, Flexbox, variables, transiciones y media queries.  
- **Font Awesome** → íconos accesibles con `aria-hidden`.  

---

## 📂 Estructura del proyecto
/dashboard
├── index.html # Estructura principal
├── styles.css # Estilos generales, grid y flexbox
├── /evidencias # Capturas de pantalla en diferentes dispositivos
│ ├── desktop.png
│ ├── tablet.png
│ └── mobile.png
└── README.md # Documentación del proyecto


---

## 🖥️ Vista del Dashboard

### 🔹 Desktop
![Vista Desktop](./evidencias/desktop.png)

### 🔹 Tablet
![Vista Tablet](./evidencias/tablet.png)

### 🔹 Móvil
![Vista Móvil](./evidencias/mobile.png)

---

## 📌 Características principales

### ✅ Estructura avanzada en HTML5
- Uso de etiquetas semánticas: `<header>`, `<aside>`, `<main>`, `<footer>`, `<nav>`, `<section>`, `<article>`.  
- Roles ARIA y atributos de accesibilidad (`role`, `alt`, `aria-hidden`).  
- Inclusión de **skip link** para navegación rápida con teclado.  

### ✅ Maquetación con CSS Grid
- Layout general con `display: grid` y `grid-template-areas`.  
- Sidebar, header, main y footer definidos en áreas.  
- Reestructuración de grilla en pantallas pequeñas.  

### ✅ Flexbox
- Sidebar en columna con `flex-direction: column`.  
- Header con distribución de elementos `space-between`.  
- Componentes internos (cards, tabla) organizados con flex.  

### ✅ Diseño avanzado e interactividad
- Sidebar colapsable en móvil (hamburguesa + overlay).  
- Hover y focus en enlaces y tarjetas.  
- Transiciones suaves con `transition`.  
- Variables CSS para colores y fácil personalización.  

### ✅ Responsividad
- Media queries a **900px** y **640px**.  
- Sidebar convertido en overlay en móviles.  
- Cards y tabla adaptadas a una sola columna en pantallas pequeñas.  

### ✅ Accesibilidad
- Contraste de colores en texto y fondo.  
- Navegación por teclado (`tabindex` en tabla, skip link).  
- Indicadores visuales de foco (`:focus`).  

---

## 📖 Decisiones de diseño
1. Se eligió un **sidebar oscuro** y contenido en tarjetas claras para mayor contraste visual.  
2. Se implementó un **botón hamburguesa** en móvil para mantener el sidebar accesible sin ocupar espacio.  
3. Se utilizaron **variables CSS** para permitir cambios de tema de manera sencilla.  
4. Se buscó cumplir con **accesibilidad básica** (roles ARIA, navegación por teclado, contraste).  

---

## 👤 Autor
**Daniel Patiño**  
Estudiante de Ingeniería de Software
UMB

---
