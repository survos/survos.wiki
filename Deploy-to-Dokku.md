# DOKKU
## User management
```sh
When pushing to Dokku, SSH key-based authorization is the preferred authentication method, for ease of use and increased security. 
```
## ADDING SSH KEY 
https://dokku.com/docs/deployment/user-management/#adding-ssh-keys


## FOR 64-demo project
Within a repository you want to deploy, add a dokku remote (https://dokku.com/docs/deployment/remote-commands/)


```sh
# from your local machine
# the remote username *must* be dokku or pushes will fail
cd 64-demo
git add dokku dokku@ssh.survos.com:64-demo.survos.com
git push dokku main
```
https://dokku.com/docs/deployment/application-deployment/

## any error
```sh
make sure ENV variables all set
```