# How to install MyCC

Visit the MyCC page on SourceForge for more details [MyCC](https://sourceforge.net/projects/sb2nhri/files/MyCC/).<br>

To install MyCC, you have two options:

### 1. Using a Virtual Machine:<br>

Download and install VirtualBox from [VirtualBox](https://www.virtualbox.org/) or [VMware](http://www.vmware.com/tw) from VMware.<br>
Download and Import the MyCC.ova file into your virtual machine software.<br>

### 2. Using Docker:<br>

Install Docker on your system. Instructions can be found on the Docker website.<br>
Run the following commands in your terminal:<br>
Pull the Docker image: 
```sh
$ docker pull 990210oliver/mycc.docker:v1
```

Run MyCC in a Docker container: <br>
```sh
$ docker run [options] 990210oliver/mycc.docker:v1 /bin/bash
```


Read the README or INSTALLATION files within the extracted folder for specific installation instructions, as these will provide detailed steps and any dependencies required for MyCC.<br>

For the exact commands and dependencies, refer to the installation guide provided with the downloaded files, as the process might vary based on your operating system and environment setup.<br>

For more detailed instructions, please visit the MyCC page on SourceForge directly: [MyCC on SourceForge](https://sourceforge.net/projects/sb2nhri/files/MyCC/).