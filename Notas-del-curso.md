Pasos

--Cuidado al ejecutar el siguiente paso, a mi me sucedio que ya no pod[ia ingresar al Argo desppués del paso #4
[https://github.com/cachac/cicdlabs/blob/main/07.ArgoCD%20Practice.md#2-delete-argocd-namespace](https://github.com/cachac/cicdlabs/blob/main/07.ArgoCD%20Practice.md#2-delete-argocd-namespace)

--Para levantar nuevamente el argo, tuve que seguir las guias
[https://github.com/cachac/cicdlabs/blob/main/01.Github.md#4-install-docker](https://github.com/cachac/cicdlabs/blob/main/01.Github.md#4-install-docker)
[https://github.com/cachac/cicdlabs/blob/main/02.KubernetesCluster.md](https://github.com/cachac/cicdlabs/blob/main/02.KubernetesCluster.md)
--si ya no le da error el comando minikube start, entonces seguir con los pasos de la guia 6
[https://github.com/cachac/cicdlabs/blob/main/06.ArgoCD.md](https://github.com/cachac/cicdlabs/blob/main/06.ArgoCD.md)

--si le sigue dando error al cargar el sitio de argo, ejecute lo siguiente
kubectl apply -f argo-nodeport.yml
sudo curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo chmod +x /usr/local/bin/argocd 

--el siguiente comando ocupa el pass del argo, que en la guía 6
argocd login IPPUBLICA:30088 --insecure --grpc-web --username admin --password

--Importante toca registrar el repo de git en argo
para el tema de la llave privada del SSH, el comando es:
cat /home/kube/.ssh/id_rsa

--YAML Final, se puede tomar de guía
[https://github.com/GeraldBarquero/apps/blob/main/.github/workflows/CI-CD_prod.yaml](https://github.com/GeraldBarquero/apps/blob/main/.github/workflows/CI-CD_prod.yaml)
