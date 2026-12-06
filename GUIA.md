# Guía paso a paso: Argo Rollouts (Canary y Blue Green) en minikube

Ejecuta los comandos en orden. Cada **📸 CAPTURA N** muestra el resultado obtenido; las imágenes
están en `capturas/` y se usan también en `INFORME_plantilla.md`.

> Comandos probados en Windows 11 con PowerShell. Donde Linux/macOS cambia, se indica.
> Todos los recursos de la app están en el namespace `rollouts`.

---

## 0. Requisitos

Instala **Docker Desktop**, **kubectl**, **minikube** y **git**.

```powershell
docker --version
kubectl version --client
minikube version
git --version
```

> Si `minikube` no se reconoce justo después de instalarlo, cierra y vuelve a abrir VS Code
> (las terminales heredan el PATH antiguo).

📸 **CAPTURA 1** – Versiones de las herramientas.

![Captura 1 – Versiones de las herramientas](capturas/01-versiones.png)

---

## 1. Subir el repositorio a GitHub (público)

1. En GitHub: **New repository** → nombre `argo-rollouts-progresivo` → **Public** → *Create*.
2. Desde esta carpeta:

```powershell
git init
git add .
git commit -m "v1: Rollouts canary y blue-green con imagen blue"
git branch -M main
git remote add origin https://github.com/Ptrickill/argo-rollouts-progresivo.git
git push -u origin main
```

📸 **CAPTURA 2** – Repositorio en GitHub (Public) con la carpeta `k8s/`.

![Captura 2 – Repositorio público en GitHub](capturas/02-repo-github.png)

---

## 2. Crear el clúster e instalar Argo Rollouts

```powershell
minikube start --cpus=2 --memory=4096
kubectl get nodes

kubectl create namespace argo-rollouts
kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
kubectl wait --for=condition=available deployment --all -n argo-rollouts --timeout=300s
kubectl get pods -n argo-rollouts
kubectl get crd | Select-String argoproj
```

> `--server-side` es necesario: sin él, los CRD `rollouts` y `analysisruns` fallan con
> `metadata.annotations: Too long`. En Linux/macOS usa `kubectl get crd | grep argoproj`.

📸 **CAPTURA 3** – Nodo `Ready`, Pod `argo-rollouts-...` en `Running` y el CRD `rollouts.argoproj.io`.

![Captura 3 – Clúster y controlador de Argo Rollouts](capturas/03-argo-rollouts-instalado.png)

---

## 3. Instalar el plugin `kubectl argo rollouts`

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-windows-amd64 -OutFile kubectl-argo-rollouts.exe
# Mueve kubectl-argo-rollouts.exe a una carpeta que esté en el PATH (por ejemplo, donde está kubectl.exe)
```

**Linux:**
```bash
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```

**macOS:**
```bash
brew install argoproj/tap/kubectl-argo-rollouts
```

Comprueba:
```powershell
kubectl argo rollouts version
```

📸 **CAPTURA 4** – Salida de `kubectl argo rollouts version`.

![Captura 4 – Plugin kubectl argo rollouts](capturas/04-plugin-version.png)

---

## 4. Abrir el dashboard de Argo Rollouts

En una terminal aparte (déjala abierta):

```powershell
kubectl argo rollouts dashboard -n rollouts
```

Abre **http://localhost:3100**. (Si no ves nada, elige el namespace `rollouts` arriba a la derecha.)
Lo usarás para las capturas durante todo el ejercicio.

---

# PARTE A: Estrategia CANARY

## 5. Desplegar la versión v1 (blue)

```powershell
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/canary/
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Debe quedar `Status: ✔ Healthy`, 5 Pods y la imagen `argoproj/rollouts-demo:blue` marcada como `stable`.

📸 **CAPTURA 5** – Rollout `canary-demo` con v1 (blue) como `stable` y 5 Pods.

![Captura 5 – Rollout canary-demo v1](capturas/05-canary-v1.png)

Abre la aplicación (deja esta terminal abierta en Windows/macOS):

```powershell
minikube service canary-demo -n rollouts --url
```

Abre la URL en el navegador: la cuadrícula se llena de cuadros **azules**.
> No uses `kubectl port-forward` para esta app: se conecta a un solo Pod y no verías el reparto de tráfico.

📸 **CAPTURA 6** – La aplicación en el navegador, toda azul (v1).

![Captura 6 – Aplicación v1 (azul)](capturas/06-app-v1.png)

📸 **CAPTURA 7** – El dashboard mostrando el Rollout `canary-demo` y sus pasos.

![Captura 7 – Dashboard de Argo Rollouts](capturas/07-dashboard.png)

---

## 6. Liberar la versión v2 (yellow) de forma progresiva

En una terminal nueva, deja observando el Rollout:

```powershell
kubectl argo rollouts get rollout canary-demo -n rollouts --watch
```

Edita `k8s/canary/rollout.yml` y cambia la imagen:

```yaml
          image: argoproj/rollouts-demo:yellow
```

Súbelo a Git y aplícalo:

```powershell
git add k8s/canary/rollout.yml
git commit -m "v2: canary con imagen yellow"
git push
kubectl apply -f k8s/canary/rollout.yml
```

### Paso 1: 20 % + pausa indefinida

El Rollout crea 1 Pod v2 (yellow) y deja 4 de v1: `Status: ॥ Paused`, `Step: 1/9`, `SetWeight: 20`.
En el navegador, aproximadamente 1 de cada 5 cuadros es amarillo.

📸 **CAPTURA 8** – Rollout en *Paused*, paso 1/9, peso 20 % (1 Pod canary y 4 stable).

![Captura 8 – Paso 20 % en pausa](capturas/08-canary-20.png)

📸 **CAPTURA 9** – La aplicación con ~20 % de cuadros amarillos.

![Captura 9 – Aplicación con ~20 % amarillo](capturas/09-app-20.png)

Valida la versión y **promueve manualmente**:

```powershell
kubectl argo rollouts promote canary-demo -n rollouts
```

(O botón **PROMOTE** en el dashboard.)

### Pasos 2 y 3: 40 % y 60 % con pausa de 2 minutos

El Rollout sube a 40 % y espera 2 minutos solo; luego sube a 60 % y espera otros 2 minutos.
Durante la pausa, `get rollout` muestra el tiempo restante.

📸 **CAPTURA 10** – Paso 60 % (5/9) durante la pausa de 2 minutos (3 Pods canary / 2 stable).

![Captura 10 – Paso 60 % con pausa de 2 minutos](capturas/10-canary-60.png)

📸 **CAPTURA 11** – Paso 60 %: la aplicación con más amarillo que azul.

![Captura 11 – Aplicación al 60 %](capturas/11-app-60.png)

> Si encuentras un problema durante esos 2 minutos, puedes hacer `abort` (ver paso 7). Si quieres
> saltarte la espera, `promote` avanza al siguiente paso.

### Paso 4: 80 % + pausa indefinida (segunda aprobación)

📸 **CAPTURA 12** – Paso 80 % en *Paused* esperando promoción (4 Pods canary / 1 stable).

![Captura 12 – Paso 80 % esperando promoción](capturas/12-canary-80.png)

```powershell
kubectl argo rollouts promote canary-demo -n rollouts
```

### Paso 5: 100 %

📸 **CAPTURA 13** – Rollout `✔ Healthy` con `yellow` como `stable` y la aplicación toda amarilla.

![Captura 13 – v2 al 100 %, Healthy](capturas/13-canary-100.png)

---

## 7. Simular una versión defectuosa y hacer ROLLBACK (Canary)

Simula que alguien publica una versión con errores:

```powershell
kubectl argo rollouts set image canary-demo canary-demo=argoproj/rollouts-demo:bad-red -n rollouts
```

El Rollout se detiene en 20 %. En el navegador aparecen cuadros rojos y otros con borde de error
(la versión `bad-red` devuelve errores HTTP 500). Solo 1 de 5 Pods (20 % de usuarios) está afectado.

📸 **CAPTURA 14** – La aplicación con errores al 20 % mientras `bad-red` es la revisión canary.

![Captura 14 – Versión defectuosa al 20 % con errores](capturas/14-canary-bad.png)

**Abortar** el despliegue: todo el tráfico vuelve a la versión estable (yellow):

```powershell
kubectl argo rollouts abort canary-demo -n rollouts
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Queda `Status: ✖ Degraded` (*RolloutAborted*) con 5 Pods yellow atendiendo; el Pod `bad-red` se elimina.

📸 **CAPTURA 15** – Rollout en *Degraded / RolloutAborted* y la aplicación de nuevo toda amarilla.

![Captura 15 – Rollout abortado, tráfico de vuelta a v2](capturas/15-canary-abort.png)

**Deshacer** el cambio (rollback de la especificación a la revisión anterior):

```powershell
kubectl argo rollouts undo canary-demo -n rollouts
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Vuelve a `✔ Healthy` con la imagen `yellow` sin pasar otra vez por los pasos (es la versión estable).

📸 **CAPTURA 16** – Rollout Healthy tras el `undo`, con las revisiones listadas (bad-red con 0 Pods).

![Captura 16 – Rollout Healthy tras undo](capturas/16-canary-undo.png)

> Rollback a una revisión concreta: `kubectl argo rollouts undo canary-demo --to-revision=1 -n rollouts`.
> Si haces esto, la vuelta a blue también pasa por los pasos canary; usa `promote --full` para terminarla
> y luego vuelve a `kubectl apply -f k8s/canary/rollout.yml` para que el clúster coincida con Git.

---

# PARTE B: Estrategia BLUE GREEN

## 8. Desplegar la versión v1 (blue)

```powershell
kubectl apply -f k8s/bluegreen/
kubectl argo rollouts get rollout bluegreen-demo -n rollouts
```

Abre los dos Services, **cada uno en su propia terminal** (deja ambas abiertas; cada comando
mantiene un túnel y no termina):

```powershell
minikube service bluegreen-active -n rollouts --url
```

```powershell
minikube service bluegreen-preview -n rollouts --url
```

Las dos URLs muestran azul (al inicio, preview y active apuntan a la misma versión).

📸 **CAPTURA 17** – URLs active y preview en azul (v1).

![Captura 17 – bluegreen-demo v1 activo](capturas/17-bg-v1.png)

---

## 9. Publicar v2 (yellow) en preview y promover manualmente

En otra terminal:
```powershell
kubectl argo rollouts get rollout bluegreen-demo -n rollouts --watch
```

Edita `k8s/bluegreen/rollout.yml`: `image: argoproj/rollouts-demo:yellow`, y:

```powershell
git add k8s/bluegreen/rollout.yml
git commit -m "v2: blue-green con imagen yellow"
git push
kubectl apply -f k8s/bluegreen/rollout.yml
```

Se crean 3 Pods yellow marcados `preview`. El Rollout queda `॥ Paused` (*BlueGreenPause*) porque
`autoPromotionEnabled: false`. Los usuarios (active) siguen viendo azul; la URL preview muestra amarillo.
Recarga las dos pestañas del navegador.

📸 **CAPTURA 18** – Rollout en *Paused* (*BlueGreenPause*) con la revisión 2 (yellow) y la revisión 1 (blue).

![Captura 18 – Rollout en pausa con preview yellow y active blue](capturas/18-bg-preview.png)

📸 **CAPTURA 19** – Navegador: URL preview en amarillo (izquierda) y URL active en azul (derecha).

![Captura 19 – Preview (amarillo) y active (azul) lado a lado](capturas/19-bg-active-vs-preview.png)

Validada la versión preview, **promueve**:

```powershell
kubectl argo rollouts promote bluegreen-demo -n rollouts
```

El Service active pasa de golpe a yellow. Los Pods blue se mantienen 60 s (`scaleDownDelaySeconds`) y luego se eliminan.

📸 **CAPTURA 20** – Rollout Healthy con yellow `stable,active` y la aplicación en amarillo.

![Captura 20 – Tras promote, active en amarillo](capturas/20-bg-promoted.png)

---

## 10. Versión defectuosa y ROLLBACK (Blue Green)

```powershell
kubectl argo rollouts set image bluegreen-demo bluegreen-demo=argoproj/rollouts-demo:bad-red -n rollouts
```

La versión defectuosa aparece solo en **preview** (con errores); los usuarios en **active** no se ven afectados.

📸 **CAPTURA 21** – URL preview con errores (bad-red).

![Captura 21 – bad-red solo en preview](capturas/21-bg-bad-preview.png)

Se detecta el problema antes de promover → abortar y deshacer:

```powershell
kubectl argo rollouts abort bluegreen-demo -n rollouts
kubectl argo rollouts undo bluegreen-demo -n rollouts
kubectl argo rollouts get rollout bluegreen-demo -n rollouts
```

📸 **CAPTURA 22** – Rollout Healthy con yellow activo y la revisión bad-red eliminándose.

![Captura 22 – Rollout Healthy tras abort + undo](capturas/22-bg-rollback.png)

### (Opcional) Rollback de una versión ya liberada

Si el fallo se descubre después de promover, se vuelve a la versión anterior:

```powershell
kubectl argo rollouts undo bluegreen-demo --to-revision=1 -n rollouts   # blue pasa a preview
kubectl argo rollouts promote bluegreen-demo -n rollouts               # blue vuelve a active
```

📸 **CAPTURA 23** (opcional) – active de vuelta en azul tras el rollback.

![Captura 23 – Rollback de una versión ya liberada](capturas/23-bg-rollback-liberada.png)

---

## 11. Historial en Git

```powershell
git log --oneline
```

📸 **CAPTURA 24** – `git log` con los commits de v1 y v2.

![Captura 24 – Commits de v1 y v2](capturas/24-git-log.png)

---

## 12. Limpieza (opcional)

```powershell
kubectl delete namespace rollouts
minikube stop        # o: minikube delete
```

---

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| `minikube` no se reconoce tras instalarlo | Cierra y vuelve a abrir VS Code para que las terminales tomen el PATH nuevo. |
| `metadata.annotations: Too long` al instalar | Usa `kubectl apply --server-side` (paso 2). |
| `unknown command "argo"` | El plugin no está en el PATH o no se llama `kubectl-argo-rollouts`(`.exe`). |
| `no matches for kind "Rollout"` | Falta instalar Argo Rollouts (paso 2) o aún no terminó de instalarse. |
| `grep` no se reconoce | En PowerShell usa `Select-String`. |
| El navegador siempre muestra un solo color | Estás usando `port-forward`. Usa `minikube service ... --url`. |
| La URL de `minikube service` no abre | Con driver Docker en Windows/macOS la terminal debe quedar abierta (es un túnel). |
| Dashboard vacío | Arráncalo con `-n rollouts` o elige ese namespace en la esquina superior. |
| Tras `abort` queda *Degraded* | Es lo esperado: ejecuta `undo` (o vuelve a aplicar la imagen buena) para quedar Healthy. |
| Pods en `ImagePullBackOff` | Revisa el nombre de la imagen (`argoproj/rollouts-demo:<tag>`) y la conexión a internet. |
