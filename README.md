# Despliegue progresivo con Argo Rollouts (Canary y Blue Green)

Liberación gradual de nuevas versiones de una aplicación en Kubernetes usando **Argo Rollouts**,
con dos estrategias: **Canary** (el tráfico pasa a la versión nueva en saltos de 20 %) y
**Blue Green** (la versión nueva se prueba en paralelo y se libera de golpe tras aprobarla).
Incluye la simulación de una versión defectuosa y su **rollback**.

## Estructura

```
.
├── k8s/
│   ├── namespace.yml              # Namespace "rollouts"
│   ├── canary/
│   │   ├── rollout.yml            # Rollout canary: 5 réplicas, pasos 20/40/60/80/100 con pausas
│   │   └── service.yml            # Service NodePort 30081
│   └── bluegreen/
│       ├── rollout.yml            # Rollout blue-green: activeService/previewService, promoción manual
│       ├── service-active.yml     # Service activo  (NodePort 30082)
│       └── service-preview.yml    # Service preview (NodePort 30083)
├── capturas/                      # evidencias del informe
├── GUIA.md                        # paso a paso con minikube
└── INFORME_plantilla.md
```

## Aplicación y versiones

Se usa la aplicación de demostración oficial de Argo Rollouts (`argoproj/rollouts-demo`), que
muestra en el navegador una cuadrícula con el color de la versión que responde cada petición.
Así se ve en vivo qué porcentaje del tráfico atiende cada versión.

| Versión | Imagen | Uso |
|---|---|---|
| v1 | `argoproj/rollouts-demo:blue` | versión estable inicial |
| v2 | `argoproj/rollouts-demo:yellow` | nueva versión a liberar |
| defectuosa | `argoproj/rollouts-demo:bad-red` | simula un fallo (devuelve errores) para hacer rollback |

## Cómo se cumplen las condiciones

| # | Condición | Dónde |
|---|---|---|
| 1 | Recurso `Rollout` en lugar de `Deployment` | `kind: Rollout` en `k8s/canary/rollout.yml` y `k8s/bluegreen/rollout.yml` |
| 2 | Canary con incrementos de 20 % | `setWeight: 20 → 40 → 60 → 80 → 100` (5 réplicas: 1 Pod = 20 %) |
| 3 | Pausas entre etapas | un paso `pause` después de cada `setWeight` |
| 4 | Duración de pausa para validar | `pause: {duration: 2m}` en 40 % y 60 % |
| 5 | Imágenes diferenciadas v1/v2 | `:blue` (v1) y `:yellow` (v2) |
| 6 | Promoción manual | `pause: {}` (indefinida) en 20 % y 80 % + `autoPromotionEnabled: false` en Blue Green; se avanza con `kubectl argo rollouts promote` |
| 7 | Rollback | `kubectl argo rollouts abort` + `kubectl argo rollouts undo` con la versión `:bad-red` |

## Pasos del Canary

| Paso | Peso v2 | Pods v1 / v2 | Pausa |
|---|---|---|---|
| 1 | 20 % | 4 / 1 | indefinida (promoción manual) |
| 2 | 40 % | 3 / 2 | 2 minutos |
| 3 | 60 % | 2 / 3 | 2 minutos |
| 4 | 80 % | 1 / 4 | indefinida (promoción manual) |
| 5 | 100 % | 0 / 5 | fin |

## Uso rápido

```bash
minikube start --cpus=2 --memory=4096
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/canary/
kubectl argo rollouts get rollout canary-demo -n rollouts --watch

# Nueva versión
kubectl argo rollouts set image canary-demo canary-demo=argoproj/rollouts-demo:yellow -n rollouts
kubectl argo rollouts promote canary-demo -n rollouts

# Rollback
kubectl argo rollouts abort canary-demo -n rollouts
kubectl argo rollouts undo canary-demo -n rollouts
```

La guía completa, con las capturas a tomar, está en `GUIA.md`.

## Autor

<Daniel Diaz> · Procesos de Software
