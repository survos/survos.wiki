# After initial setup
## 1. User Management
`Users in Dokku are managed via the ~/dokku/.ssh/authorized_keys file. It is highly recommended that you follow the steps below to manage users on a Dokku server.`
### 1-1. Listing SSH keys
```sh
dokku ssh-keys:list
# return: SHA256:bBx54JmGtu/yUgrfijuyUJG5ya4K9wkA6O7HAvPVsCA NAME="admin" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"
as you can see there is only 1 key with named 'admin'
```
### 1-2. Adding SSH keys
https://dokku.com/docs/deployment/user-management/?h=user#adding-ssh-keys
```sh
# on dokku server
dokku ssh-keys:add KEY_NAME path/to/id_rsa.pub
```
`Alternatively, Admin users and root can add keys remotely by specifying the dokku bin on their ssh command:`
```sh
# on your machine
cat ~/.ssh/id_rsa.pub | ssh root@ssh.survos.com dokku ssh-keys:add NAME (I gave id_rsa.pub)
# will prompt asking password which is:
root@ssh.survos.com password:
password: `xrcqKcpbFkXHfeCaJwjb`
# testing on dokku server
dokku ssh-keys:list
# return 
`SHA256:bBx54JmGtu/yUgrfijuyUJG5ya4K9wkA6O7HAvPVsCA NAME="admin" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"
SHA256:kL23D90EfIEhFApdID/+gxYcBViDcDFbpQj24q0mMUw NAME="id_rsa.pub" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"`
```

## 2. Deploying an Application
`Once you have configured Dokku with at least one user, you can deploy applications using git push. To quickly see Dokku deployment in action`
```sh
# in this example I am using 
micro-datatables.git
# clone project
git clone git@github.com:survos/micro-datatables.git
cd micro-datatables
```
Add Procfile and nginx configs since its php see [initial setup ](https://github.com/survos/survos/wiki/Initial-setup#31-project-setup-create-procfile-and-nginxconf-for-64-demo-project)
```sh
git status
# return
	Procfile
	fpm_custom.conf
	heroku-nginx.conf
# add git remote
git remote add dokku dokku@ssh.survos.com:micro-datatables
# commit 
git add . && git commit -m "dokku"
# push
git push dokku main
# https://micro-datatables.survos.com/ is online
```