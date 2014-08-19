# Install Dokku using Vagrant

### Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

### Download and install [Vagrant](http://www.vagrantup.com/downloads.html)

### Download Dokku (latest stable)

```
wget https://github.com/progrium/dokku/archive/master.zip
```

### Setup SSH hosts

/etc/hosts

```
10.0.0.2 dokku.me
```

### Setup SSH Config

~/.ssh/config
```
Host dokku.me
    Port 2222
```

### Create VM

Optional ENV arguments are `BOX_NAME`, `BOX_URI`, `BOX_MEMORY`, `DOKKU_DOMAIN`, and `DOKKU_IP`.

```
vagrant up
```

### Add SSH key to Dokku

Using `sshcommand acl-add <user> <ssh-key-name>`, e.g.:

```
cat ~/.ssh/id_rsa.pub | ssh -i ~/.vagrant.d/insecure_private_key vagrant@dokku.me "sudo sshcommand acl-add dokku progrium"
```

You are now ready to deploy an app or install plugins.

For a different, complete, example see https://github.com/RyanBalfanz/dokku-vagrant-example.