
 # Kubernetes Environment Setup For Airflow,Spark,Ray and NFS
  Setting up a kubernetes environment that includes Airflow,Spark and Ray.
 
### Kubernetes and NFS Setup

  Ensure that the kubernetes master (10.0.0.200) have the kubectl installed. Jesse manages the K8s setup and all the setup information is in Jesse repo IT_Dept. Make sure we have:  

     i.  Metallb  is used because it provides the external load balancing for the k8s. It allows us to assign external Ip addresses to service of type Load Balancer enabling the access to these services from outside the cluster.
     ii. Kube proxy is used to manage the network rules for kubernetes services and also ensures that the traffic is properly routed to teh correct pods.
    iii. Kube-flannel is used because it is a container network interface(CNI) plugin that facilitates networking between the pods.
     
  
#  Rayspark master

    NFS Configuration  

        sudo apt update
        sudo apt install nfs-kernel-server
        sudo vi /etc/exports

        /nfs/external_drive 10.0.0.0/24(rw,sync,no_subtree_check) 
        /nfs/post_processing 10.0.0.0/24(rw,sync,no_subtree_check) 
        /storage/NAS/datasets 10.0.0.0/24(rw,sync,no_subtree_check) 
        /post_processing 10.0.0.0/24(rw,sync,no_subtree_check,insecure,anonuid=1000,anongid=1000)
        /duckdb 10.0.0.0/24(rw,sync,no_subtree_check,insecure,anonuid=1000,anongid=1000) 

  
    Make directory and clone the post_processing repo from git in /post_processing.

        sudo mkdir -p /nfs/external_drive/bag
        sudo mkdir -p /storage/NAS/datasets
        sudo mkdir -p /nfs/post_processing/datasets
        sudo mkdir -p /post_processing 
            git clone https://github.com/ARGrp/post_processing.git
            git checkout saalu_k8s_dev
            git fetch
        sudo mkdir -p nfs/post_processing/staging
        sudo mkdir -p /duckdb
        duckdb manual code  whichever machine got this copy from there 
            scp -r shopuser@10.0.0.104:/nfs/post_processing/datasets/duckdb /duckdb
            
       Change the permission and ownership of all the created folders: 
       sudo chmod -R 777 /nfs/external_drive
       sudo chown -r shopuser:shopuser /nfs/external_drive
       sudo exportfs -ra
       sudo systemctl restart nfs-kernel-server

        


#  Kubernetes master 200
 Install the nfs-client in k8s master.

    sudo apt install nfs-common
       i.Notes: if the worker nodes is not able to pull the images and if get crashed then manually install the nfs-client in all the worker nodes.


Node Affnity,Taints and Tolerations in 105 and 106

    kubectl label nodes dl-hpc-rayspark-master5 data-type=105-latest
  

    kubect taint nodes dl-hpc-rayspark-master5 data-type=105-latest:NoSchedule
           i. Notes: Node affinity and toleration should also be mentioned in the pod

 Secrets and Security

    Generate Fernet and secret keys for Airflow security and use it in airflow.cfg.Use of same fernet key and secret key in all the
    rayspark master node, should be generated in the k8s master

     Fernet key
          from cryptography.fernet import Fernet
          # Generate a Fernet key for environment
          key = Fernet.generate_key()
          print("Fernet Key for all raysparkmaster:", key.decode())
       
     Airflow secret
          import secrets
          secret_key = secrets.token_hex(16)
          print(secret_key)

         
      Aws credentials
             kubectl create secret generic aws-credentials\
             --from-literal=AWS_ACCESS_KEY_ID=9U2kMzHSds9lHJw5maMO \
             --from-literal=AWS_SECRET_ACCESS_KEY=iKjH5vZF72B3kmCJa8ow3H87Z8Mm5kp6TstaiqyL \
             --from-literal=AWS_ENDPOINT_URL=http://10.0.0.99:9000 \
             -n metallb-system

      To check the secret 
         i. kubectl get secrets -n metallb-system

 
 Kubernetes deployment file for pods: k8s master (10.0.0.200) : we have 
  
![image](https://github.com/user-attachments/assets/f6b77a16-8c4d-4e39-bce5-a86849def954)


    cd post_processing/k8s_deployment/
    kubectl create -f file name.yaml -n metallb-system
    kubectl delete -f  file name.yaml -n metallb-system
    kubectl get pods -A 
    kubectl exec -it podname -n metallb-system -- /bin/bash
    
  Airflow user creation
    
    kubectl exec -it podname -n metallb-system -- /bin/bash
           i. airflow users create --role Admin --username admin --email abc@gmail.com --firstname Saalu --lastname Dahal --password admin         

# GitHub Deployment Key In rayspark master 
In order to use the Git CLI in the repository, we need to add a [deployment key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys).
1. Create an [ed25519 ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
```
$ ssh-keygen -t ed25519 -C "shopuser@advancedroboticsgroup.com"
> Enter a file in which to save the key: /home/shopuser/.ssh/pp_deployment_ed25519
> Enter passphrase: [press enter -- do NOT add a passkey]
$ eval "$(ssh-agent -s)"
$ ssh-add /home/shopuser/.ssh/pp_deployment_ed25519
```
2. Someone with repo privileges will need to add a deployment key in the security settings using the public key we just created: `cat /home/shopuser/.ssh/pp_deployment_ed25519.pub`

3. Add an alias entry to the `/home/shopuser/.ssh/config`:
```
Host github.com-post-proc
        HostName github.com
        IdentityFile=/home/shopuser/.ssh/pp_deployment_ed25519
```

4. If the repo is already cloned, we need to set the remote url `git remote set-url origin git@github.com-post-proc:ARGrp/post_processing.git`; otherwise, we need to clone `git clone git@github.com-post-proc:ARGrp/post_processing.git`.

## Adding GitHub credentials inside the k8s pods
The previous step should be done on every RaySpark Master as well as on the Kubernetes Master. However, the following steps only need to happen on the Kubernetes Master in order to have git credentials inside the pods.

After the deployment key has already been created, we want to create an [ssh secret](https://kubernetes.io/docs/concepts/configuration/secret/) that gets mounted into the pods, so that they can also use Git.
```
kubectl create secret generic github-deploy-secret --from-file=ssh-privatekey=/home/shopuser/.ssh/pp_deployment_ed25519 --from-file=publickey=/home/shopuser/.ssh/pp_deployment_ed25519.pub --type=kubernetes.io/ssh-auth -n metallb-system
```
Then make sure to deploy the ssh ConfigMap and mount the secret as needed in the deployment yaml files.

# DellServer SSH Access
In order to `scp` the data to the WebApp's DellServer, we need to set up ssh credentials. This only needs to happen on the Kubernetes Master.
1. Create an rsa ssh key
```
$ ssh-keygen -t rsa -b 4096 -C "shopuser@advancedroboticsgroup.com"
> Enter a file in which to save the key: /home/shopuser/.ssh/k8s_to_dell_server
> Enter passphrase: [press enter -- do NOT add a passkey]
$ eval "$(ssh-agent -s)"
$ ssh-add /home/shopuser/.ssh/k8s_to_dell_server
```
2. Add an alias entry to the `/home/shopuser/.ssh/config`:
```
Host dell_server 10.0.0.230
        HostName 10.0.0.230
        IdentityFile=/home/shopuser/.ssh/k8s_to_dell_server
        User shopuser
```
3. Run `ssh-copy-id dell_server` and type in the password password for 10.0.0.230
4. Create the [kubernetes secret for the ssh](https://kubernetes.io/docs/concepts/configuration/secret/)
```
kubectl create secret generic dell-server-ssh --from-file=ssh-privatekey=/home/shopuser/.ssh/k8s_to_dell_server --from-file=publickey=/home/shopuser/.ssh/k8s_to_dell_server.pub --type=kubernetes.io/ssh-auth -n metallb-system
```

Then make sure to deploy the ssh ConfigMap and mount the secret as needed in the deployment yaml files.

# DockerHub Login
If the pods need to pull an image from a private DockerHub repository, they need the [DockerHub credentials](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/). On the Kubernetes Master,
1. Log into DockerHub: `docker login -u argdockeruser`
2. Create the kubernetes secret
```
kubectl create secret generic arg-docker-secret --from-file=.dockerconfigjson=/home/shopuser/.docker/config.json --type=kubernetes.io/dockerconfigjson -n metallb-system
```

Then make sure to use
```
imagePullSecrets:
  - name: arg-docker-secret
```
in the deployment yaml files as needed.

# [Local Docker Registry](https://www.docker.com/blog/how-to-use-your-own-registry-2/)
The [local docker registry](https://hub.docker.com/_/registry) was created and is running on 10.0.0.98 using `docker run -d -p 5000:5000 --restart always --name registry registry:2`. You **should not** have to repeat creating the local docker registry unless the machine changes or goes down.

Then, to push to the local docker registry:
```
$ docker build -t argros/post_processing_environment:latest env  # run from root of repo
$ docker tag argros/post_processing_environment:latest 10.0.0.98:5000/argros/post_processing_environment:latest
$ docker push 10.0.0.98:5000/argros/post_processing_environment:latest
```

And to pull is the regular:
```
$ docker pull 10.0.0.98:5000/argros/post_processing_environment:latest
```

## Setting Up Insecure Registry in rayspark master
If you see an error message that says `http: server gave HTTP response to HTTPS client`, it is because docker is expecting a secure response but it getting plain text through the HTTP protocol to 10.0.0.98.

Docker only natively supports pushing and pulling from secure registries, so we need to tell docker that it is okay to pull from this [insecure registry](https://distribution.github.io/distribution/about/insecure/). 

There are two steps that **need to be performed on every machine pulling from or pushing to the local docker registry**:

### Docker Insecure Registry
In the `/etc/docker/daemon.json` file, we need to add:
```
{
  "insecure-registries" : ["10.0.0.98:5000"]
}
```
and then either reboot the machine or `sudo systemctl restart docker`

### Kubernetes Insecure Registry
The pods pull the image using [containerd](https://containerd.io/) (NOT docker), so we also have to add a containerd config file allowing the pull from 10.0.0.98.

In the `/etc/containerd/config.toml` copy in the long `config.toml` from the repo then either reboot the machine or run `sudo systemctl restart containerd`.

This fix comes from [this StackOverflow response](https://stackoverflow.com/questions/72419513/how-to-pull-docker-image-from-a-insecure-private-registry-with-latest-kubernetes) with the edit that we **do not** add the `sandbox_image` part.

# Setting up Just, Minio  in rayspark master

 INSTALL JUST (brandon shortcut code) used to build the code 

    mkdir -p ~/bin
    curl --proto '=https' --tlsv1.2 -sSf https://just.systems/install.sh | bash -s -- --to ~/bin
    vim ~/.bashrc


 INSTALL MINIO CLI  
     
    curl https://dl.min.io/client/mc/release/linux-amd64/mc \
    --create-dirs \
    -o $HOME/minio-binaries/mc

    chmod +x $HOME/minio-binaries/mc
   
 then in the source ~/.bashrc

    export PATH="$PATH:$HOME/bin"
    eval "$(just --completions bash)"

    export PATH=$PATH:$HOME/minio-binaries/
    complete -C $HOME/minio-binaries/mc mc

    export HOST_IP=""  # <---- fill this in with the ray-spark-head-thingy

    
 MC setup

    mc alias set minio http://10.0.0.99:9000 shopuser HappyBirthday1!
    mc alias set minio http://10.0.0.99:9000 shopuser HappyBirthday1!
  
  From whichever machine it has: 

    scp -r shopuser@MACHINE_WITH_AWS_CRED:/home/shopuser/.aws ~ 
           
           
          