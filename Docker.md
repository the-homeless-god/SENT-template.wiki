## All information about Docker usage

### Running the project with Docker & Docker Compose

```shell
npm install

docker-compose pull 9e3u2f0b1/sent-template:latest
docker-compose up
```

Open up [localhost:3000](http://localhost:3000) and start clicking around.

#### Docker scripts

```shell

# will build and deploy container locally
sh scripts/docker-local-build-and-deploy.sh

# will build and publish container to registry
sh scripts/docker-local-build-and-publish.sh

# will remove all containers & images
sh scripts/docker-remove-all
```

### Triggers to deploy

[Push trigger](https://github.com/Zimtir/SENT-template/blob/master/.github/workflows/push.yml)

_Provides automatic deploy to Docker Hub on each push to master_

**Note:**

_You need provide and fill in **DOCKER_USERNAME** and **DOCKER_PASSWORD** to [Secrets](https://github.com/Zimtir/SENT-template/settings/secrets)
_

Deploy to [Docker Hub](https://hub.docker.com/repository/docker/9e3u2f0b1/sent-template) will not work without these secrets

### Useful links

- [Docker Hub](https://hub.docker.com/repository/docker/9e3u2f0b1/sent-template)
- [Push trigger](https://github.com/Zimtir/SENT-template/blob/master/.github/workflows/push.yml)
- [Secrets](https://github.com/Zimtir/SENT-template/settings/secrets)
