# Web de FLECO Lab (Quarto)

## Qué hay aquí

| Archivo | Para qué sirve |
|---|---|
| `_quarto.yml` | Configuración: menú, pie de página, dominio, favicon. |
| `index.qmd` | Home |
| `research.qmd` | Research (líneas de investigación y publicaciones) |
| `projects.qmd` | Projects (en curso, pasados y colaborativos) |
| `people.qmd` | People |
| `teaching.qmd` | Teaching |
| `outreach.qmd` | Outreach & media |
| `repos.qmd` | Repos (código y datos) |
| `contact.qmd` | Contact |
| `assets/fleco.scss` | Colores, tipografías y estilo. |
| `assets/logo/` | Logos usados en la web (copiados del kit). |
| `assets/img/` | Fotos (de momento vacía). |
| `.github/workflows/publish.yml` | Publica la web sola en cada cambio. |
| `CNAME.example` | Marcador para el dominio propio. |

## Fotos de la portada

La portada tiene dos bandas con foto de fondo (estilo focal-lab.org). Basta con
guardar las fotos con estos nombres y la web las usa sola:

- `assets/img/banner.jpg`: foto ancha de cabecera (paisaje, unos 2400 px de ancho).
- `assets/img/research.jpg`: foto para la franja "Current research".

Mientras no existan, las bandas salen en verde oscuro.

## Cómo actualizar la web

Hay tres maneras. Las tres acaban igual: cada cambio que llega a la rama `main`
se publica solo en uno o dos minutos (pestaña **Actions** para ver el progreso).

### 1. Pedírselo a Claude (lo más cómodo)
En el proyecto, escribe qué quieres cambiar y adjunta textos, fotos o PDFs
(por ejemplo: "añade a Marta Pérez como doctoranda, esta es su foto y su bio").
Claude edita los archivos y los sube al repositorio.

### 2. Desde la web de GitHub (sin instalar nada)
- **Cambiar un texto:** abre el archivo `.qmd` de la página (por ejemplo
  `people.qmd`), pulsa el lápiz (Edit), cambia el texto y pulsa
  "Commit changes".
- **Subir una foto:** entra en la carpeta `assets/img/` (o `assets/img/people/`),
  pulsa "Add file" > "Upload files", arrastra la foto y "Commit changes".
  Luego, en el `.qmd`, sustituye el hueco gris por la foto (ver más abajo).
- **Añadir una persona, un proyecto o una noticia:** copia un bloque que ya
  exista en el `.qmd` y cambia los datos.

### 3. Desde tu ordenador (RStudio, VS Code o Positron)
Clona el repositorio, edita los `.qmd`, comprueba con `quarto preview` y haz
commit + push a `main`.

### Recomendaciones
- Nombres de archivo sin espacios ni tildes: `marta-perez.jpg`.
- Fotos en JPG y de tamaño razonable (menos de 1 MB; unos 1600 px de ancho
  para fotos grandes, 600 px para retratos).
- Si algo se rompe, en Actions aparece en rojo; el último cambio se puede
  deshacer desde el historial del archivo (History).

## Contenido pendiente

Todo lo que falta aparece en gris, en cursiva y entre corchetes (bloques `::: {.todo}` en los `.qmd`).
Para encontrarlas: buscar `.todo` en los archivos. Cuando el texto real esté
escrito, se borra el bloque entero (desde `::: {.todo}` hasta su `:::`).

Los huecos grises de foto son bloques `::: {.img-ph}`. Para poner una foto real,
se sustituye el bloque por, por ejemplo:

```markdown
![](assets/img/home.jpg){fig-alt="Descripción breve de la foto"}
```

En People, cada persona es un bloque `::: {.person}`. Para añadir a alguien,
se copia un bloque y se cambian los datos; la foto va así:

```markdown
![](assets/img/people/nombre.jpg){fig-alt="Nombre Apellido"}
```

Fotos: JPG. Retratos cuadrados (mínimo 400 × 400 px; se muestran en círculo).

## Ver la web en el ordenador

1. Instalar Quarto: https://quarto.org/docs/get-started/
2. En esta carpeta: `quarto preview`

## Publicar en GitHub Pages (una sola vez)

1. Crear un repositorio en GitHub y subir esta carpeta (sin `_site/`).
2. En el repositorio: Settings > Pages > Source: **GitHub Actions**.
3. Cada vez que se cambie algo en la rama `main` (también editando un `.qmd`
   directamente en la web de GitHub), la web se vuelve a generar y publicar
   en uno o dos minutos.

## Dominio propio

Cuando tengas el dominio:

1. Renombrar `CNAME.example` a `CNAME` y escribir dentro solo el dominio
   (por ejemplo `www.flecolab.org`).
2. En `_quarto.yml`: añadir `- CNAME` en la lista `resources` y cambiar
   `site-url`.
3. En GitHub: Settings > Pages > Custom domain, y en el proveedor del dominio
   crear el registro DNS que indica GitHub (CNAME a `usuario.github.io`).
4. Marcar "Enforce HTTPS" cuando GitHub lo permita.
