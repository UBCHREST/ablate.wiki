# macRunner
The setup required to run a Mac as a GitHub runner for CHREST

## Setup
1. Install DockerDesktop for Mac

2. Start the service
```bash
docker run -d --restart always --name github-runner \
  -e RUNNER_NAME_PREFIX="chrest-runner" \
  -e RUNNER_TOKEN="ADD-RUNNER-TOKEN" \
  -e RUNNER_SCOPE="org" \
  -e ORG_NAME="UBCHREST" \
  -e LABELS="arm64" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  myoung34/github-runner:latest
```  
