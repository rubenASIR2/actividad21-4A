# Ejercicio 4A: sitio de documentación con MkDocs

Sitio `actividad21-4A` con la documentación de los ejercicios 1B, 2B, 3B y 4B, publicado en GitHub Pages y Cloudflare Pages.

---

## 1. Instalar Python, el entorno virtual y MkDocs

En la instancia `nodo-1`:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git
python3 -m venv ~/venvs/actividad21-4A
source ~/venvs/actividad21-4A/bin/activate
pip install "mkdocs-material>=9.7.7,<10"
mkdocs --version
```

Al instalar el tema **Material for MkDocs** se instala también MkDocs.

---

## 2. Crear el sitio

```bash
cd ~
mkdocs new actividad21-4A
cd actividad21-4A
echo "mkdocs-material>=9.7.7,<10" > requirements.txt
echo "site/" > .gitignore
```

---

## 3. Añadir la documentación

Desde mi equipo, copio los documentos, las carpetas de capturas y una imagen para la portada (`portada.png`):

```bash
scp -i mi-clave.pem -r ejercicio1B.md ejercicio2B.md ejercicio3B.md ejercicio4B.md images1B images2B images3B images4B portada.png ubuntu@IP_PUBLICA:~/actividad21-4A/docs/
```

## 4. Configurar `mkdocs.yml`


```bash
cat > mkdocs.yml <<'EOF'
site_name: actividad21-4A
docs_dir: docs
site_dir: site

theme:
  name: mkdocs

nav:
  - Inicio: index.md
  - Ejercicio 1B: ejercicio1B.md
  - Ejercicio 2B: ejercicio2B.md
  - Ejercicio 3B: ejercicio3B.md
  - Ejercicio 4B: ejercicio4B.md

markdown_extensions:
  - admonition
  - tables
  - fenced_code
EOF

source ~/venvs/actividad21-4A/bin/activate
mkdocs build
```


---

## 5. Crear la página de inicio

```bash
cat > docs/index.md <<'EOF'
# Actividad 21

Documentación de los ejercicios 1B, 2B, 3B y 4B, generada con MkDocs.

![Portada](portada.png)

- [Ejercicio 1B](ejercicio1B.md)
- [Ejercicio 2B](ejercicio2B.md)
- [Ejercicio 3B](ejercicio3B.md)
- [Ejercicio 4B](ejercicio4B.md)
EOF
```

---

## 6. Probar en local

```bash
mkdocs serve --livereload -a 0.0.0.0:8000
```

Abro `http://IP_PUBLICA:8000` (puerto 8000 permitido en el grupo de seguridad). Paro con `Ctrl+C`.



---

## 7. Crear el flujo de GitHub Actions

```bash
mkdir -p .github/workflows
cat > .github/workflows/pages.yml <<'EOF'
name: Publicar en GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  publicar:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt
      - run: mkdocs build
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - uses: actions/deploy-pages@v5
EOF
```

---

## 8. Publicar en GitHub Pages

1. Creo en GitHub el repositorio `actividad21-4A`, público y vacío.
2. En **Settings → Pages → Source** elijo **GitHub Actions**.
3. Subo el código:

```bash
git init -b main
git add .
git commit -m 
git remote add origin https://github.com/rubenasir2/actividad21-4A.git
git push -u origin main
```

4. Cuando el flujo termina en verde (pestaña **Actions**), abro `https://rubenasir2.github.io/actividad21-4A/`.

---

## 9. Publicar en Cloudflare Pages

1. **Workers & Pages → Create application → Pages → Import an existing Git repository**.
2. Selecciono `actividad21-4A` y pulso **Begin setup**.
3. Configuro:

| Campo | Valor |
|---|---|
| Project name | `actividad21-4a` |
| Production branch | `main` |
| Build command | `mkdocs build` |
| Build output directory | `site` |

4. Pulso **Save and Deploy** y abro `https://actividad21-4a.pages.dev`.

