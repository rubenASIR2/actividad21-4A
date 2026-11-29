# Ejercicio 2B: Blog Lagrange con AWS Amplify y GitHub (CI/CD)

**Alumno:** Rubén Marcos Cuadrado Ugbomah
**Repositorio:** `actividad21-2A` (rama `main`)
**URL en Amplify:** `https://main.d1frtlplqiypo5.amplifyapp.com/`

## Objetivo

Conectar el repositorio del ejercicio 2A a AWS Amplify para que cada `git push`
compile el sitio en la nube y lo publique con HTTPS.

## 1. Preparar el repositorio

### 1.1 `baseurl` vacío

En Amplify el sitio está en la raíz del dominio, no en `/actividad21-2A`.
Como Lagrange construye las rutas con `site.github.url`, creo un fichero
`_config.aws.yml` que sobrescribe esos valores sin tocar el `_config.yml` de GitHub Pages:

```yaml
baseurl: ""
url: "https://main.d1frtlplqiypo5.amplifyapp.com/"
github:
  url: "https://main.d1frtlplqiypo5.amplifyapp.com/"
```

La `url` real se completa en el paso 3, cuando Amplify da el dominio.

### 1.2 Añadir `vendor/` a `exclude`

En `_config.yml`:

```yaml
exclude:
  - vendor/
```

Evita que Jekyll procese las gemas instaladas durante el build.

### 1.3 Crear `amplify.yml` en la raíz

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - ruby -v
        - gem install bundler
        - bundle config set path 'vendor/bundle'
        - bundle install
    build:
      commands:
        - JEKYLL_ENV=production bundle exec jekyll build
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
  cache:
    paths:
      - 'vendor/**/*'
```

- `preBuild`: instala Bundler y las gemas en `vendor/bundle`.
- `build`: compila con las dos configuraciones (la segunda sobrescribe a la primera).
- `artifacts`: Amplify publica el contenido de `_site`.
- `cache`: reutiliza las gemas entre builds.


### 1.4 Subir los cambios

```bash
git add .
git commit -m "Preparar despliegue en Amplify"
git push
```

📷 Captura 1: `_config.aws.yml`, `exclude` y `amplify.yml` en el repositorio.
![1](images2B/Captura1.png)

## 2. Crear la app en Amplify

1. **AWS Amplify → Crear aplicación → GitHub** y autorizar el acceso.
2. Elegir el repositorio `actividad21-2A` y la rama `main`.
3. Comprobar que Amplify ha detectado `amplify.yml` y que el directorio de salida es `_site`.
4. **Guardar e implementar**.

📷 Captura 3: configuración de build con `amplify.yml` y `_site`.

![3](images2B/Captura3.png)

atención si hay algun error como que no se detecto el gemfile lock (lo volvemos a subir)

bundle lock --add-platform x86_64-linux
git add Gemfile.lock
git commit -m "Añadir plataforma linux"
git push

 
## 3. Seguir el despliegue

En el panel de la app se ven las fases:
 
 ![3.1](images2B/Captura5.png)

## 4. Abrir el sitio y actualizar la URL

1. Abrir `https://main.d1frtlplqiypo5.amplifyapp.com/` (HTTPS incluido).
2. Poner esa URL en `_config.aws.yml` (`url` y `github.url`).
3. Hacer push:

```bash
git add .
git commit -m "Actualizar url de Amplify"
git push
```

4. Comprobar en Amplify que se lanza un build nuevo **sin intervención manual**.

📷 Captura : sitio abierto con HTTPS.
![6](images2B/PaginaHTTPSabierta.png)


📷 Captura : build lanzado automáticamente tras el push.
![7](images2B/Compliacionautomatica.png)


## 5. Comprobaciones

- [ X ] Portada con estilos.
- [ X ] Páginas "Sobre mí" y "Servidores y contenedores".
- [ X ] Un post con imagen.

📷 Capturas 7 a 9: las tres comprobaciones.

![10](images2B/Portada.png)



![10](images2B/sobremi.png)




![10](images2B/Servidorescontenedores.png)




![10](images2B/paginaconimagen.png)

## 6. Conclusiones

- Amplify funciona como GitHub Pages o Netlify: cada `git push` lanza un build y publica.
- A diferencia del 2A, aquí **compila la nube**, no mi equipo.
- En Amplify `baseurl` va vacío; en GitHub Pages es `/actividad21-2A`.
- Amplify sirve el sitio con HTTPS y CDN sin configurar nada más.
