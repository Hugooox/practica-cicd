# CI/CD de VirtualTableTop

## Requisitos
- Docker Desktop con Kubernetes activado (tipo kubeadm)
- Puertos libres: 8080 (Jenkins), 8272 (Docker) y 8081 (Kubernetes)
- Un fork de https://github.com/ArnoldSmith86/virtualtabletop

## Pasos (PowerShell)
1. Cambiar en `Jenkinsfile` la línea `APP_REPO` por la URL del fork propio.
2. Subir estos archivos a un repositorio propio `practica-cicd`.
3. Desde esta carpeta, arrancar Jenkins:

```powershell
docker build -t jenkins-cicd ./jenkins
docker run -d --name jenkins -u root -p 8080:8080 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock --add-host=kubernetes.docker.internal:host-gateway jenkins-cicd
```

4. Darle acceso a Kubernetes:

```powershell
docker exec jenkins mkdir -p /var/jenkins_home/.kube
docker cp "$env:USERPROFILE\.kube\config" jenkins:/var/jenkins_home/.kube/config
docker exec jenkins kubectl --kubeconfig /var/jenkins_home/.kube/config config set-cluster docker-desktop --server=https://kubernetes.docker.internal:6443
```

5. Ver la contraseña inicial y entrar en http://localhost:8080:

```powershell
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

6. Instalar los plugins recomendados y crear una tarea de tipo Pipeline:
   **Pipeline script from SCM** > Git > URL del repositorio `practica-cicd`, rama `*/main`, Script Path `Jenkinsfile`.
7. Pulsar **Construir ahora** una vez. A partir de ahí se lanza solo con cada commit.

## Comprobación
- Docker: http://localhost:8272
- Kubernetes: http://localhost:8081
