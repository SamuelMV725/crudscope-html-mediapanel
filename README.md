# CRUDScope – HTML MediaPanel

## 📌 Descripción general
Este proyecto es una página estática en HTML que simula el panel de un sistema CRUD para tareas.  
El objetivo es practicar estructuras semánticas, etiquetas no semánticas, tablas, formularios, elementos multimedia y etiquetas menos comunes como `<base>`, `<abbr>` y `<time>`.

---

# 📚 Investigación de etiquetas

## ✔️ Estructura
**html, head, body, title, base, meta**  
Se usan para definir la estructura general del documento y metadatos esenciales.  
Un caso típico es comenzar cualquier archivo HTML con esta estructura.

---

## ✔️ Etiquetas semánticas
**header, nav, main, section, article, aside, footer, address, time**  
Proveen significado al contenido, ayudando a navegadores y lectores de pantalla.  
Ejemplo: `<nav>` para menús de navegación; `<article>` para contenido independiente.

---

## ✔️ Etiquetas no semánticas
**div, span**  
Se usan para agrupar contenido sin aportar significado adicional.  
Ejemplo: `<div>` para dividir bloques; `<span>` para resaltar fragmentos en un párrafo.

---

## ✔️ Texto
**h1, h2, h3, p, strong/b, em/i, u, mark, abbr**  
Sirven para estructurar y resaltar contenido textual.  
Ejemplo: `<abbr>` explica siglas como CRUD.

---

## ✔️ Tablas
**table, tr, th, td**  
Permiten representar información tabular.  
Ejemplo típico: listados de datos dentro de un CRUD.

---

## ✔️ Formularios
**form, label, input, textarea, button**  
Permiten crear entradas interactivas.  
Ejemplo: formularios de creación o actualización de tareas.

---

## ✔️ Multimedia
**img, audio, video, source**  
Se usan para insertar contenido visual o auditivo directamente en la página.  
Ejemplo: videos explicativos o imágenes ilustrativas sin necesidad de enlaces externos.

---

# 🧩 Diferencias entre etiquetas semánticas y no semánticas

### ✔️ Etiquetas semánticas
Aportan significado al contenido.  
Ejemplo: usar `<article>` para una entrada de blog.

### ✔️ Etiquetas no semánticas
No aportan significado, solo estructura o estilo.  
Ejemplo: usar `<div>` para agrupar componentes de un formulario.

---

# 🔍 Enfoque en etiquetas poco comunes

### ✔️ `<base>`
Define la URL base para todos los enlaces relativos del documento.  
Permite que varios enlaces funcionen sin escribir rutas completas.

### ✔️ `<abbr>`
Sirve para mostrar siglas con su significado.  
Ejemplo: `<abbr title="Crear, Leer, Actualizar, Eliminar">CRUD</abbr>`.

### ✔️ `<time>`
Representa fechas u horas legibles por humanos y máquinas.  
Ejemplo: registrar la fecha de creación de una tarea.

### ✔️ Multimedia vs. enlaces
Las etiquetas `<audio>` y `<video>` permiten reproducir contenido directamente en el navegador,  
mientras que un enlace solo lleva al archivo. Ofrecen controles y mejor accesibilidad.

---

# 📚 Referencias
- Documentación MDN Web Docs  
- W3Schools – HTML Reference  
- Material de clase y ejemplos propios  
