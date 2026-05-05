---
doc_id: 01-github-codebook
project: postgres-linux-lab
phase: 01-github
type: codebook
version: 1.0.0
depends_on: []
compatible_with: [01-github-runbook]
optional: false
transversal: false
last_updated: 2026-05-05
os_target: Windows 11 + PowerShell 5.1
encoding: UTF-8 sin acentos
cost_constraint: ninguna
---

# Fase 01 - GitHub :: CODEBOOK

## 1. TL;DR

- Plantilla `.gitignore` para Terraform + PowerShell + Windows + editores comunes.
- Plantilla `README.md` minima para proyectos IaC.
- Plantilla `terraform.tfvars.example` con placeholders seguros.
- Comandos Git esenciales agrupados por tarea.
- Estructura de carpetas estandar reutilizable.

## 2. Contexto

Snippets listos para pegar. Cada bloque es autocontenido y comentado. Pensado para abrir, copiar y adaptar minimamente al nuevo proyecto.

## 3. Cuerpo

### 3.1 Plantilla `.gitignore`

```gitignore
# === Terraform ===
*.tfstate
*.tfstate.*
*.tfstate.backup
.terraform/
.terraform.lock.hcl
crash.log
crash.*.log

# Variables sensibles - NUNCA al repo
*.tfvars
*.tfvars.json
!*.tfvars.example

# Plan files
*.tfplan
*.tfplan.*

# === Credenciales en general ===
*.pem
*.key
*-key.json
service-account*.json
credentials*.json

# === PowerShell / Windows ===
*.log
logs/
Thumbs.db
desktop.ini
$RECYCLE.BIN/

# === Editores ===
.vscode/
.idea/
*.swp
*.swo
.DS_Store

# === Builds y temporales ===
*.tmp
*.bak
*~
```

### 3.2 Plantilla `README.md`

```markdown
# <NOMBRE-PROYECTO>

Breve descripcion (1-2 lineas) de que hace y para que.

## Stack

- IaC: Terraform >= 1.5.0
- Cloud: <GCP | AWS | Azure>
- OS objetivo: <RHEL 9 | Ubuntu 22.04 | ...>
- Servicio: <MongoDB 7.0 | PostgreSQL 16 | ...>
- Automatizacion local: PowerShell 5.1 (Windows)

## Estructura

\`\`\`
.
|-- terraform/      # Codigo IaC
|-- scripts/        # Automatizacion local (PowerShell)
\`-- docs/          # Documentacion (runbooks y codebooks)
\`\`\`

## Inicio rapido

1. Clonar el repo.
2. Copiar `terraform/terraform.tfvars.example` a `terraform/terraform.tfvars` y rellenar.
3. `cd terraform && terraform init && terraform plan && terraform apply`.
4. Usar `scripts/vm-menu.ps1` para operar la VM.

## Coste estimado

VM <tipo> + disco <GB> en zona <region> = aprox. <X> EUR/mes si se mantiene encendida 24/7.
Apagada cuando no se usa: ~<Y> EUR/mes.

## Licencia

MIT (o la que aplique).
```

### 3.3 Plantilla `terraform.tfvars.example`

```hcl
# Copia este archivo como terraform.tfvars y rellena los valores reales.
# terraform.tfvars NO se sube al repositorio (esta en .gitignore).
# Este archivo (.example) SI se sube.

project_id       = "postgres-linux-lab"
region           = "europe-southwest1"
zone             = "europe-southwest1-a"

vm_name          = "postgres-ubuntu-vm"
machine_type     = "e2-small"
disk_size_gb     = 20

# CIDR de tu IP publica con mascara /32. Obtener con:
#   (Invoke-WebRequest -Uri "https://ifconfig.me/ip" -UseBasicParsing).Content
allowed_ssh_cidr = "X.X.X.X/32"

# Tags de red (firewall rules las consumen)
network_tags     = ["postgres", "ssh-restricted"]
```

### 3.4 Comandos Git esenciales

```powershell
# --- Estado e historial ---
git status
git log --oneline -5
git log --oneline --graph --all -10
git diff
git diff --staged

# --- Staging y commit ---
git add <archivo>
git add -p                              # interactivo, recomendado
git commit -m "feat(area): descripcion"
git commit --amend                      # corregir ultimo commit (solo si no se ha hecho push)

# --- Push y pull ---
git push
git push -u origin main                 # primer push de una rama
git pull --rebase                       # actualizar evitando merges innecesarios

# --- Deshacer ---
git reset HEAD <archivo>                # quitar de staging, mantener cambios
git restore <archivo>                   # descartar cambios en working tree
git restore --staged <archivo>          # equivalente moderno a reset HEAD
git revert <commit-sha>                 # crea commit que revierte otro

# --- Ramas ---
git branch
git checkout -b feature/<nombre>
git checkout main
git merge feature/<nombre>

# --- Tags (versionado) ---
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

### 3.5 Estructura de carpetas estandar

```
<proyecto>/
|-- .gitignore
|-- README.md
|-- terraform/
|   |-- versions.tf
|   |-- providers.tf
|   |-- main.tf
|   |-- variables.tf
|   |-- outputs.tf
|   |-- terraform.tfvars            # gitignored
|   `-- terraform.tfvars.example    # versionado
|-- scripts/
|   |-- vm-menu.ps1
|   |-- vm-start.ps1
|   |-- vm-stop.ps1
|   |-- vm-status.ps1
|   `-- vm-ssh.ps1
`-- docs/
    |-- 01-github/
    |   |-- RUNBOOK.md
    |   `-- CODEBOOK.md
    |-- 02-gcp/
    |-- 03-antigravity/
    |-- 04-terraform/
    `-- 05-powershell-scripts/
```

### 3.6 Convencion de mensajes de commit

Formato:
```
<tipo>(<area>): <descripcion en imperativo>
```

Tipos: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`.
Areas tipicas: `terraform`, `scripts`, `docs`, `readme`, `gitignore`.

Ejemplos representativos:
```
chore: bootstrap repo structure
feat(terraform): add google_compute_instance for Ubuntu 22.04
docs(readme): add cost estimation section
fix(scripts): remove emojis from vm-status.ps1 to fix UTF-8 issues
```

## 4. Verificacion

Tras pegar las plantillas en un proyecto nuevo:

- [ ] `.gitignore` cubre todos los patrones del stack actual.
- [ ] `README.md` tiene rellenos los placeholders `<...>`.
- [ ] `terraform.tfvars.example` no contiene valores reales.
- [ ] `git status` no lista ningun archivo sensible.

## 5. Troubleshooting

### 5.1 La plantilla `.gitignore` no ignora un archivo ya anadido

`.gitignore` solo afecta a archivos no rastreados. Si ya esta en el indice:
```powershell
git rm --cached <archivo>
git commit -m "chore: stop tracking <archivo>"
```

### 5.2 Quiero auditar que se subiria antes de hacer push

```powershell
git diff --stat origin/main..HEAD
git log origin/main..HEAD --oneline
```

## 6. Aplicable a otros proyectos

Reutilizacion directa:

- `.gitignore`: usable tal cual en cualquier proyecto Terraform en Windows. Para otros stacks, anadir secciones (ej. `node_modules/`, `__pycache__/`, `target/`).
- `README.md`: cambiar campos del bloque "Stack" y "Estructura".
- `terraform.tfvars.example`: cambiar variables segun recursos del nuevo proyecto.
- Comandos Git y convencion de commits: validos para cualquier proyecto.
- Estructura de carpetas: valida para cualquier proyecto IaC; sustituir `terraform/` por la herramienta correspondiente (`pulumi/`, `cdk/`, etc.) si aplica.

## 7. Referencias

- Plantillas oficiales de gitignore: https://github.com/github/gitignore
- Terraform .gitignore recomendado: https://github.com/github/gitignore/blob/main/Terraform.gitignore
- Documento hermano: `01-github/RUNBOOK.md` (procedimientos)

## 8. Changelog

- v1.0.0 (2026-05-05): Version inicial adaptada de `mongodb-rhel9-lab` v1.0.1. Cambios: `project_id`, `vm_name`, `network_tags` y ejemplo de commit ajustados al stack PostgreSQL 16 / Ubuntu 22.04.