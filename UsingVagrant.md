~/.ssh/config

    Host dokku.me
        Port 2222

Uploading key

    cat ~/.ssh/id_rsa.pub | ssh vagrant@dokku.me "sudo gitreceive upload-key progrium"