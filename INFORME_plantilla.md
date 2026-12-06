# Informe: Despliegue progresivo con Argo Rollouts (Canary y Blue Green)

**Asignatura:** Procesos de Software
**Estudiante:** Daniel Diaz
**Fecha:** 05/12/2026
**Repositorio público:** https://github.com/Ptrickill/argo-rollouts-progresivo

---

## 1. Objetivo

Implementar un mecanismo de despliegue progresivo en Kubernetes con Argo Rollouts, aplicando las
estrategias Canary y Blue Green para liberar una nueva versión sin afectar abruptamente a los
usuarios, con promoción manual y rollback ante una versión defectuosa.

## 2. Marco teórico

- **Argo Rollouts:** controlador de Kubernetes que reemplaza al `Deployment` por el recurso `Rollout`, que añade estrategias de despliegue avanzadas.
- **Canary:** la versión nueva recibe primero una fracción pequeña del tráfico y se aumenta por etapas mientras se valida.
- **Blue Green:** la versión nueva (green) se levanta completa junto a la actual (blue) y el tráfico se cambia de una vez tras aprobarla.
- **Rollback:** volver a la versión estable cuando la nueva presenta fallos (`abort` + `undo`).

Un `Deployment` estándar de Kubernetes solo ofrece *RollingUpdate*: reemplaza los Pods poco a poco,
pero no permite detenerse en un porcentaje concreto, esperar una aprobación ni volver atrás de forma
controlada si la nueva versión falla. Argo Rollouts añade esas capacidades mediante un CRD (`Rollout`)
y un controlador que gestiona los ReplicaSets de cada revisión.

En este ejercicio no se usa *service mesh* ni *ingress*, por lo que el reparto de tráfico en Canary se
logra por proporción de Pods detrás de un mismo Service: con 5 réplicas, cada 20 % equivale a un Pod.
En Blue Green se usan dos Services: `active` (usuarios) y `preview` (pruebas), y Argo Rollouts cambia
el selector del Service `active` al promover.

## 3. Entorno utilizado

| Herramienta | Versión |
|---|---|
| Sistema operativo | Windows 11 Home |
| Docker | 29.9.2 |
| kubectl | v1.36.1 |
| minikube | v1.39.0 (Kubernetes v1.37.0, driver Docker) |
| Argo Rollouts (controlador / plugin) | v1.10.2 / v1.10.2 |

![Captura 1 – Versiones de las herramientas](capturas/01-versiones.png)

![Captura 2 – Repositorio público en GitHub](capturas/02-repo-github.png)

![Captura 3 – Clúster y controlador de Argo Rollouts](capturas/03-argo-rollouts-instalado.png)

![Captura 4 – Plugin kubectl argo rollouts](capturas/04-plugin-version.png)

## 4. Configuración

### 4.1 Versiones de la aplicación

| Versión | Imagen |
|---|---|
| v1 | `argoproj/rollouts-demo:blue` |
| v2 | `argoproj/rollouts-demo:yellow` |
| Defectuosa (simulada) | `argoproj/rollouts-demo:bad-red` |

### 4.2 Rollout Canary (`k8s/canary/rollout.yml`)

- `kind: Rollout` en lugar de `Deployment`, 5 réplicas (cada Pod = 20 % del tráfico).
- Pasos: `setWeight` 20 → 40 → 60 → 80 → 100.
- Pausa indefinida (`pause: {}`) en 20 % y 80 % → promoción manual.
- Pausa de 2 minutos en 40 % y 60 % → tiempo para validar manualmente.
- `maxSurge: 1` y `maxUnavailable: 0` → nunca se reduce la capacidad durante la transición.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: canary-demo
  namespace: rollouts
  labels:
    app: canary-demo
spec:
  replicas: 5
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: canary-demo
  template:
    metadata:
      labels:
        app: canary-demo
    spec:
      containers:
        - name: canary-demo
          image: argoproj/rollouts-demo:yellow   # v1 = blue, v2 = yellow
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 5m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
  strategy:
    canary:
      maxSurge: 1
      maxUnavailable: 0
      steps:
        - setWeight: 20
        - pause: {}
        - setWeight: 40
        - pause:
            duration: 2m
        - setWeight: 60
        - pause:
            duration: 2m
        - setWeight: 80
        - pause: {}
        - setWeight: 100
```

### 4.3 Rollout Blue Green (`k8s/bluegreen/rollout.yml`)

- `activeService: bluegreen-active` (usuarios) y `previewService: bluegreen-preview` (pruebas).
- `autoPromotionEnabled: false` → promoción manual obligatoria.
- `scaleDownDelaySeconds: 60` → la versión anterior se mantiene 60 s tras promover.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: bluegreen-demo
  namespace: rollouts
  labels:
    app: bluegreen-demo
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: bluegreen-demo
  template:
    metadata:
      labels:
        app: bluegreen-demo
    spec:
      containers:
        - name: bluegreen-demo
          image: argoproj/rollouts-demo:yellow   # v1 = blue, v2 = yellow
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 5m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
  strategy:
    blueGreen:
      activeService: bluegreen-active
      previewService: bluegreen-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 60
```

### 4.4 Services

| Service | Tipo | NodePort | Función |
|---|---|---|---|
| `canary-demo` | NodePort | 30081 | reparte el tráfico entre Pods stable y canary |
| `bluegreen-active` | NodePort | 30082 | tráfico de usuarios (versión activa) |
| `bluegreen-preview` | NodePort | 30083 | versión nueva en revisión |

## 5. Estrategia Canary

### 5.1 Despliegue de v1

![Captura 5 – Rollout canary-demo v1](capturas/05-canary-v1.png)

![Captura 6 – Aplicación v1 (azul)](capturas/06-app-v1.png)

![Captura 7 – Dashboard de Argo Rollouts](capturas/07-dashboard.png)

La versión v1 (`blue`) se desplegó con 5 Pods como revisión `stable`. Al ser el primer despliegue,
Argo Rollouts no ejecuta los pasos canary y pasa directamente al 100 % (paso 9/9).

### 5.2 Liberación progresiva de v2

| Paso | Peso v2 | Pods v1 / v2 | Pausa | Acción |
|---|---|---|---|---|
| 1 | 20 % | 4 / 1 | indefinida | promote manual |
| 2 | 40 % | 3 / 2 | 2 min | automático tras la pausa |
| 3 | 60 % | 2 / 3 | 2 min | automático tras la pausa |
| 4 | 80 % | 1 / 4 | indefinida | promote manual |
| 5 | 100 % | 0 / 5 | – | fin |

![Captura 8 – Paso 20 % en pausa](capturas/08-canary-20.png)

![Captura 9 – Aplicación con ~20 % amarillo](capturas/09-app-20.png)

![Captura 10 – Paso 60 % con pausa de 2 minutos](capturas/10-canary-60.png)

![Captura 11 – Aplicación al 60 %](capturas/11-app-60.png)

![Captura 12 – Paso 80 % esperando promoción](capturas/12-canary-80.png)

![Captura 13 – v2 al 100 %, Healthy](capturas/13-canary-100.png)

Al aplicar la imagen `yellow`, el Rollout creó la revisión 2 con un único Pod y se detuvo en el paso
1/9 (20 %). En la aplicación aparecieron cuadros amarillos mezclados con los azules en una proporción
cercana a 1 de cada 5. Tras comprobar que la nueva versión respondía sin errores, se promovió
manualmente. El Rollout avanzó solo por los pasos de 40 % y 60 %, respetando las pausas de 2 minutos,
y en la aplicación el amarillo pasó a ser mayoritario. En el 80 % se detuvo de nuevo esperando la
segunda aprobación. Tras promover, la revisión 2 quedó como `stable` con 5 Pods y la revisión 1
(`blue`) se quedó sin Pods.

### 5.3 Versión defectuosa y rollback

![Captura 14 – Versión defectuosa al 20 % con errores](capturas/14-canary-bad.png)

![Captura 15 – Rollout abortado, tráfico de vuelta a v2](capturas/15-canary-abort.png)

![Captura 16 – Rollout Healthy tras undo](capturas/16-canary-undo.png)

Al publicar la imagen `bad-red`, el Rollout la trató como una nueva revisión canary y se detuvo en el
primer paso (20 %). Por lo tanto, solo 1 de los 5 Pods ejecutaba la versión defectuosa y solo
alrededor del 20 % de las peticiones se vio afectado. El resto siguió siendo atendido por la versión
estable `yellow`.

- `abort` detuvo el despliegue y devolvió todo el tráfico a la versión estable: el Pod defectuoso se
  eliminó y el Rollout quedó en estado *Degraded* (*RolloutAborted*), indicando que la especificación
  todavía apunta a la versión defectuosa.
- `undo` revirtió la especificación del Rollout a la revisión anterior (`yellow`). Como esa versión
  ya era la estable, volvió a *Healthy* sin repetir los pasos canary.

## 6. Estrategia Blue Green

### 6.1 Despliegue de v1

![Captura 17 – bluegreen-demo v1 activo](capturas/17-bg-v1.png)

En el primer despliegue los Services `active` y `preview` apuntan a la misma revisión, por lo que
ambas URLs muestran la versión `blue`.

### 6.2 v2 en preview y promoción manual

![Captura 18 – Rollout en pausa con preview yellow y active blue](capturas/18-bg-preview.png)

![Captura 19 – Preview (amarillo) y active (azul) lado a lado](capturas/19-bg-active-vs-preview.png)

![Captura 20 – Tras promote, active en amarillo](capturas/20-bg-promoted.png)

Al aplicar la imagen `yellow`, Argo Rollouts levantó 3 Pods nuevos asociados solo al Service
`preview` y quedó en pausa (*BlueGreenPause*) por `autoPromotionEnabled: false`. Durante ese tiempo
los usuarios (URL `active`) siguieron viendo azul, mientras la URL `preview` permitía validar la
versión amarilla. Al promover, el Service `active` cambió de una sola vez a la versión `yellow`.
Pasados 60 s (`scaleDownDelaySeconds`), los Pods `blue` se eliminaron.

### 6.3 Versión defectuosa y rollback

![Captura 21 – bad-red solo en preview](capturas/21-bg-bad-preview.png)

![Captura 22 – Rollout Healthy tras abort + undo](capturas/22-bg-rollback.png)

![Captura 23 – (Opcional) Rollback de una versión ya liberada](capturas/23-bg-rollback-liberada.png)

La versión `bad-red` solo se expuso en la URL `preview`, donde aparecieron cuadros rojos y errores.
Los usuarios de la URL `active` no se vieron afectados porque la promoción nunca se realizó. Con
`abort` y `undo`, los Pods defectuosos se eliminaron y el Rollout volvió a *Healthy* con `yellow`
como versión activa.

## 7. Historial en Git

![Captura 24 – Commits de v1 y v2](capturas/24-git-log.png)

El historial refleja cada cambio de versión como un commit: `v1` con la imagen `blue` para ambas
estrategias y un commit `v2` para cada Rollout al cambiar a `yellow`. Así el repositorio es la fuente
de verdad de qué versión debe estar desplegada.

## 8. Comparación Canary vs Blue Green

| Aspecto | Canary | Blue Green |
|---|---|---|
| Exposición de la versión nueva | gradual (20 % → 100 %) | 0 % hasta promover, luego 100 % |
| Recursos extra | mínimos (1 Pod extra) | duplica los Pods durante la transición |
| Usuarios afectados por un fallo | solo el porcentaje del paso actual | ninguno si se detecta en preview |
| Rollback | `abort` + `undo` | `abort` + `undo`, o cambio inmediato al servicio anterior |

Canary es adecuado cuando se quiere validar la versión nueva con tráfico real y limitar el impacto de
un fallo a una fracción de los usuarios, a costa de un despliegue más lento y de que convivan dos
versiones atendiendo usuarios al mismo tiempo. Blue Green permite probar la versión completa antes de
exponerla y hace el cambio (y el rollback) de forma instantánea. A cambio, necesita el doble de
recursos durante la transición, y si un fallo solo aparece con tráfico real, afecta al 100 % de los
usuarios en el momento de promover.

## 9. Conclusiones

- El despliegue progresivo reduce el riesgo de liberar una versión nueva: en ambos casos fue posible
  detectar la versión defectuosa (`bad-red`) y volver a la versión estable sin interrumpir el servicio.
- Canary limitó el impacto del fallo al 20 % de las peticiones, mientras que Blue Green lo aisló por
  completo en el entorno `preview`, sin afectar a los usuarios.
- La promoción manual (`pause: {}` y `autoPromotionEnabled: false`) actúa como una puerta de calidad:
  ninguna versión llega al 100 % de los usuarios sin una aprobación explícita.
- `abort` y `undo` cumplen funciones distintas: `abort` corta el tráfico hacia la versión nueva de
  inmediato, y `undo` alinea la especificación del Rollout con la versión estable.
- Dificultades encontradas:
  - `minikube` no se reconocía tras instalarlo porque las terminales de VS Code conservaban el PATH
    anterior; se resolvió reiniciando VS Code.
  - La instalación de Argo Rollouts con `kubectl apply` falló en los CRD `rollouts` y `analysisruns`
    (`metadata.annotations: Too long`); se resolvió usando `kubectl apply --server-side`.
  - En PowerShell `grep` no existe; se reemplazó por `Select-String`.
  - Con el driver Docker en Windows, `minikube service --url` abre un túnel que debe quedar abierto,
    por lo que se usó una terminal distinta para cada Service.

## 10. Referencias

- Argo Rollouts – Documentación: https://argo-rollouts.readthedocs.io/en/stable/
- Argo Rollouts – Getting Started: https://argo-rollouts.readthedocs.io/en/stable/getting-started/
- Estrategia Canary: https://argo-rollouts.readthedocs.io/en/stable/features/canary/
- Estrategia Blue Green: https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/
- Plugin kubectl: https://argo-rollouts.readthedocs.io/en/stable/features/kubectl-plugin/
