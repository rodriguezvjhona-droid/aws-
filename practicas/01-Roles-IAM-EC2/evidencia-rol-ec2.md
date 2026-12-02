# Evidencia – Actividad: Un rol para tu instancia EC2

**Estudiante:** Jonathan Rodriguez Vanegas  
**Región:** us-east-2  
**Servicio:** AWS IAM y Amazon S3  
**Rol:** ec2-lector-s3  
**Bucket:** reportes-jonathan-4821

## 1. Objetivo

Crear un rol IAM con permisos de menor privilegio para permitir que una instancia EC2 pueda leer objetos de un bucket S3 sin almacenar credenciales permanentes.

## 2. Recursos creados

| Recurso | Nombre |
|---|---|
| Bucket S3 | reportes-jonathan-4821 |
| Archivo | reporte.txt |
| Rol IAM | ec2-lector-s3 |
| Política | leer-reportes |
| Perfil de instancia | ec2-lector-s3 |

## 3. Política de confianza

Archivo: `confianza.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## 4. Política de permisos

Archivo: `permisos.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::reportes-jonathan-4821/*"
    }
  ]
}
```

## 5. Evidencias

1. **Captura 1:** – Paso 7: Evidencia del error al intentar crear el rol sin configurar correctamente la política de confianza (Trust Policy).
2. **Captura 2:** – Paso 9: Creación exitosa del rol ec2-lector-s3 y consulta de su ARN mediante AWS CLI.
3. **Captura 3:**  – Paso 13: Consulta y verificación de la política de permisos leer-reportes, comprobando los permisos de lectura sobre los objetos del bucket S3.
4. **Captura 4:** – Paso 16: Verificación de la descripción del rol y sus etiquetas (Tags), incluyendo semana=1 y la descripción correspondiente.
5. **Captura 5:**  – Paso 19: Creación del Instance Profile ec2-lector-s3, asociación del rol y verificación mediante el comando get-instance-profile.
6. **Captura 6:**  – Paso 20: Evidencia del error DeleteConflict al intentar eliminar el rol mientras permanece asociado al Instance Profile. Esto demuestra que AWS requiere retirar primero las dependencias del rol.

## 6. Preguntas de reflexión

### 1. ¿Qué diferencia hay entre la política de confianza y la política de permisos?

La política de confianza establece quién puede asumir el rol, en este caso el servicio EC2. La política de permisos establece qué acciones puede realizar. Si falta la política de confianza, EC2 no puede asumir el rol; si faltan los permisos, el rol no puede realizar las acciones necesarias.

### 2. ¿Por qué es más seguro utilizar un rol en lugar de guardar una llave de acceso?

Porque el rol proporciona credenciales temporales que AWS administra y renueva automáticamente. Así evitamos guardar claves permanentes dentro de la instancia EC2 y reducimos los riesgos de seguridad.

### 3. ¿Con la política leer-reportes se puede listar el bucket o borrar reporte.txt?

No. La política únicamente permite ejecutar `s3:GetObject` para leer objetos. Para listar el contenido se necesitaría `s3:ListBucket` y para borrar archivos se necesitaría `s3:DeleteObject`.

### 4. ¿Qué falta hacer antes de poder borrar el rol?

Primero debemos retirar el rol del perfil de instancia y eliminar el perfil. Después debemos eliminar las políticas asociadas y finalmente borrar el rol.

### 5. Si la instancia necesita subir archivos al bucket, ¿qué cambiarías?

Modificaría `permisos.json` agregando la acción `s3:PutObject` al arreglo de acciones. De esta manera permitiría subir objetos al bucket sin otorgar permisos innecesarios.

## 7. Conclusión

Con esta actividad aprendí a crear roles de IAM, configurar políticas de confianza y permisos, utilizar perfiles de instancia y aplicar el principio de menor privilegio. También comprendí cómo AWS permite que una instancia EC2 acceda a otros servicios utilizando credenciales temporales y de forma segura.

**Nota:** Los recursos se mantienen creados para utilizarlos en la siguiente práctica de EC2.