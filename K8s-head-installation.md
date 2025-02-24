#!/bin/bash for the head of k8s 

#run script in debugging mode, and exit script as soon as an error is encountered
set -xe

CURRENT_DIR=$(pwd)


#install ansible
sudo apt update -y
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y

################################
#install Docker
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update -y

sudo apt-get install -y \
	docker-ce \
	docker-ce-cli \
	containerd.io \
	docker-buildx-plugin \
	docker-compose-plugin
#NOTE: these 2 commands below are required in order for kubeadm init to work properly for some reason
sudo rm /etc/containerd/config.toml
sudo systemctl restart containerd
#######finish installing Docker
###############################

#/TODO: come back to Ansible installation methods
#install initial packages
#cd ansible.d
#ansible-playbook --extra-vars "@vars.yml" install_packages.yml
#cd $CURRENT_DIR

sudo apt update -y
sudo apt install -y \
	nfs-kernel-server \
	nfs-common \
	sshpass \
	openssh-client \
	vim \
	curl \
	wget \
	apt-transport-https \
	python3-pip

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
sudo apt update -y

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg


sudo apt update -y
sudo apt install -y \
	kubeadm \
	kubelet \
	kubectl

sudo apt-mark hold kubeadm kubelet kubectl

sudo swapoff -a
sudo sed -i '/^\s*[^#\n]\+\s\+swap\s.*/ s/^/#/' /etc/fstab

#####################################################
####################################BEGIN OS init checks
#####################################################
#confirm that a static IP address has been assigned to this new master node
while true; do
    echo "Have you assigned a static IP address to the master node yet? If not, please enter 'no' to exit this script and do so before proceeding. Otherwise type 'yes'"
    read IP_ANSWER
    if [ "$IP_ANSWER" = "no" ]; then
        echo "Exiting script..."
        exit 1
    elif [ "$IP_ANSWER" = "yes" ]; then
        echo "Continuing script..."
        break  # Break out of the loop if the answer is 'yes'
    else
        echo "Invalid response. Please enter 'yes' or 'no'."
    fi
done

#confirm that you have the updated requirements file from Github
while true; do
    echo "Do you have the updated requirements file from the github data_pipeline repo? If not, please enter 'no' to exit this script and do so before proceeding. Otherwise type 'yes'"
    read REQ_ANSWER
    if [ "$REQ_ANSWER" = "no" ]; then
        echo "Exiting script...Please download updated requirements.txt file, then run script again"
        exit 1
    elif [ "$REQ_ANSWER" = "yes" ]; then
        echo "Continuing script..."
        break  # Break out of the loop if the answer is 'yes'
    else
        echo "Invalid response. Please enter 'yes' or 'no'."
    fi
done

#confirm you've downloaded the java and spark packages from Dropbox
while true; do
    echo "Did you download the java and spark packages from the IT Dept Dropbox? If no, then this script will exit. Otherwise type yes to continue"
    read DBX_ANSWER
    if [ "$DBX_ANSWER" = "no" ]; then
        echo "Exiting script...Please download the java and spark packages"
        exit 1
    elif [ "$DBX_ANSWER" = "yes" ]; then
        echo "Continuing script..."
        break  # Break out of the loop if the answer is 'yes'
    else
        echo "Invalid response. Please enter 'yes' or 'no'."
    fi
done

#enter the almighty password
HASH="f56ee0fbbbd0cd18004044b9188e28f4"


while true; do
    echo "Please enter the almighty password"
    read -s THE_PWD  # -s flag hides user input
    INPUT_HASH=$(echo -n "$THE_PWD" | md5sum | awk '{print $1}')
    if  [ "$INPUT_HASH" != "$HASH" ]; then
            echo "Incorrect password. Please try again."
        else
            echo "Password accepted."
            break  # Break out of the loop if correct password is provided
    fi
done


#enter hostname of the master node
while true; do
    echo "Please enter the hostname of the master node:"
    read MASTER_NAME
    # Check if the entered string starts with "master"
    if [[ $MASTER_NAME == master* ]]; then
        break  # Break out of the loop if the hostname starts with "master"
    else
        echo "Hostname must start with 'master'. Please enter a valid hostname."
    fi
done


#####################################################
####################################END OS init checks
#####################################################


#####################################################
####################################BEGIN variables
#####################################################
#delete this MASTER_IP at a later time
MASTER_IP=$(ip a | grep -oE 'inet ([0-9]{1,3}\.){3}[0-9]{1,3}' | grep -v -e '127\.' -e '172\.17\.0\.1' | awk '{print $2}')
JAVA_VERSION=11
echo "export JAVA_VERSION=11" >> ~/.bashrc
JAVA_HOME="/usr/local/jdk-11.0.2"
echo "export JAVA_HOME=/usr/local/jdk-11.0.2" >> ~/.bashrc
SPARK_HOME="/usr/local/spark"
echo "export SPARK_HOME=/usr/local/spark" >> ~/.bashrc

#####################################################
####################################END variables
#####################################################

#####################################################
########################SET UP KUBERNETES
#####################################################

#initialize kubernetes on the master node
sudo kubeadm init --apiserver-advertise-address $MASTER_IP --pod-network-cidr=172.20.0.0/16

#make kube directory
mkdir -p $HOME/.kube
sudo cp  /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown shopuser:shopuser $HOME/.kube/config

#install network add-on. There are numerous options, so we're using Flannel for no particular reason
kubectl apply -f flannel.yml

#set up kubectl auto-completion
kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl > /dev/null

#set up metallb
#TODO: NEED TO FILL OUT

#####################################################
########################END KUBERNETES SETUP
#####################################################

#install remaining package for post_processing
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt-get install -y \
	python3-pip \
	git \
	libeigen3-dev \
	libfmt-dev ffmpeg \
	libsm6 \
	libxext6 \
	libboost-python1.71-dev \
	ros-noetic-cv-bridge \
	libboost-numpy1.71-dev \
	unzip
sudo sh -c 'echo "deb http://apt.llvm.org/focal/ llvm-toolchain-focal-17 main" >> /etc/apt/sources.list' && \
sudo sh -c 'echo "deb-src http://apt.llvm.org/focal/ llvm-toolchain-focal-17 main" >> /etc/apt/sources.list' && \
wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key| sudo apt-key add -
sudo apt-get update
sudo apt-get install -y \
    clang-17 \
    clangd-17 \
    clang-format-17 \
    clang-tidy-17 \
    clang-tools-17\
    clang-17-doc \
    libclang-common-17-dev \
    libclang-17-dev \
    libclang1-17 \
    software-properties-common \
    libgoogle-glog-dev \
    libgflags-dev \
    libatlas-base-dev \
    libsuitesparse-dev \
    libtbb-dev \
    libopenblas-dev \
    make \
    build-essential

sudo update-alternatives --install /usr/bin/cc cc /usr/bin/clang-17 100
sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang++-17 100
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
sudo apt-get update -y
sudo apt install -y \
        g++-13 \
        gcc-13 \
        gdb
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100 && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100

git clone https://ceres-solver.googlesource.com/ceres-solver && \
    cd ceres-solver && \
    sudo cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_EXAMPLES=OFF -DBUILD_BENCHMARKS=OFF -DBUILD_TESTING=OFF -DCMAKE_INSTALL_PREFIX=/usr/local . && \
    sudo make -j$(nproc) && \
    sudo make install

###################
#BEGIN Spark setup

cd $CURRENT_DIR
sudo mkdir -p "${JAVA_HOME}"
sudo chown -R shopuser:shopuser $JAVA_HOME
sudo chmod -R 777 $JAVA_HOME
tar xzf "${CURRENT_DIR}/openjdk-${JAVA_VERSION}.0.2_linux-x64_bin.tar.gz" -C "${JAVA_HOME}" --strip-components=1

sudo mkdir -p "${SPARK_HOME}"
sudo chown -R shopuser:shopuser $SPARK_HOME
sudo chmod -R 777 $SPARK_HOME
tar xf "${CURRENT_DIR}/apache-spark-3.4.2.tgz" -C "${SPARK_HOME}" --strip-components=1
echo 'export PATH="${SPARK_HOME}/bin/:${JAVA_HOME}/bin/:${PATH}"' >> ~/.bashrc
source ~/.bashrc

touch $SPARK_HOME/conf/spark-env.sh
SPARK_ENV="${SPARK_HOME}/conf/spark-env.sh"
echo "export JAVA_HOME=/usr/local/jdk-${JAVA_VERSION}.0.2" >> $SPARK_ENV
echo "export SPARK_MASTER_HOST=$MASTER_IP" >> $SPARK_HOME/conf/spark-env.sh

touch $SPARK_HOME/conf/slaves
echo "$MASTER_NAME" >> $SPARK_HOME/conf/slaves
for hpc_node in "${SLAVE_ARR[@]}"; do
    if [ $hpc_node -lt 10 ]; then
        hpc_node_formatted=$(printf "%02d" $hpc_node)
    else
        hpc_node_formatted=$hpc_node
    fi
    echo -e "slave$hpc_node_formatted" | tee -a $SPARK_HOME/conf/slaves
done

#bash $SPARK_HOME/sbin/start-all.sh

######END Spark setup
##########################

#install ray
cd $CURRENT_DIR
pip3 --disable-pip-version-check --no-cache-dir install -r requirements.txt
pip3 install bagpy==0.5 pyarrow==12.0.1 ray[default]==2.7.0
echo 'export PATH="/home/shopuser/.local/bin:/usr/.local/bin/:/usr/local/bin/:$PATH"' >> ~/.bashrc

echo "Run 'kubeadm token create --print-join-command' and then run the install_k8s_worker.sh script on your worker node to join the cluster"