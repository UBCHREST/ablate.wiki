# macRunner
The setup required to run a Mac as a GitHub runner for CHREST

## Setup
1. Install [colima](https://github.com/abiosoft/colima) and docker for Mac using [Homebrew](https://brew.sh/).  This only needs to be done once.
   ```bash
   brew install colima
   brew install docker docker-compose
   # follow the on screen instructions for docker-compose

   brew install docker-buildx
   # Follow the caveats mentioned in the install instructions for buildx
   ```
 
2. Start Colima with increased parameters
   ```
   # starts colima with 4 cores, 12 GB of memory, and 300GB of disk space
   colima start --cpu 4 --memory 12 --disk 300 --network-driver slirp
   ```

3. Start the service for both arm and x86_64
```bash
docker run -d --restart always --name GitHub-runner-00 \
  -e RUNNER_NAME="chrest-runner-jarvis-00" \
  -e ACCESS_TOKEN="ADD-ACCESS_TOKEN" \
  -e RUNNER_SCOPE="org" \
  -e ORG_NAME="UBCHREST" \
  -e LABELS="arm64" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --platform linux/arm64 \
  myoung34/github-runner:latest

docker run -d --restart always --name GitHub-runner-01 \
  -e RUNNER_NAME="chrest-runner-jarvis-01" \
  -e ACCESS_TOKEN="ADD-ACCESS_TOKEN" \
  -e RUNNER_SCOPE="org" \
  -e ORG_NAME="UBCHREST" \
  -e LABELS="arm64" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --platform linux/arm64 \
  myoung34/github-runner:latest
```  
See [Create GitHub personal access token](https://github.com/myoung34/docker-github-actions-runner#create-github-personal-access-token) for creating a PAT.

# Linux NVIDIA GPU Jetson Orin Nano

## Setup
0. Setup the Jetson Orin Nano to boot from the SSD (https://www.youtube.com/watch?v=Ucg5Zqm9ZMk)

0. Install the latest version of [Docker](https://docs.docker.com/engine/install/ubuntu/)

1. [Setup Docker to run without sudo/root.](https://docs.docker.com/engine/install/linux-postinstall/)

2. Setup Ubuntu to auto-mount SSD in ```Disks```

    ![image](https://github.com/UBCHREST/ablate/assets/75279702/05b39d72-b693-4d65-acf3-802470522c70)


3. Set Nvidia as the [default docker runtime](https://medium.com/@jgleeee/building-docker-images-that-require-nvidia-runtime-environment-1a23035a3a58)
  
    /etc/docker/daemon.json
    ```json
    {
      "data-root": "/mnt/docker-storage",
      "default-runtime": "nvidia",
      "runtimes": {
          "nvidia": {
              "path": "nvidia-container-runtime",
              "runtimeArgs": []
          }
      }
    }
    ```

4. Install [NVIDIA Container Toolkit](https://github.com/NVIDIA/nvidia-docker)

5. (Optional) Test the configuration with [L4T](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/l4t-jetpack) without the runtime specifically set.