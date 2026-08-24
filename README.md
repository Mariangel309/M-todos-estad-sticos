# rbook_met_estad

Bookdown del trabajo de Métodos Estadísticos — Dataset California Housing.

## Cómo publicarlo en GitHub Pages (desde cero)

1. **Crea el repositorio en GitHub**
   - Ve a github.com → *New repository*.
   - Nómbralo, por ejemplo, `rbook_met_estad` (puede ser cualquier nombre).
   - Público, sin README/gitignore/license (para no chocar con los archivos que ya tienes).

2. **Sube esta carpeta completa al repositorio**
   - Con GitHub Desktop, o desde terminal:
     ```
     cd rbook_met_estad
     git init
     git add .
     git commit -m "Trabajo de metodos estadisticos: correlacion, feature engineering y EDA"
     git branch -M main
     git remote add origin https://github.com/TU-USUARIO/rbook_met_estad.git
     git push -u origin main
     ```
   - La carpeta `docs/` ya viene generada (el sitio HTML compilado) — no la borres, es la que GitHub va a servir.

3. **Activa GitHub Pages**
   - En el repositorio: *Settings* → *Pages*.
   - En *Build and deployment* → *Source*: `Deploy from a branch`.
   - *Branch*: `main`, carpeta `/docs`. Guarda.
   - En 1-2 minutos tu sitio queda en:
     `https://TU-USUARIO.github.io/rbook_met_estad/`
     (con formato análogo a `https://cdeoroaguado.github.io/rbook_met_estad/`)

4. **Ese es el enlace que entregas al profesor.**

## Si haces cambios y necesitas re-publicar

Cada vez que edites algún `.Rmd`, vuelve a generar el sitio antes de subir:

```r
bookdown::render_book("index.Rmd", "bookdown::gitbook")
```

Esto actualiza la carpeta `docs/`. Luego:

```
git add .
git commit -m "actualizacion"
git push
```

GitHub Pages se actualiza solo, sin pasos adicionales.

## Estructura del proyecto

- `index.Rmd` — portada, carga de datos y configuración del libro.
- `01-analisis-original.Rmd` — análisis univariado, bivariado y ANOVA (ya existente).
- `02-correlacion.Rmd` — **Punto 1**: matriz y mapa de calor de correlación, multicolinealidad.
- `03-feature-engineering.Rmd` — **Punto 2**: creación de `rooms_per_household`, `bedrooms_per_room`, `population_per_household`.
- `04-eda-nuevas-variables.Rmd` — **Punto 3**: EDA univariado/bivariado de las nuevas variables vs `median_house_value`.
- `housing.csv` — dataset.
- `docs/` — sitio HTML ya compilado (lo sirve GitHub Pages).
