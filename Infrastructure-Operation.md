# Overview on CI/CD Infrastructure
The infrastructure providing the means to do continuous integration (CI) and continuous deployment (CD) consists of the core components shown in the overview in the following figure.

<img src="https://github.com/PalladioSimulator/.github/assets/58919977/8e69309f-1a4b-4c61-bb9d-77af677f3f1f" width="500" height="500">

* All repositories from the Palladio-Simulator organization are built using our self-hosted runners.
* All repositories from the MDSD-Tools organization are built using GitHub-hosted runners.
## Self-Hosted GitHub Runner
* Hosted on bwCloud
* 2 VMs running the GitHub Actions Service
* Run a minimal graphical user interface (required for tycho-surefire UI tests)
* Run Maven 3.9.X and Java 21
### Set up
1. Create VM in bwCloud
    * Ubuntu 24.04
    * p1.small
    * 20 gb Disk (hard coupled with the vm)
2. Run [script](https://svnserver.informatik.kit.edu/i43/svn/code/Build/GitHubActionRunner/init_github_runner.sh) to install all necessary dependencies
3. Restart VM
4. In the GitHub Organization:
    * Go to 'Settings' -> 'Actions' -> 'Runner'
    * Click 'New runner'
    * Follow directions
5. To start the runner as a service, run:
```
sudo ./svc.sh install
sudo ./svc.sh start
```
or follow the instructions in the github documentation.