# Examen Final Cloud Computing – IaC en AWS

Infraestructura como Código para **CloudComputing Electiva S.A.** usando **AWS CloudFormation** y **GitHub Actions**.

- **Asignatura:** Cloud Computing – Ingeniería de Sistemas, UFPSO
- **Integrantes:** Héctor Alfonso (Integrante 1) · Joseph Mamian (Integrante 2)

## Arquitectura

- **S3:** bucket privado con la aplicación (`app/`) y los logs (`logs/deploy/`, `logs/debug/`).
- **IAM:** política de mínimo privilegio (`s3:GetObject` en `app/*`, `s3:PutObject` en `logs/*`), rol e Instance Profile para EC2.
- **Security Groups:** ALB (HTTP público), EC2 estática (HTTP público) e instancias del ASG (HTTP solo desde el ALB).
- **EC2 estática:** Amazon Linux 2023 con Elastic IP; descarga la app desde S3, la publica con Apache, genera `status.html` y sube sus logs a S3.
- **ALB + ASG:** Application Load Balancer en 2 AZ, Target Group, Launch Template, Auto Scaling Group (mín. 2, máx. 4) y Warm Pool.
- **Automatización:** 2 acciones programadas de incremento y 2 de reducción, y versión 2 del Launch Template aplicada al ASG mediante un Custom Resource (Lambda).

## Estructura del repositorio

```
.github/
└── workflows/
    ├── deploy.yml        # Despliegue de todos los stacks (solo main)
    └── destroy.yml       # Destrucción ordenada (manual, solo main)
app/
└── index.html            # Aplicación web que se empaqueta en app.zip
templates/
├── s3.yml                # Stack 1 – S3 Storage
├── iam.yml               # Stack 2 – IAM Security
├── security.yml          # Stack 3 – Security Groups
├── ec2.yml               # Stack 4 – EC2 estática + Elastic IP
├── alb-asg.yml           # Stack 5 – ALB, Target Group, Launch Template, ASG y Warm Pool
└── automation.yml        # Stack 6 – Acciones programadas y Launch Template v2
README.md
```

## Stacks

| # | Stack | Template | Responsable |
|---|---|---|---|
| 1 | `S3-Hector-Alfonso` | `s3.yml` | Integrante 1 |
| 2 | `IAM-Hector-Alfonso` | `iam.yml` | Integrante 1 |
| 3 | `SecurityGroups-Hector-Alfonso` | `security.yml` | Integrante 1 |
| 4 | `EC2-Hector-Alfonso` | `ec2.yml` | Integrante 2 |
| 5 | `ALB-ASG-Hector-Alfonso` | `alb-asg.yml` | Integrante 2 |
| 6 | `Automation-Hector-Alfonso` | `automation.yml` | Integrante 2 |

Los stacks se comunican mediante **Outputs/Exports** y `Fn::ImportValue` (ej. `Hector-Alfonso-BucketName`, `Hector-Alfonso-ASGName`).

## Workflows

| Workflow | Responsable | Disparador | Qué hace |
|---|---|---|---|
| `deploy.yml` | Integrante 1 | Push a `main` o manual | Crea/actualiza los 6 stacks en orden y publica los Outputs |
| `destroy.yml` | Integrante 2 | Manual, escribiendo `DESTRUIR` | Elimina los 6 stacks en orden inverso y vacía el bucket |

Ambos usan el environment `production`, que solo permite despliegues desde `main` y guarda las credenciales de AWS.

## Estrategia de ramas (GitFlow)

- `main`: rama de producción, la única que despliega en AWS.
- `develop`: rama de integración.
- `feature/*`: una rama por stack o workflow.

Flujo: `feature/*` → PR a `develop` → PR de `develop` a `main` → despliegue automático.

### Reglas de protección (`main` y `develop`)

- Pull Request obligatorio, sin cambios directos.
- Al menos 1 aprobación de otro integrante.
- El autor no puede aprobar su propio PR.
- Se descartan aprobaciones anteriores cuando hay nuevos commits y se exige aprobar el push más reciente.
- Las reglas aplican también a administradores.

## Uso

**Desplegar:** hacer merge a `main` o ejecutar manualmente *Actions → Deploy → Run workflow*.

**Destruir:** *Actions → Destroy → Run workflow* y escribir `DESTRUIR`.

**Verificar:**
- Sitio EC2: `http://<ElasticIP>` y `http://<ElasticIP>/status.html`
- Sitio ALB: `http://<ALBDNSName>` y `http://<ALBDNSName>/status.html` (recargar para ver distintas instancias)
