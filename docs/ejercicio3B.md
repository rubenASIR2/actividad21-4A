# Ejercicio 3B: sitio en AWS Amplify sin Git

Publico en AWS Amplify el sitio del ejercicio 3A sin conectar ningún repositorio: primero arrastrando un ZIP en la consola y después con AWS CLI. Amplify no compila nada, publica exactamente lo que subo.

---

## 1. Configurar `_config.yml` y crear el ZIP

```bash
cd ~/actividad21-3A
nano _config.yml
```

Dejo estas dos claves así:

```yaml
url: ""
baseurl: ""
```

`baseurl` va vacío porque el sitio se sirve en la raíz del dominio. `url` va vacío porque todavía no conozco la dirección que asignará Amplify. Este cambio no lo subo a GitHub, para no modificar el sitio de Netlify.

Compilo y comprimo **el contenido** de `_site`:

```bash
Generar la pagina
JEKYLL_ENV=production bundle exec jekyll build
Borrar si existiera sitio.zip
rm -f ~/sitio.zip
comprimir todo lo de site a sitio.zip
(cd _site && zip -r ~/sitio.zip .)
descomprimir sitio.zip y comprobar el contenido de index.html
unzip -l ~/sitio.zip | grep index.html
```

`index.html` debe aparecer sin ninguna carpeta delante: está en la raíz del ZIP. Si `zip` no está instalado: `sudo apt install -y zip unzip`.

Descargo el ZIP a mi equipo (comando ejecutado en mi equipo, en la carpeta de la clave):

```bash
scp -i mi-clave.pem ubuntu@IP_PUBLICA:~/sitio.zip .
```

📷 Captura 1: `_config.yml` configurado.

![1](images3B/Captura1.png)

📷 Captura 2: contenido del ZIP con `index.html` en la raíz.

![2](images3B/Captura2.png)

---

## 2. Crear la aplicación en Amplify

1. En la consola de AWS abro **AWS Amplify → Crear aplicación**.
2. Elijo **Implementar sin Git → Siguiente**.
3. *Nombre de la aplicación*: `actividad21-3B`.
4. *Nombre de la rama*: `staging`. Es el nombre del entorno o versión del sitio, no tiene relación con las ramas de Git.
5. *Método*: **Arrastrar y soltar**.

📷 Captura 3: 

![3](images3B/Captura3.png)
---

## 3. Subir el ZIP

1. Arrastro `sitio.zip` a la zona de carga.
2. Pulso **Guardar e implementar**.
3. Abro la dirección `https://staging.d1dscvy67zscqm.amplifyapp.com/`


![3](images3B/Captura3.1.png.png)

📷 Captura 4: implementación correcta.


![4](images3B/Captura4.png)

📷 Captura 5: sitio funcionando, con la URL visible.


![5](images3B/Captura5.png)

---

## 4. Actualizar el sitio desde la consola

Hago un cambio en el servidor y regenero el ZIP:

```bash
cd ~/actividad21-3A
printf '\n**Aviso:** versión publicada en AWS Amplify.\n' >> about.md
JEKYLL_ENV=production bundle exec jekyll build
rm -f ~/sitio.zip
(cd _site && zip -r ~/sitio.zip .)
```

Descargo de nuevo el ZIP en mi equipo:

```bash
scp -i mi-clave.pem ubuntu@IPPUBLICA:~/sitio.zip .
```

En la aplicación, selecciono la rama `staging`, pulso **Implementar actualizaciones**, arrastro el nuevo `sitio.zip` y guardo.

📷 Captura: nueva implementación en `staging`.


![6](images3B/Captura6.png)

![6](images3B/Captura7.png)

![6](images3B/Captura8.png)

📷 Captura: cambio visible en «Quiénes somos».


![7](images3B/Captura9.png)
---
