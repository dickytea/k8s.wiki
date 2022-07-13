
In this step, we will be installing Kubernetes. Just like you did with Docker in the [prerequisites](https://www.cloudsigma.com/how-to-install-and-use-kubernetes-on-ubuntu-20-04/#prereq), you must run the commands in both nodes to install Kubernetes. Use ssh to login into both nodes and proceed. You will start by installing the apt-transport-https package which enables working with http and https in Ubuntu’s repositories. Also, install curl as it will be necessary for the next steps. Execute the following command:

sudo apt install apt-transport-https curl
sudo apt install apt-transport-https curl

Then, add the Kubernetes signing key to both nodes by executing the command:

Turn off swap
swapoff -a && sysctl -w vm.swappiness=0

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add

Next, we add the Kubernetes repository as a package source on both nodes using the following command:

echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list
sudo mv ~/kubernetes.list /etc/apt/sources.list.d
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list
sudo mv ~/kubernetes.list /etc/apt/sources.list.d

After that, update the nodes:

sudo apt update
