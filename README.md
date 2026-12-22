ubuntu@ip-172-31-44-190:~$ history
    1  clear
    2  curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    3  unzip awscliv2.zip
    4 
    5  sudo apt update -y && sudo apt upgrade -y
    6
    7  sudo apt install unzip
    8  unzip awscliv2.zip
    9  sudo ./aws/install
   10  curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   11  chmod +x kubectl
   12  mv kubectl /usr/local/bin/
   13  wget https://github.com/kubernetes/kops/releases/download/v1.24.1/kops-linux-amd64
   14  chmod +x kops-linux-amd64
   15  mv kops-linux-amd64 /usr/local/bin/kops
   16  sudo mv kops-linux-amd64 /usr/local/bin/kops
   17  kops version
   18  kubectl version
   19  chmod +x kubectl
   20  sudo mv kubectl /usr/local/bin/
   21  kubectl version
   22  aws s3api put-bucket-versioning --bucket gandhi.s3.devops.storage --versioning-configuration Status=Enabled
   23  export KOPS_STATE_STORE=s3://gandhi.s3.devops.storage
   24  kops create cluster   --name gandhibashs.k8s.local   --cloud aws   --zones ap-southeast-2a \
   25  kops delete cluster --name gandhibashs.k8s.local --yes
   26  kops create cluster   --name gandhikopbashs.k8s.local   --cloud aws   --zones ap-southeast-2a \
   27  clear
   28  kops create cluster   --name gandhikopbashs.k8s.local   --cloud aws   --zones ap-southeast-2a \
   29  kops create cluster --name=gandhikopbashs.k8s.local --cloud=aws --zones=ap-southeast-2a --master-size=m7i-flex.large --master-count=1 --master-volume-size=20 --node-size=c7i-flex.large --node-count=2 --node-volume-size=20
   30  kops get cluster
   31  clear
   32  kops get cluster
   33  vim 01resourcequota.yaml
   34  mv 01resourcequota.yaml 02resourcequota.yaml
   35  ll
   36  vim 01namespace.yaml
   37  ll
   38  clear
   39  vim 02resourcequota.yaml
   40  mv 02resourcequota.yaml 2resourcequota.yaml
   41  mv 01namespace.yaml 1namespace.yaml
   42  ll
   43  clear
   44  cat 2resourcequota.yaml
   45  vim 2resourcequota.yaml
   46  cat 2
   47  car 2resourcequota.yaml
   48  cat 2resourcequota.yaml
   49  clear
   === install metricrs for hpa ================================
   50  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
   51  ll
   52  kubectl top nodes
   53  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
   54  ll
   55  kubectl top nodes
   56  clear
   57  kubectl top nodes
   58  vim 3deployment.yaml
   59  vim 4services.yaml
   60  cat 3deployment.yaml
   61  cat 4services.yaml
   62  vim 3deployment.yaml
   63  vim 4services.yaml
   64*
   65  vim 5hpa.yaml
   66  cat 5hpa.yaml
   67  vim 5hpa.yaml
   68  kubectl apply -f 1namespace.yaml
   69  kubectl apply -f 2resourcequota.yaml
   70  kubectl apply -f 3deployment.yaml
   71  kubectl apply -f 4
   72  kubectl apply -f 4services.yaml
   73  kubectl apply -f 5hpa.yaml
   74  clear
   75  kubectl get pods -a gf
   76  kubectl get pods -n gf
   77  kubectl get svc -n gf
   78  kubectl get deploy -n gf

==== helm setup and Prometheus and Grafana ============
   
   79  curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
   80  chmod 700 get_helm.sh
   81  ./get_helm.sh
   82  helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   83  helm repo update
   84  helm repo add grafana https://grafana.github.io/helm-charts
   85  helm repo update
   86  helm repo ls
   87  kubectl create ns promethues
   88  kubectl create ns grafana
   89  helm install prometheus-stack prometheus-community/prometheus --namespace promethues --set alertmanager.persistanceVolume.storageClass="gp2" --set server.persistentVolume.storageClass="gp2"
   90  kubectl get po -n promethues
   91  kubectl get deploy -n promethues
   92  kubectl get svc -n promethues
   93  kubectl get statefulset -n promethues
   94  helm install grafana grafana/grafana --namespace grafana --set persistanceVolume.storageClass="gp2" --set persistence.enable=true --set adminPassword='EKS!sAWSome' --set service.type=LoadBalancer
   95  export SERVICE_IP=$(kubectl get svc --namespace grafana grafana -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
   96  http://$SERVICE_IP:80
   97  kubectl get svc -n grafana
   98  history

=== argocd setup ===============
   
   99  kubectl create namespace argocd
  100  kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
  101  kubectl get all -n argocd
  102  kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
  103  sudo apt install jq -y
  104  export ARGOCD_SERVER='kubectl get svc argocd-server -n argocd -o json | jq --raw-output '.status.loadBalancer.ingress[0].hostname''
  105  echo $ARGOCD_SERVER
  106  kubectl get svc argocd-server -n argocd -o json | jq --raw-output .status.loadBalancer.ingress[0].hostname
  107  export ARGO_PWD='kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d'
  108  echo $ARGO_PWD
  109  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
  110  kubectl get pods -n argocd
  111  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
  112  ll
  113  git login
  114  git version
  115  cd argocd
  116  mkdir aurgocd
  117  mv 1namespace.yaml 2resourcequota.yaml 3deployment.yaml 4services.yaml 5hpa.yaml /argocd
  118  mkdir argocd
  119  mv 1namespace.yaml 2resourcequota.yaml 3deployment.yaml 4services.yaml 5hpa.yaml /argocd
  120  mv 1namespace.yaml 2resourcequota.yaml 3deployment.yaml 4services.yaml 5hpa.yaml argocd
  121  ll
  122  rmdir -rf aurgocd/
  123  rmdir -f aurgocd/
  124  rmdir  aurgocd/
  125  ll


  == git push====
  126  git login
  127  git init
  128  git commit -m "first commit"
  129  git add argocd/
  130  git commit -m "first commits"
  131  git branch -M main
  132  git remote add origin https://github.com/Gandhi1202/argocd-helm-deployment-rs.git
  133  git push -u origin main
  134  cd argocd/
  135  vim 3deployment.yaml
  136  git status
  137  ll
  138  git add 3deployment.yaml
  139  git commit -m "container chnage dm to cycle page"
  140  git push
  141  vim 3deployment.yaml
  142  histroy
  143  cd ..
  144  history
ubuntu@ip-172-31-44-190:~$
