# Informe: Despliegue progresivo con Argo Rollouts (Canary y Blue Green)

**Asignatura:** Procesos de Software
**Estudiante:** <Daniel Diaz>
**Fecha:** <05/12/2026>
**Repositorio público:** <Ptrickill>/https://github.com/Ptrickill/argo-rollouts-progresivo.git 

---

## 1. Objetivo

Implementar un mecanismo de despliegue progresivo en Kubernetes con Argo Rollouts, aplicando las
estrategias Canary y Blue Green para liberar una nueva versión sin afectar abruptamente a los
usuarios, con promoción manual y rollback ante una versión defectuosa.

## 2. Marco teórico (breve)

- **Argo Rollouts:** controlador de Kubernetes que reemplaza al `Deployment` por el recurso `Rollout`, que añade estrategias de despliegue avanzadas.
- **Canary:** la versión nueva recibe primero una fracción pequeña del tráfico y se aumenta por etapas mientras se valida.
- **Blue Green:** la versión nueva (green) se levanta completa junto a la actual (blue) y el tráfico se cambia de una vez tras aprobarla.
- **Rollback:** volver a la versión estable cuando la nueva presenta fallos (`abort` + `undo`).

<Amplía con tus palabras.>

## 3. Entorno utilizado

| Herramienta | Versión |
|---|---|
| Sistema operativo | <...> |
| Docker | <...> |
| kubectl | <...> |
| minikube | <...> |
| Argo Rollouts (controlador / plugin) | <...> |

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

```yaml
<pega aquí el contenido de k8s/canary/rollout.yml>
```

### 4.3 Rollout Blue Green (`k8s/bluegreen/rollout.yml`)

- `activeService: bluegreen-active` (usuarios) y `previewService: bluegreen-preview` (pruebas).
- `autoPromotionEnabled: false` → promoción manual obligatoria.
- `scaleDownDelaySeconds: 60` → la versión anterior se mantiene 60 s tras promover.

```yaml
<pega aquí el contenido de k8s/bluegreen/rollout.yml>
```

### 4.4 Services

| Service | Tipo | NodePort | Función |
|---|---|---|---|
| `canary-demo` | NodePort | 30081 | reparte el tráfico entre Pods stable y canary |
| `bluegreen-active` | NodePort | 30082 | tráfico de usuarios (versión activa) |
| `bluegreen-preview` | NodePort | 30083 | versión nueva en revisión |

## 5. Estrategia Canary

### 5.1 Despliegue de v1

![Captura 5 – Rollout canary-demo v1 Healthy](capturas/05-canary-v1.png)

![Captura 6 – Aplicación v1 (azul)](capturas/06-app-v1.png)

![Captura 7 – Dashboard de Argo Rollouts](capturas/07-dashboard.png)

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

![Captura 10 – Paso 40 % con pausa de 2 minutos](capturas/10-canary-40.png)

![Captura 11 – Paso 60 %](capturas/11-canary-60.png)

![Captura 12 – Paso 80 % esperando promoción](capturas/12-canary-80.png)

![Captura 13 – v2 al 100 %, Healthy](capturas/13-canary-100.png)

<Describe lo observado en cada etapa y qué validaste antes de promover.>

### 5.3 Versión defectuosa y rollback

![Captura 14 – bad-red al 20 % con errores](capturas/14-canary-bad.png)

![Captura 15 – Rollout abortado, tráfico de vuelta a v2](capturas/15-canary-abort.png)

![Captura 16 – Rollout Healthy tras undo](capturas/16-canary-undo.png)

<Explica cuántos usuarios se vieron afectados (20 %) y qué hicieron `abort` y `undo`.>

## 6. Estrategia Blue Green

### 6.1 Despliegue de v1

![Captura 17 – bluegreen-demo v1 activo](capturas/17-bg-v1.png)

### 6.2 v2 en preview y promoción manual

![Captura 18 – Rollout en pausa con preview yellow y active blue](capturas/18-bg-preview.png)

![Captura 19 – Active (azul) y preview (amarillo) lado a lado](capturas/19-bg-active-vs-preview.png)

![Captura 20 – Tras promote, active en amarillo](capturas/20-bg-promoted.png)

### 6.3 Versión defectuosa y rollback

![Captura 21 – bad-red solo en preview, active intacto](capturas/21-bg-bad-preview.png)

![Captura 22 – Rollout Healthy tras abort + undo](capturas/22-bg-rollback.png)

![Captura 23 – (Opcional) Rollback de una versión ya liberada](capturas/23-bg-rollback-liberada.png)

## 7. Historial en Git

![Captura 24 – Commits de v1 y v2](capturas/24-git-log.png)

## 8. Comparación Canary vs Blue Green

| Aspecto | Canary | Blue Green |
|---|---|---|
| Exposición de la versión nueva | gradual (20 % → 100 %) | 0 % hasta promover, luego 100 % |
| Recursos extra | mínimos (1 Pod extra) | duplica los Pods durante la transición |
| Usuarios afectados por un fallo | solo el porcentaje del paso actual | ninguno si se detecta en preview |
| Rollback | `abort` + `undo` | `abort` + `undo`, o cambio inmediato al servicio anterior |

<Complementa con tu análisis.>

## 9. Conclusiones

<Tus conclusiones: ventajas del despliegue progresivo, cuándo usar cada estrategia, la importancia
de la promoción manual y del rollback, dificultades encontradas y cómo se resolvieron.>

## 10. Referencias

- Argo Rollouts – Documentación: https://argo-rollouts.readthedocs.io/en/stable/
- Argo Rollouts – Getting Started: https://argo-rollouts.readthedocs.io/en/stable/getting-started/
- Estrategia Canary: https://argo-rollouts.readthedocs.io/en/stable/features/canary/
- Estrategia Blue Green: https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/
- Plugin kubectl: https://argo-rollouts.readthedocs.io/en/stable/features/kubectl-plugin/
