# 🛠️ Prácticas AWS — Roles IAM y EC2

Documentación y evidencias de las prácticas complementarias de **Amazon Web Services (AWS)** enfocadas en **IAM Roles**, **Amazon S3** y **Amazon EC2**.

---

## 👨‍💻 Información general

| Información | Detalle |
|---|---|
| Estudiante | Jonathan Rodriguez Vanegas |
| Región de trabajo | `us-east-2` |
| Servicios | AWS IAM, Amazon S3, Amazon EC2 |
| Herramienta | AWS CLI v2 |

---

## 🗂️ Estructura de la carpeta

```text
practicas/
├── README.md
├── 01-Roles-IAM-EC2/
│   ├── evidencia-rol-ec2.md
│   ├── confianza.json
│   ├── permisos.json
│   ├── reporte.txt
│   └── evidencias/
│       ├── leer-reportes.png
│       ├── paso7.png
│       ├── paso9.png
│       ├── punto13.png
│       ├── paso16.png
│       ├── paso19.png
│       └── paso20.png
└── 02-Instancia-EC2/
    ├── clave-jonathan.pem    (ignorado por .gitignore)
    └── evidencias/
        └── paso12.png
```

---

## 📚 Detalle de las prácticas

### 1. [01-Roles-IAM-EC2](./01-Roles-IAM-EC2/) — Un rol para tu instancia EC2

**Objetivo:** crear un rol IAM con permisos de menor privilegio para que una instancia EC2 pueda leer objetos de un bucket S3 sin almacenar credenciales permanentes.

**Documentación completa:** [evidencia-rol-ec2.md](./01-Roles-IAM-EC2/evidencia-rol-ec2.md)

**Recursos y archivos:**

| Elemento | Detalle |
|---|---|
| Bucket S3 | `reportes-jonathan-4821` |
| Archivo de prueba | [reporte.txt](./01-Roles-IAM-EC2/reporte.txt) |
| Rol IAM / Instance Profile | `ec2-lector-s3` |
| Política de confianza | [confianza.json](./01-Roles-IAM-EC2/confianza.json) (`ec2.amazonaws.com` con `sts:AssumeRole`) |
| Política de permisos (`leer-reportes`) | [permisos.json](./01-Roles-IAM-EC2/permisos.json) (`s3:GetObject` sobre `reportes-jonathan-4821/*`) |

**Evidencias incluidas (`evidencias/`):**

- `paso7.png` — Error al intentar crear el rol sin configurar correctamente la política de confianza.
- `paso9.png` — Creación exitosa del rol `ec2-lector-s3` y consulta de su ARN.
- `punto13.png` / `leer-reportes.png` — Verificación de la política de permisos `leer-reportes`.
- `paso16.png` — Descripción del rol y sus etiquetas (`Tags`).
- `paso19.png` — Creación del Instance Profile `ec2-lector-s3` y asociación del rol.
- `paso20.png` — Error `DeleteConflict` al intentar eliminar el rol mientras sigue asociado al Instance Profile.

---

### 2. [02-Instancia-EC2](./02-Instancia-EC2/) — Práctica con instancia EC2

**Objetivo:** utilizar los recursos preparados en la práctica anterior junto con una instancia EC2.

**Archivos incluidos:**

- `clave-jonathan.pem` — Llave privada SSH (protegida e ignorada en Git mediante `*.pem` en el `.gitignore` de la raíz).
- `evidencias/paso12.png` — Captura de evidencia de la práctica.

> **Estado:** evidencias iniciales guardadas; documentación detallada pendiente de redactar.

---

## 🔐 Seguridad

- Las llaves privadas (`*.pem`, `*.key`) y credenciales de AWS están excluidas del control de versiones en el archivo [.gitignore](../.gitignore) de la raíz.
- No subir llaves privadas ni credenciales reales al repositorio.
