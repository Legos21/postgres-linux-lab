# postgres-linux-lab

Laboratorio reproducible de una VM con PostgreSQL 16 sobre Ubuntu 22.04 LTS en GCP, provisionada con Terraform y operada desde Windows con PowerShell. Acceso restringido por SSH y tunel local al puerto 5432.

## Stack

- IaC: Terraform >= 1.5.0 (provider google >= 5.0.0)
- Cloud: GCP
- OS objetivo: Ubuntu 22.04 LTS (sin coste de licencia)
- Servicio: PostgreSQL 16
- Automatizacion local: PowerShell 5.1 (Windows)

## Estructura

​```
.
|-- terraform/      # Codigo IaC (main.tf, versions.tf, providers.tf, outputs.tf, terraform.tfvars.example)
|-- scripts/        # Automatizacion local (vm-menu.ps1, vm-ssh.ps1, vm-start.ps1, vm-stop.ps1, vm-status.ps1)
`-- docs/           # Documentacion (runbooks y codebooks)
​```

## Inicio rapido

1. Clonar el repo.
2. Copiar `terraform/terraform.tfvars.example` a `terraform/terraform.tfvars` y rellenar (incluye `allowed_ssh_cidr = "X.X.X.X/32"` con tu IP publica).
   - Obtener IP publica desde PowerShell:
     `(Invoke-WebRequest -Uri "https://ifconfig.me/ip" -UseBasicParsing).Content`
3. `cd terraform && terraform init && terraform plan && terraform apply`.
4. Usar `scripts/vm-menu.ps1` para operar la VM (SSH, status, start, stop, ver log, salir).
5. Acceso a PostgreSQL via tunel SSH local:
   `gcloud compute ssh <vm-name> --zone europe-southwest1-a -- -L 5432:localhost:5432`
   Conectar el cliente a `localhost:5432`.

> Nota: `terraform.tfvars` esta en `.gitignore` y NO se sube al repositorio. El fichero `terraform.tfvars.example` SI se sube.

## Seguridad de red

- Puerto 22 (SSH) abierto solo al CIDR de `allowed_ssh_cidr`.
- Puerto 5432 (PostgreSQL) NO expuesto a Internet. Acceso unicamente via tunel SSH.
- Etiquetas de red aplicadas para limitar el alcance de las reglas de firewall.

## Coste estimado

VM `e2-small` (2 vCPU compartida, 2 GB RAM) + disco `pd-standard` 20 GB en `europe-southwest1-a` (Madrid):
- Encendida 24/7: aprox. 13-15 EUR/mes.
- Apagada fuera de uso (solo disco persistente, IP efimera liberada): aprox. 1-2 EUR/mes.

Optimizaciones aplicadas:
- Sin IP publica estatica reservada (IP efimera, se libera al apagar).
- Disco `pd-standard` 20 GB (minimo razonable para PostgreSQL 16 + datos de laboratorio).
- Sin licencia de SO de pago (Ubuntu en lugar de RHEL).
- Sin reglas de firewall extra (solo SSH restringido por IP).

## Licencia

Apache-2.0.