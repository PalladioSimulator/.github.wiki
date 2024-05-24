# Overview on CI/CD Infrastructure
The infrastructure providing the means to do continuous integration (CI) and continuous deployment (CD) consists of the core components shown in the overview in the following figure.

<img src="https://github.com/PalladioSimulator/.github/assets/58919977/8e69309f-1a4b-4c61-bb9d-77af677f3f1f" width="500" height="500">

* All repositories from the Palladio-Simulator organization are built using our self-hosted runners.
* All repositories from the MDSD-Tools organization are built using GitHub-hosted runners.
## Self-Hosted GitHub Runner
* Hosted on bwCloud
* 4 VMs running the GitHub Actions Service
* Run a minimal graphical user interface (required for tycho-surefire UI tests)
* Run Maven 3.8.7 and Java 17
### Set up
1. Create VM in bwCloud
    * Ubuntu 22.04
    * M1.large
    * 60 gb Disk (hard coupled with the vm)
1. Run [script](https://svnserver.informatik.kit.edu/i43/svn/code/Build/GitHubActionRunner/init_github_runner.sh) to install all necessary dependencies
1. Install [Maven 3.8.7](https://tecadmin.net/how-to-install-apache-maven-on-ubuntu-22-04/)
1. Install [Java 17](https://tecadmin.net/how-to-install-java-on-ubuntu-22-04/)
1. Start docker
    * `sudo usermod -aG docker $USER`
    * `newgrp docker`
1. Restart VM
1. In the GitHub Organization:
    * Go to 'Settings' -> 'Actions' -> 'Runner'
    * Click 'New runner'
    * Follow directions
1. To start the runner as a service, run:
```
sudo ./svc.sh install
sudo ./svc.sh start
```