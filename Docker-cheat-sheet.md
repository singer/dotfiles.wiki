### Run bash inside built image
`docker run -it phau/img-vtrunkd-base:test /bin/bash -c '/bin/bash -l'`

### Build image with specific tag
`docker build . -t vtrunkd-base`

### Docker build args and rebuild
`docker build . -t test1 --no-cache --build-arg GITHUB_SSH_KEY=/home/singer/.ssh/phantom_id_rsa`
