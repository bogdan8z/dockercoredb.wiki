### Setup docker for local development (Windows)

_Without using Docker Desktop_
1. Install the Oracle VM VirtualBox Manager from https://www.virtualbox.org/
2. Install server and client binaries https://docs.docker.com/engine/install/binaries/#install-server-and-client-binaries-on-windows and follow the steps from there:
     * a. download the latest docker engine version from  https://download.docker.com/win/static/stable/x86_64
     * b. run in PowerShell (as admin):
         * i. >Expand-Archive /path/to/<FILE>.zip -DestinationPath $Env:ProgramFiles
         * ii. >&$Env:ProgramFiles\Docker\dockerd --register-service
         * iii. >Start-Service docker
3. After installation is done run in cmd (as admin): >net start docker
4. Download docker machine from https://github.com/docker/machine/releases for example  https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-Windows-x86_64.exe and then rename it to docker-machine and copy it to C:\Program Files\Docker
5. Install the "default" machine in oracle VM manager: go to C:\Program Files\Docker and run >docker-machine create -d virtualbox --virtualbox-no-vtx-check  default
6. Inside C:\Program Files\Docker\cli-plugins you can find docker-compose.exe: move it to the upper folder
7. Optional: add C:\Program Files\Docker to the Path in Windows Environment Variables → System variables
