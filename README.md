Install kubernetes on the control plane using kubeadm

`sudo kubeadm init --pod-network-cidr=10.42.0.0/16`

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.1.50:6443 --token zgqjad.k6na8gygeovoyxxr \
        --discovery-token-ca-cert-hash sha256:02beac1585a00732a971e0cdeddfe01392a8b40b9670a276f3c1011e899fd2bc

```
kubeadm join 192.168.1.50:6443 --token zgqjad.k6na8gygeovoyxxr \
        --discovery-token-ca-cert-hash sha256:02beac1585a00732a971e0cdeddfe01392a8b40b9670a276f3c1011e899fd2bc
```

On the control plane

```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/operator-crds.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/tigera-operator.yaml
curl https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/custom-resources.yaml -O
```

Change the values in custom-resources cidr to `10.42.0.0/16'

`kubectl create -f custom-resoources.yaml`

## Install Argocd

```helm repo add argo https://argoproj.github.io/argo-helm
helm install my-argo-cd argo/argo-cd --version 8.5.7```

