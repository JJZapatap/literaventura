# LiterAventuras · Lengua Castellana y Literatura

Aplicación educativa gamificada para primaria y bachillerato, con seguimiento del avance mediante `localStorage`.

## Funcionalidades

- Registro del participante: nombre, curso/grupo, nivel y avatar literario.
- Actividades para Primaria: Reino de las Palabras, Bosque Ortográfico, Cueva del Cuento y Ordena la Historia.
- Actividades para Bachillerato: Mapa de Géneros, Laboratorio de Figuras Literarias, Rutas del Texto y Taller de Poesía.
- Tipos de actividad: arrastrar y soltar, clasificación, comprensión lectora y selección múltiple.
- Guardado local de ranking, mundos completados, mejores puntajes, estrellas, intentos e historial.
- Panel docente con clave: `literatura123`.
- Exportación en CSV y JSON.

## Archivos

```text
index.html
assets/css/styles.css
assets/js/app.js
README.md
```

## Cambiar clave docente

En `assets/js/app.js`, cambia esta línea:

```javascript
const TEACHER_PASSWORD = "literatura123";
```

## Nota sobre localStorage

Los datos quedan guardados solo en el navegador donde se usa la aplicación. Para datos centralizados en varios equipos, se recomienda Firebase, Supabase o PHP/MySQL.

## Publicación

Puedes subir la carpeta a GitHub Pages, Netlify, Vercel o un servidor institucional.
