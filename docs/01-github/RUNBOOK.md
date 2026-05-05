---
doc_id: 01-github-runbook
project: postgres-linux-lab
phase: 01-github
type: runbook
version: 1.0.0
depends_on: []
compatible_with: [01-github-codebook]
optional: false
transversal: false
last_updated: 2026-05-05
os_target: Windows 11 + PowerShell 5.1
encoding: UTF-8 sin acentos
cost_constraint: ninguna
---

# Fase 01 - GitHub :: RUNBOOK

## 1. TL;DR

- Repositorio publico en GitHub con estructura `terraform/`, `scripts/`, `docs/`.
- `.gitignore` estricto: `terraform.tfvars` NO se sube; `terraform.tfvars.example` SI.
- Verificacion recurrente con `git status` y `git log --oneline -5` antes y despues de cada cambio.
- Correccion de errores con `git reset HEAD <archivo>` y `git restore <archivo>`.
- Commits atomicos con mensajes en imperativo y prefijo de area (`feat(terraform):`, `docs(readme):`, etc.).

## 2. Contexto

GitHub actua como unica fuente de verdad del proyecto. En un lab IaC esto es critico porque:

- El estado del codigo en disco puede divergir del que se aplica en la nube.
- Los archivos `.tfvars` contienen variables sensibles (IPs, project IDs) que no deben publicarse.
- El historial de commits documenta por que se tomaron decisiones (zona, tipo de maquina, tamano de disco).

Decisiones de diseno tomadas en este proyecto:

- Repo publico (no contiene secretos gracias al `.gitignore`).
- Carpetas planas: `terraform/`, `scripts/`, `docs/`. Sin sub-anidamiento innecesario.
- Convencion de mensajes tipo Conventional Commits ligero.

## 3. Procedimientos

### 3.1 Crear el repositorio

1. Crear repo vacio en GitHub (sin README, sin `.gitignore` automatico: lo controlamos nosotros).
2. Clonar en local:
   ```powershell
   cd C:\Users\usuario\Proyectos\
   git clone https://github.com/<usuario>/postgres-linux-lab.git
   cd postgres-linux-lab
   ```
3. Crear estructura minima:
   ```powershell
   New-Item -ItemType Directory terraform, scripts, docs | Out-Null
   New-Item -ItemType File README.md, .gitignore | Out-Null
   ```

### 3.2 Configurar `.gitignore` antes del primer commit

Pegar la plantilla del `CODEBOOK.md` (seccion "gitignore Terraform + PowerShell"). Imprescindible hacerlo antes de anadir cualquier `.tfvars` o credencial, para evitar arrastrar secretos al historial.

### 3.3 Primer commit

```powershell
git add .gitignore README.md
git commit -m "chore: bootstrap repo structure"
git push origin main
```

### 3.4 Workflow diario

Antes de tocar nada:
```powershell
git status
git log --oneline -5
```

Tras cambios:
```powershell
git status
git diff
git add <archivos-concretos>      # nunca 'git add .' a ciegas
git commit -m "feat(terraform): add google_compute_instance"
git push
```

### 3.5 Manejo de `terraform.tfvars`

Regla absoluta:

- `terraform/terraform.tfvars` -> variables reales (IP, project ID) -> JAMAS al repo.
- `terraform/terraform.tfvars.example` -> mismas claves con placeholders -> SI al repo.

Verificacion de placeholders:
```powershell
Get-Content .\terraform\terraform.tfvars.example -Encoding UTF8
```

Debe contener lineas tipo `allowed_ssh_cidr = "X.X.X.X/32"`.

### 3.6 Recuperacion ante errores

| Caso | Comando |
|---|---|
| Anadi un archivo por error a staging | `git reset HEAD <archivo>` |
| Quiero descartar cambios locales en un archivo | `git restore <archivo>` |
| Borre un archivo por error y aun no commitee | `git restore <archivo>` |
| Commitee `terraform.tfvars` | Ver Troubleshooting 5.1 (URGENTE) |

## 4. Verificacion

Checklist tras cada sesion de trabajo:

- [ ] `git status` muestra `working tree clean` o solo cambios intencionados.
- [ ] `git log --oneline -5` refleja los ultimos commits esperados.
- [ ] No hay archivos `terraform.tfvars`, `*.tfstate`, `*.json` (claves) en `git status`.
- [ ] El push a `origin/main` ha tenido exito (sin rechazos).
- [ ] El README refleja el estado actual del proyecto.

## 5. Troubleshooting

### 5.1 Subi `terraform.tfvars` por error

Accion inmediata:
1. Rotar cualquier credencial que estuviera dentro.
2. Eliminar del historial con `git filter-repo` (o `git filter-branch` si no esta disponible).
3. `git push --force` tras coordinar con cualquier colaborador.
4. Anadir la regla al `.gitignore` y hacer commit nuevo.

### 5.2 `git status` muestra archivos `deleted:` que no he tocado

Suele ocurrir tras renombrar carpetas o tras el primer commit cuando habia placeholders `.gitkeep`. Verificar con `git diff` y, si es intencionado, hacer `git add -A` y commit explicativo.

### 5.3 `git push` rechazado por divergencia

```powershell
git pull --rebase
git push
```

Si hay conflictos, resolver archivo por archivo y `git rebase --continue`.

### 5.4 Caracteres extranos al hacer `git diff` en archivos `.ps1`

Causa: encoding inconsistente entre editor y consola. Solucion en el `CODEBOOK` de la fase 05 (configurar consola UTF-8 permanente y editor con UTF-8 sin BOM).

## 6. Aplicable a otros proyectos

Este runbook es reutilizable en cualquier proyecto IaC (Terraform, Pulumi, CloudFormation) cambiando solo:

- Nombre del proyecto y URL del repo.
- Patrones especificos del `.gitignore` segun herramienta (Ansible, Kubernetes, Docker...).
- Estructura de carpetas segun stack (p. ej. `helm/`, `manifests/`, `playbooks/`).

Lo que siempre se mantiene:

- La regla de "archivo real fuera del repo, archivo `.example` dentro".
- El workflow `status -> diff -> add -> commit -> push`.
- La verificacion con `log --oneline -5` antes de iniciar trabajo.
- La separacion entre codigo (`terraform/`, `scripts/`) y documentacion (`docs/`).

## 7. Referencias

- Git Pro Book: https://git-scm.com/book
- Conventional Commits: https://www.conventionalcommits.org
- GitHub gitignore templates: https://github.com/github/gitignore
- Documento hermano: `01-github/CODEBOOK.md` (plantillas y snippets)

## 8. Changelog

- v1.0.0 (2026-05-05): Version inicial adaptada de `mongodb-rhel9-lab` v1.0.1. Cambios: URL de clonado y metadata `project` ajustados al nuevo repo.