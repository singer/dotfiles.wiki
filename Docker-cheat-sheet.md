### Build image with specific tag
`docker build . -t vtrunkd-base`

### Docker build args and rebuild
`docker build . -t test1 --no-cache --build-arg GITHUB_SSH_KEY=/home/singer/.ssh/phantom_id_rsa`
