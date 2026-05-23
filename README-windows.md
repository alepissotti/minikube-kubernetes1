Guía rápida para Windows 11 — Minikube + kubectl

Requisitos previos (recomendado):
- Ejecutar PowerShell como Administrador.
- Tener habilitado Virtualization en BIOS.
- Tener Docker Desktop instalado (opcional, recomendado) o Hyper-V.

1) Instalar Chocolatey (si no lo tienes):

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.SecurityProtocolType]::Tls12
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

2) Instalar `kubectl`, `minikube` y `docker-desktop` (opcional):

```powershell
choco install kubernetes-cli minikube -y
choco install docker-desktop -y    # Opcional; reinicia sesión si lo solicita
```

Si prefieres no usar Chocolatey, descarga manualmente:
- kubectl: https://kubernetes.io/docs/tasks/tools/
- minikube: https://minikube.sigs.k8s.io/docs/

3) Iniciar Minikube (usando Docker como driver):

```powershell
minikube start --driver=docker
# o con Hyper-V:
# minikube start --driver=hyperv --hyperv-virtual-switch="NombreDelSwitch"
```

Verificar estado:

```powershell
minikube status
kubectl get nodes
```

4) Aplicar manifiestos (desde la carpeta del proyecto):

```powershell
kubectl apply -f deployment.yaml
kubectl apply -f service-nodeport.yaml
minikube addons enable ingress
kubectl apply -f ingress.yaml
```

5) Añadir host para `web.local` (ejecutar PowerShell como Administrador):

```powershell
$ip = minikube ip
"$ip web.local" | Out-File -FilePath "$env:windir\System32\drivers\etc\hosts" -Encoding ASCII -Append
```

6) Acceder desde el navegador:
- NodePort: `http://$(minikube ip):30080`
- Ingress: `http://web.local`

Comandos útiles para evidencias (tomar pantallazos):

```powershell
minikube status
kubectl get all --all-namespaces
kubectl get svc
kubectl get ingress
minikube service web-service --url
```

Notas:
- Si el puerto `30080` ya está en uso, ajusta `nodePort` en `service-nodeport.yaml` dentro del rango 30000-32767.
- Para detener y eliminar el clúster: `minikube stop` y `minikube delete`.
