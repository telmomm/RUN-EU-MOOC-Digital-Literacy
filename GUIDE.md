# Cómo completar y publicar el portfolio

Esta guía es para ti: no aparece en la web, aunque sí se ve en el repositorio si es público.

## Completar una tarea

1. Abre el archivo de la tarea, por ejemplo `modules/module-2/task-2-1.md`.
2. Sustituye cada `✏️` por tu respuesta. Puedes añadir o quitar filas y apartados.
3. Cambia el campo `status` de la cabecera: `not-started`, `in-progress` o `done`. Los contadores de la portada y de cada módulo se actualizan solos.

No cambies `title`, `parent`, `module` ni `kind`: de ellos dependen el menú y los contadores.

## Añadir imágenes y documentos

Guárdalos en la carpeta `files/` del módulo y enlázalos desde la tarea:

```markdown
![Descripción de la imagen](files/task-2-1-story.png)
[Certificado](files/task-2-5-badge-1.pdf)
```

Los vídeos, mejor en YouTube (pueden ser «no listados») y enlazados: GitHub rechaza archivos de más de 100 MB.

## Publicar por primera vez

Desde la carpeta del proyecto:

```bash
git init -b main
git add .
git commit -m "Set up portfolio structure"
gh repo create RUN-EU-MOOC-Digital-Literacy --public --source=. --push
```

Después, en GitHub: **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**. En unos minutos la web estará en <https://telmomm.github.io/RUN-EU-MOOC-Digital-Literacy/>.

Si eliges otro nombre para el repositorio, cámbialo también en `_config.yml` (`repository`, `baseurl` y el enlace del menú superior) y en `README.md`.

## Publicar cambios

```bash
git add .
git commit -m "Complete task 2.1"
git push
```

También puedes editar los archivos directamente en la web de GitHub.

## Ver la web en tu ordenador (opcional)

Con Docker abierto, desde la carpeta del proyecto (la primera vez tarda unos minutos):

```bash
docker run --rm -it -p 4000:4000 -v "$PWD":/site -v mooc-gems:/usr/local/bundle -w /site ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Abre <http://localhost:4000/RUN-EU-MOOC-Digital-Literacy/> y pulsa `Ctrl+C` en la terminal para terminar.

## Antes de entregar

1. Comprueba que no queda nada pendiente. Este comando no debe devolver nada (salvo la tarea 2.7, si no la haces):

   ```bash
   grep -rn "✏️" modules final-reflection.md
   ```

2. Comprueba que no publicas datos personales de otras personas, sobre todo en las evidencias del módulo 9.
3. Comprueba que los enlaces a Canva, Scratch, MakeCode y YouTube se abren sin iniciar sesión.
4. Envía la dirección de la web con el [formulario de entrega](https://forms.office.com/e/TnQa30p2Ci).

El curso pide todas las tareas de los módulos 1 a 8, las tres actividades del módulo 9 y las evaluaciones. La 2.7 es opcional, y en la 7.5 se elige una de las tres opciones.
