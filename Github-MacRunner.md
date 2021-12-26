# macRunner
The setup required to run a Mac as a GitHub runner for CHREST

## Setup
1. Install DockerDesktop for Mac

2. Increase the system resources allocated to docker
  - Memory > 8GB
  - Swap > 4 GB
  - Disk image size > 320 GB

3. Start the service for both arm and x86_64
```bash
docker run -d --restart always --name github-runner \
  -e RUNNER_NAME_PREFIX="chrest-runner" \
  -e RUNNER_TOKEN="ADD-RUNNER-TOKEN" \
  -e RUNNER_SCOPE="org" \
  -e ORG_NAME="UBCHREST" \
  -e LABELS="arm64" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --platform linux/arm64 \
  myoung34/github-runner:latest

docker run -d --restart always --name github-runner \
  -e RUNNER_NAME_PREFIX="chrest-runner" \
  -e RUNNER_TOKEN="ADD-RUNNER-TOKEN" \
  -e RUNNER_SCOPE="org" \
  -e ORG_NAME="UBCHREST" \
  -e LABELS="x64" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --platform linux/amd64 \
  myoung34/github-runner:latest
```  
