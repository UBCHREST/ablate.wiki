# macRunner
The setup required to run a Mac as a GitHub runner for CHREST

## Setup
1. Install [colima](https://github.com/abiosoft/colima) and docker for Mac using homebrew 
   ```bash
   brew install docker docker-compose
   mkdir -p ~/.docker/cli-plugins
   ln -sfn /opt/homebrew/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose
   ```
  
2. Increase the system resources allocated to docker
  - Memory > 8GB
  - Swap > 4 GB
  - Disk image size > 320 GB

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