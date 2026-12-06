# Guía paso a paso: Argo Rollouts (Canary y Blue Green) en minikube

Ejecuta los comandos en orden. Donde veas **📸 CAPTURA N**, toma una captura de pantalla y
guárdala como `capturas/NN-nombre.png`; cada una tiene su espacio en `INFORME_plantilla.md`.

> Comandos para bash (Linux/macOS/Git Bash). Si PowerShell (Windows) cambia, se indica.
> Todos los recursos de la app están en el namespace `rollouts`.

---

## 0. Requisitos

Instala **Docker Desktop**, **kubectl**, **minikube** y **git**.

```bash
docker --version
kubectl version --client
minikube version
git --version
```
![Versiones de las herramientas](image.png)

---

## 1. Subir el repositorio a GitHub (público)

1. En GitHub: **New repository** → nombre `argo-rollouts-progresivo` → **Public** → *Create*.
2. Desde esta carpeta (reemplaza `<Tu nombre>` en `README.md` y `<TU_USUARIO>`):

```bash
cd argo-rollouts-progresivo
git init
git add .
git commit -m "v1: Rollouts canary y blue-green con imagen blue"
git branch -M main
git remote add origin https://github.com/<TU_USUARIO>/argo-rollouts-progresivo.git
git push -u origin main
```

📸 **CAPTURA 2** – Repositorio en GitHub (Public) con la carpeta `k8s/`.

---

## 2. Crear el clúster e instalar Argo Rollouts

```bash
minikube start --cpus=2 --memory=4096
kubectl get nodes

kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
kubectl wait --for=condition=available deployment --all -n argo-rollouts --timeout=300s
kubectl get pods -n argo-rollouts
kubectl get crd | grep argoproj
```

📸 **CAPTURA 3** – Nodo `Ready`, Pod `argo-rollouts-...` en `Running` y el CRD `rollouts.argoproj.io`.

---

## 3. Instalar el plugin `kubectl argo rollouts`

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

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-windows-amd64 -OutFile kubectl-argo-rollouts.exe
# Mueve kubectl-argo-rollouts.exe a una carpeta que esté en el PATH (por ejemplo, donde está kubectl.exe)
```

Comprueba:
```bash
kubectl argo rollouts version
```

📸 **CAPTURA 4** – Salida de `kubectl argo rollouts version`.

---

## 4. Abrir el dashboard de Argo Rollouts

En una terminal aparte (déjala abierta):

```bash
kubectl argo rollouts dashboard -n rollouts
```

Abre **http://localhost:3100**. (Si no ves nada, elige el namespace `rollouts` arriba a la derecha.)
Lo usarás para las capturas durante todo el ejercicio.

---

# PARTE A: Estrategia CANARY

## 5. Desplegar la versión v1 (blue)

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/canary/
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Debe quedar `Status: ✔ Healthy`, 5 Pods y la imagen `argoproj/rollouts-demo:blue` marcada como `stable`.

📸 **CAPTURA 5** – `kubectl argo rollouts get rollout canary-demo` con v1 Healthy y 5 Pods.

Abre la aplicación (deja esta terminal abierta en Windows/macOS):

```bash
minikube service canary-demo -n rollouts --url
```

Abre la URL en el navegador: la cuadrícula se llena de cuadros **azules**.
> No uses `kubectl port-forward` para esta app: se conecta a un solo Pod y no verías el reparto de tráfico.

📸 **CAPTURA 6** – La aplicación en el navegador, toda azul (v1).
📸 **CAPTURA 7** – El dashboard (http://localhost:3100) mostrando el Rollout `canary-demo` y sus pasos.

---

## 6. Liberar la versión v2 (yellow) de forma progresiva

En una terminal nueva, deja observando el Rollout:

```bash
kubectl argo rollouts get rollout canary-demo -n rollouts --watch
```

Edita `k8s/canary/rollout.yml` y cambia la imagen:

```yaml
          image: argoproj/rollouts-demo:yellow
```

Súbelo a Git y aplícalo:

```bash
git add k8s/canary/rollout.yml
git commit -m "v2: canary con imagen yellow"
git push
kubectl apply -f k8s/canary/rollout.yml
```

### Paso 1: 20 % + pausa indefinida

El Rollout crea 1 Pod v2 (yellow) y deja 4 de v1: `Status: ॥ Paused`, `Step: 1/9`, `SetWeight: 20`.
En el navegador, aproximadamente 1 de cada 5 cuadros es amarillo.

📸 **CAPTURA 8** – `get rollout --watch` en *Paused*, paso 1/9, peso 20 % (1 Pod canary y 4 stable).
📸 **CAPTURA 9** – La aplicación con ~20 % de cuadros amarillos (y/o el dashboard en el paso 20 %).

Valida la versión y **promueve manualmente**:

```bash
kubectl argo rollouts promote canary-demo -n rollouts
```

(O botón **PROMOTE** en el dashboard.)

### Pasos 2 y 3: 40 % y 60 % con pausa de 2 minutos

El Rollout sube a 40 % y espera 2 minutos solo; luego sube a 60 % y espera otros 2 minutos.
Durante la pausa, `get rollout` muestra el tiempo restante.

📸 **CAPTURA 10** – Paso 40 %: `get rollout` con la pausa de duración (2 Pods canary / 3 stable).
📸 **CAPTURA 11** – Paso 60 %: la aplicación con más amarillo que azul (y/o el dashboard).

> Si encuentras un problema durante esos 2 minutos, puedes hacer `abort` (ver paso 7). Si quieres
> saltarte la espera, `promote` avanza al siguiente paso.

### Paso 4: 80 % + pausa indefinida (segunda aprobación)

📸 **CAPTURA 12** – Paso 80 % en *Paused* esperando promoción (4 Pods canary / 1 stable).

```bash
kubectl argo rollouts promote canary-demo -n rollouts
```

### Paso 5: 100 %

📸 **CAPTURA 13** – `get rollout` `✔ Healthy` con `yellow` como `stable` y la aplicación toda amarilla.

---

## 7. Simular una versión defectuosa y hacer ROLLBACK (Canary)

Simula que alguien publica una versión con errores:

```bash
kubectl argo rollouts set image canary-demo canary-demo=argoproj/rollouts-demo:bad-red -n rollouts
```

El Rollout se detiene en 20 %. En el navegador aparecen cuadros rojos y otros con borde de error
(la versión `bad-red` devuelve errores HTTP 500). Solo 1 de 5 Pods (20 % de usuarios) está afectado.

📸 **CAPTURA 14** – La aplicación con errores/rojos al 20 % y `get rollout` con la revisión `bad-red` como canary.

**Abortar** el despliegue: todo el tráfico vuelve a la versión estable (yellow):

```bash
kubectl argo rollouts abort canary-demo -n rollouts
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Queda `Status: ✖ Degraded` (*RolloutAborted*) con 5 Pods yellow atendiendo; el Pod `bad-red` se elimina.

📸 **CAPTURA 15** – `get rollout` en *Degraded / aborted* y la aplicación de nuevo toda amarilla.

**Deshacer** el cambio (rollback de la especificación a la revisión anterior):

```bash
kubectl argo rollouts undo canary-demo -n rollouts
kubectl argo rollouts get rollout canary-demo -n rollouts
```

Vuelve a `✔ Healthy` con la imagen `yellow` sin pasar otra vez por los pasos (es la versión estable).

📸 **CAPTURA 16** – `get rollout` Healthy tras el `undo`, con las revisiones listadas (bad-red con 0 Pods).

> Rollback a una revisión concreta: `kubectl argo rollouts undo canary-demo --to-revision=1 -n rollouts`.
> Si haces esto, la vuelta a blue también pasa por los pasos canary; usa `promote --full` para terminarla
> y luego vuelve a `kubectl apply -f k8s/canary/rollout.yml` para que el clúster coincida con Git.

---

# PARTE B: Estrategia BLUE GREEN

## 8. Desplegar la versión v1 (blue)

```bash
kubectl apply -f k8s/bluegreen/
kubectl argo rollouts get rollout bluegreen-demo -n rollouts
```

Abre los dos Services, cada uno en una terminal (deja ambas abiertas):

```bash
minikube service bluegreen-active  -n rollouts --url
minikube service bluegreen-preview -n rollouts --url
```

Las dos URLs muestran azul (al inicio, preview y active apuntan a la misma versión).

📸 **CAPTURA 17** – `get rollout bluegreen-demo` Healthy (3 Pods, `stable,active`) y la URL active en azul.

---

## 9. Publicar v2 (yellow) en preview y promover manualmente

En otra terminal:
```bash
kubectl argo rollouts get rollout bluegreen-demo -n rollouts --watch
```

Edita `k8s/bluegreen/rollout.yml`: `image: argoproj/rollouts-demo:yellow`, y:

```bash
git add k8s/bluegreen/rollout.yml
git commit -m "v2: blue-green con imagen yellow"
git push
kubectl apply -f k8s/bluegreen/rollout.yml
```

Se crean 3 Pods yellow marcados `preview`. El Rollout queda `॥ Paused` (*BlueGreenPause*) porque
`autoPromotionEnabled: false`. Los usuarios (active) siguen viendo azul; la URL preview muestra amarillo.
Recarga las dos pestañas del navegador.

📸 **CAPTURA 18** – `get rollout` en *Paused* con revisión `preview` (yellow) y `active` (blue).
📸 **CAPTURA 19** – Navegador: URL active en azul y URL preview en amarillo, lado a lado.

Validada la versión preview, **promueve**:

```bash
kubectl argo rollouts promote bluegreen-demo -n rollouts
```

El Service active pasa de golpe a yellow. Los Pods blue se mantienen 60 s (`scaleDownDelaySeconds`) y luego se eliminan.

📸 **CAPTURA 20** – `get rollout` Healthy con yellow `stable,active` y la URL active en amarillo.

---

## 10. Versión defectuosa y ROLLBACK (Blue Green)

```bash
kubectl argo rollouts set image bluegreen-demo bluegreen-demo=argoproj/rollouts-demo:bad-red -n rollouts
```

La versión defectuosa aparece solo en **preview** (con errores); los usuarios en **active** no se ven afectados.

📸 **CAPTURA 21** – URL preview con errores (bad-red) y URL active todavía en amarillo.

Se detecta el problema antes de promover → abortar y deshacer:

```bash
kubectl argo rollouts abort bluegreen-demo -n rollouts
kubectl argo rollouts undo  bluegreen-demo -n rollouts
kubectl argo rollouts get rollout bluegreen-demo -n rollouts
```

📸 **CAPTURA 22** – `get rollout` Healthy con yellow activo y la revisión bad-red con 0 Pods.

### (Opcional) Rollback de una versión ya liberada

Si el fallo se descubre después de promover, se vuelve a la versión anterior:

```bash
kubectl argo rollouts undo bluegreen-demo --to-revision=1 -n rollouts   # blue pasa a preview
kubectl argo rollouts promote bluegreen-demo -n rollouts               # blue vuelve a active
```

📸 **CAPTURA 23** (opcional) – active de vuelta en azul tras el rollback.

---

## 11. Historial en Git

```bash
git log --oneline
```

📸 **CAPTURA 24** – `git log` con los commits de v1 y v2 (o la página *Commits* de GitHub).

---

## 12. Limpieza (opcional)

```bash
kubectl delete namespace rollouts
minikube stop        # o: minikube delete
```

---

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| `unknown command "argo"` | El plugin no está en el PATH o no se llama `kubectl-argo-rollouts`(`.exe`). |
| `no matches for kind "Rollout"` | Falta instalar Argo Rollouts (paso 2) o aún no terminó de instalarse. |
| El navegador siempre muestra un solo color | Estás usando `port-forward`. Usa `minikube service ... --url`. |
| La URL de `minikube service` no abre | Con driver Docker en Windows/macOS la terminal debe quedar abierta (es un túnel). |
| Dashboard vacío | Arráncalo con `-n rollouts` o elige ese namespace en la esquina superior. |
| Tras `abort` queda *Degraded* | Es lo esperado: ejecuta `undo` (o vuelve a aplicar la imagen buena) para quedar Healthy. |
| Pods en `ImagePullBackOff` | Revisa el nombre de la imagen (`argoproj/rollouts-demo:<tag>`) y la conexión a internet. |
