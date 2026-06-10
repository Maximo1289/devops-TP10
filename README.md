# TP 10 — Kubernetes avanzado: Helm + Ingress

## Estructura del Chart

devops-portfolio/ 
├── Chart.yaml # metadata del chart 
├── values.yaml # valores por defecto 
├── values-dev.yaml # override para desarrollo 
├── values-prod.yaml # override para producción 
└── templates/ 
├── _helpers.tpl # funciones reutilizables 
├── namespace.yaml
├── secret.yaml
├── configmap.yaml
├── postgres.yaml # PVC + Deployment + Service 
├── backend.yaml # Deployment + HPA + Service 
├── frontend.yaml # Deployment + Service 
├── ingress.yaml # Ingress con rutas 
└── NOTES.txt # mensaje post-instalación

## Comandos principales

Ejecutar en bash
# Validar el chart
helmlintdevops-portfolio/

# Ver manifests generados
helmtemplate mi-appdevops-portfolio/ --valuesvalues-dev.yaml

# Instalar
helminstall mi-appdevops-portfolio/ --valuesvalues-dev.yaml

# Actualizar
helmupgrade mi-appdevops-portfolio/ --valuesvalues-dev.yaml

# Rollback
helmrollback mi-app 1

# Desinstalar
helmuninstall mi-app
Ingress: routing por paths
Path	Servicio destino
/	frontend-service :80
/api/*	backend-service :5000
/health	backend-service :5000
Multi-entorno
helminstall mi-appdevops-portfolio/ --valuesvalues-dev.yaml   # dev
helminstall mi-appdevops-portfolio/ --valuesvalues-prod.yaml  # prod
