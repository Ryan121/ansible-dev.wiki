Configure NVIDIA GPU

Navigate to the AWS portal and the EC2 page, press launch instances.
Add a VM/server name, select an ubuntu 22.04 image, on instance type select g5.2xlarge (8vCPU, 32GB RAM).
Create a key pair and download it.
Edit SSH traffic to only allow traffic from your IP range.
This method needs a public ip address set!
Allocate a 128-256GB EBS SSD, but this can be dynamically increased if you need it.
Press launch instance.
Configure GUI & access for VM

Firstly, configure the VMs security group to allow RDP access (port 3389). Enable SSH (22) as well if it is not already defined. To do this, navigate to the ec2 console and check the ec2 instance you just created. Select 'security groups', and then select the instances security group (e.g. sg-XXXXXX-launch-wizard-X). Select 'edit inbound rules' and then 'add rule'. In the new row in 'type' insert RDP, this should then return a suggested RDP setup, select this and the port number will automatically fill. Copy the IP settings from the SSH row and press 'save rules'.
Use the SSH key to access the VM - First navigate to the directory where your SSH key is and ensure it has the correct permissions by running the command "chmod 400 'name_of_ssh_key' ". Then, go to the EC2 page & check your instances checkbox > Click Connect >SSH client tab > & copy the ssh command (like ssh -i "NTNT-2147-test.pem" [ubuntu@ec2-18-130-74-31.eu-west-2.compute.amazonaws.com](mailto:ubuntu@ec2-18-130-74-31.eu-west-2.compute.amazonaws.com)) > Run the command in your terminal in the same dir as your key.
Run the following command in the VMs Terminal:
sudo apt-get update -y
sudo apt-get install lxde -y
sudo apt-get install xrdp -y (installs remote desktop connection package)
sudo ufw allow 3389 (make sure the firewall allows rdp port)
sudo passwd ubuntu (Set a password for ubuntu user which uses for connect using Remote Desktop)
      4.  Access the server via the IP using Remote Desktop Connection in Windows or an equivalent solution in Linux.

Install browser - chrome

wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt --fix-broken install -y (run this if broken install errors are returned after the last command is run)
google-chrome-stable (run from the terminal)
Install python packages & aws cli

Open a LXTerminal & start going through the following commands.

sudo apt-get update -y
sudo apt-get install -y python3-venv python3-pip
sudo apt install -y awscli python3-tk
A forced restart will be required, accept this. Reconnect to your instance.

Configure NVIDIA GPU usage

Install CUDA Toolkit

Install CUDA for amd64 ubuntu 22.04 Linux via a local install by running the following commands (https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_local). 
I found I had to change the default permissions of the key generated in the /usr/share/keyrings/nvidia* file
For brevity, run the following commands:

wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin
sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/12.4.1/local_installers/cuda-repo-ubuntu2204-12-4-local_12.4.1-550.54.15-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2204-12-4-local_12.4.1-550.54.15-1_amd64.deb
sudo cp /var/cuda-repo-ubuntu2204-12-4-local/cuda-*-keyring.gpg /usr/share/keyrings/
I found I had to grant the correct permissions to the keyrings files as root didn't always have permission to read them
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-4
A forced restart will be required, accept this. Reconnect to your instance.

sudo apt-get install -y nvidia-driver-550
A forced restart will be required, accept this. Reconnect to your instance.

Open the .bashrc file and add the following lines:

Use: sudo vim .bashrc

Go to the bottom of the file. Press i (for insert), paste the 2 lines below in, press ESC, then insert :wq! to save and exit the vim editor.

export PATH=/usr/local/cuda-12.4/bin:${PATH}
export LD_LIBRARY_PATH=/usr/local/cuda-12.4/lib64:$LD_LIBRARY_PATH
Manually reboot the VM (NOTE: after doing a full reboot (i.e. stop and start) the public IP address will have changed. Go to the ec2 console and check what the new IP is and use this for new RDP sessions).

To do this use: sudo reboot (wait for a few minutes)

Install CUDAnn:

Install CUDAnn for amd64 ubuntu 22.04 Linux via a local install by running the following commands (https://developer.nvidia.com/cudnn-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_local). 
For brevity, run the following commands:

wget https://developer.download.nvidia.com/compute/cudnn/9.1.1/local_installers/cudnn-local-repo-ubuntu2204-9.1.1_1.0-1_amd64.deb
sudo dpkg -i cudnn-local-repo-ubuntu2204-9.1.1_1.0-1_amd64.deb
sudo cp /var/cudnn-local-repo-ubuntu2204-9.1.1/cudnn-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cudnn-cuda-12
sudo reboot
Configure NVIDIA Container Toolkit & Docker

Install Docker (https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
Install Container Toolkit and configure for Docker (https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#installing-with-apt) 
For brevity, run the following commands:

Install docker:

Copy & paste un-tabbed block in below in a single go.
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

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli [containerd.io](http://containerd.io/) docker-buildx-plugin docker-compose-plugin

Add user to docker group:

sudo apt-get update
sudo usermod -aG docker $USER
Log out & Log back in (sudo pkill -u $USER)
sudo systemctl restart docker
Check permissions by running 'docker ps'. If successful, the command should return the headers for the container params.
Install nvidia container toolkit:

sudo apt-get update

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
nvidia-ctk runtime configure --runtime=docker --config=$HOME/.config/docker/daemon.json
sudo systemctl restart docker ('docker' may be docker.service or snap.docker.dockerd.service - to find out run: sudo systemctl list-units --type=service)
sudo nvidia-ctk config --set [nvidia-container-cli.no](http://nvidia-container-cli.no/)-cgroups --in-place
sudo reboot
Ensure containers can be run in rootless mode with NVIDIA toolkit:

sudo vim /etc/nvidia-container-runtime/config.toml
If 'no-cgroups' is set to true then edit the file and set this parameter to false.
Validate Installs

Run the following commands to ensure the install packages have been installed successfully with compatible versions.

nvidia-smi -This command checks if the CUDA drivers have been installed and if the versions are compatible with the OS. If the command is successful, it also returns the running processes on the GPU with their memory profiles visible (should be empty).
nvcc --version - Checks the compiler version & it is installed/accessible.
If these return successfully, then the necessary tools have been installed and configured. You can now utilise the VM's GPU for Image vectorisation or facial comparison jobs. These containers will automatically pick up the configured GPU during building via installer and the images will be built with the necessary base image & packages for GPU utilisation. 

When standing up the stack with either of these containers running, run 'nvidia-smi' and you should see processes & GPU memory utilisation for processes spawned by the containers as the models are loaded into memory. If you do not see this, then the models will use the CPU.


Potential Configuration Errors

Followed the steps but still running into issues? If so, please see some of the points below as maybe your error has been seen before when someone else has been trying to configure a GPU box.

"Failed to initialize NVML: Unknown Error"
If the validation commands above have worked but your containers targeting the GPU cannot see the GPU (check by running nvidia-smi from within the container) and returns the above error code, then there is likely an issue with the docker control (cgroups) groups configuration. 

To check, run the command with your preferred text editor (vim in this case): sudo vim /etc/nvidia-container-runtime/config.toml. Ensure the setting 'no-cgroups' is set to false.