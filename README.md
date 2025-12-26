# Repo App - Python GitOps Demo

## Contenu
- `src/` : code Python Flask
- `Dockerfile` : image Docker
- `tests/` : tests unitaires
- `tekton/` : Tasks, Pipeline, PipelineRun Tekton
- `requirements.txt` : dépendances Python

## Usage

1. Créer namespace CI/CD:
```bash
kubectl create namespace ci-cd
# repo-app
