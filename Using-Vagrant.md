~/.ssh/config

    Host dokku.me
        Port 2222

Uploading key

    cat ~/.ssh/id_rsa.pub | ssh -i ~/.vagrant.d/insecure_private_key vagrant@dokku.me "sudo sshcommand acl-add dokku progrium"

For a different, complete, example see https://github.com/RyanBalfanz/dokku-vagrant-example.