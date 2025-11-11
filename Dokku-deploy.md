# After initial setup
## 1. User Management
`Users in Dokku are managed via the ~/dokku/.ssh/authorized_keys file. It is highly recommended that you follow the steps below to manage users on a Dokku server.`
### 1-1. Listing SSH keys
```sh
dokku ssh-keys:list
# return: SHA256:$$$ NAME="admin" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"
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
password: ###
# testing on dokku server
dokku ssh-keys:list
# return 
`SHA256:$$$ NAME="admin" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"
SHA256:$$$ NAME="id_rsa.pub" SSHCOMMAND_ALLOWED_KEYS="no-agent-forwarding,no-user-rc,no-X11-forwarding,no-port-forwarding"`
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
## 3. Persistent volumes
The preferred method to mount external containers to a Dokku managed container, is to use the Dokku storage plugin.
```sh
storage:ensure-directory [--chown option] <directory>  # Creates a persistent storage directory in the recommended storage path
storage:list <app> [--format text|json]                # List bind mounts for app's container(s) (host:container)
storage:mount <app> <host-dir:container-dir>           # Create a new bind mount
storage:report [<app>] [<flag>]                        # Displays a checks report for one or more apps
storage:unmount <app> <host-dir:container-dir>         # Remove an existing bind mount
```
### For example
On dt-demo project
```sh
# check storage list
dokku storage:list 

# add data volume
dokku storage:mount md /mnt/volume-1/project-data/musdig/data:/app/data

# from local dir showcase, project show
dokku storage:mount /mnt/volume-1/project-data/show/data:/app/data

# add cache volume
dokku storage:mount pgsc /mnt/volume-1/project-data/:/app/public/media/cache
# you can check
dokku storage:report dt-demo
=====> dt-demo storage information
       Storage build mounts:
       Storage deploy mounts:         -v /mnt/volume-1/project-data/:/app/public/media/cache
       Storage run mounts:            -v /mnt/volume-1/project-data/:/app/public/media/cache
```
# Creating storage directories[¶](https://dokku.com/docs/advanced-usage/persistent-storage/#creating-storage-directories) 
A storage directory can be created with the storage:ensure-directory command. This command will create a subdirectory - and prepare it for use with an app.
```
dokku storage:mount  /mnt/volume-1/project-data/pgsc/cache:/app/public/media/cache

dokku storage:mount  /mnt/volume-1/project-data/pgsc/uploads:/app/public/uploads

dokku storage:ensure-directory pgsc
```
But its not working sometimes. Use this if not working, log in as root
```
ssh root@dokku.survos.com
chown -R 32767:32767 /mnt/volume-1/project-data/pgsc
```

