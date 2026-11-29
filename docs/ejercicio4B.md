# Ejercicio 4B: documentación MkDocs en S3, con Amplify y CloudFront (ultima página)

Subo la documentación del ejercicio 4A y de lo demás a un bucket S3 público y la sirvo desde ese mismo bucket de dos formas: con AWS Amplify (parte A) y con una distribución de CloudFront (parte B).

Los comandos se ejecutan en `nodo-1`, con AWS CLI configurado.

---

## 1. Compilar la documentación

```bash
cd ~/actividad21-4A
source ~/venvs/actividad21-4A/bin/activate
nano mkdocs.yml
```

Añado (o dejo) `site_url` vacío:

```yaml
site_url: ""
```

```bash
mkdocs build --clean
ls site
```

El resultado queda en `site/`, con `index.html` y `404.html`.

📷 Captura 1: compilación y contenido de `site/`.

![1](/images4B/Captura1.png)

---

## 2. Crear el bucket público

Compruebo AWS CLI y defino las variables (si abro otra terminal, las vuelvo a definir):

```bash
aws sts get-caller-identity
BUCKET=iaw-actividad21-4b-marcos-ruben
REGION=us-east-1
ENDPOINT=$BUCKET.s3-website-$REGION.amazonaws.com
```

El nombre va en minúsculas porque S3 no admite mayúsculas.

Creo el bucket, desactivo el bloqueo de acceso público y activo el alojamiento web estático:

```bash
aws s3 mb s3://$BUCKET --region $REGION
aws s3api delete-public-access-block --bucket $BUCKET
aws s3 website s3://$BUCKET --index-document index.html --error-document 404.html
```

Añado la política de lectura pública: (lo hice desde apartado gráfico)

```bash
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaPublica",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/*"
    }
  ]
}

```
---

## 3. Subir la documentación (nos situamos en el repositorio y con este comando, subimos toda la documentación mkdocs.)

`` 
aws s3 sync site/ s3://$BUCKET --delete
aws s3 ls s3://$BUCKET

``
![4](/images4B/Captura2.png)

📷 Captura 5: sitio en el endpoint web de S3.

![5](/images4B/Captura3.png)
---

## 4. Parte A: Amplify desde el bucket

1. **AWS Amplify → Crear aplicación → Implementar sin Git → Siguiente**, en la misma región que el bucket.
2. *Nombre de la aplicación*: `actividad21-4B`.
3. *Nombre de la rama*: `main`.
4. *Método*: **Amazon S3**.
5. Examino S3 y elijo el bucket, **sin prefijo** (los archivos están en la raíz).
6. **Guardar e implementar** y abro `https://main.XXXX.amplifyapp.com`.

Si aparece un error `AccessControlList`, activo las ACL en **S3 → bucket → Permisos → Propiedad de objetos** y repito el paso.

📷 Captura 6: configuración con Amazon S3.

![5](/images4B/Captura4.png)

📷 Captura 7: sitio en Amplify.

![6](/images4B/Captura5.png)

### Política del bucket

```bash
aws s3api get-bucket-policy --bucket $BUCKET --query Policy --output text | python3 -m json.tool
```

Política completa
Qué hace cada regla:

| Regla | Qué hace |
|---|---|
| `LecturaPublica` | La creé yo. Permite a cualquiera (`Principal: *`) leer los objetos (`s3:GetObject`). La usan el endpoint web y CloudFront. |
| Regla de Amplify con `s3:GetObject` | Permite al servicio `amplify.amazonaws.com` leer los archivos. La condición (`SourceAccount`, `SourceArn`) lo limita a mi cuenta y a la rama de mi aplicación. |

📷 Captura 8: política 

![7](/images4B/Politicabucket.png)



---

## 5. Parte B: CloudFront delante del bucket (no realizada por permisos)

Intenté crear la distribución de CloudFront siguiendo los pasos del enunciado, pero
AWS rechazó la creación con este error:

```text
User is not authorized to perform: cloudfront:CreateDistribution
on resource: arn:aws:cloudfront::<ID-CUENTA>:distribution/*
because no identity-based policy allows the cloudfront:CreateDistribution action
```

Ninguna política de mi identidad en el laboratorio permite esa acción, por lo que no
he podido completar esta parte.

