Welcome to the krypto wiki!
# Introduction
* The goal is to create a react based application and apply web 3.0 standards
* I will try to maintain this wiki page documenting the steps
* I am following a tutorial which can be found on Youtube [here](https://youtu.be/Wn_Kb3MR_cU)
# Setup
* I created a virtual machine using virtual box and installed a stable Ubuntu distribution.
* I create a new repository on this github account and updated my local configs to point to it

Git config after all the setup is done.

`[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
[remote "origin"]
        url = ssh://git@github.com/iam-gage/krypto
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
        remote = origin
        merge = refs/heads/main
[branch "setup"]
        remote = origin
        merge = refs/heads/setup
`

ssh key was generated using ssh key gen
Once this key was generated, I copied the public get from ~/.ssh/id_rsa.pub into my github deploy settings under a newly created key.

This allows me to do passwordless pulls and pushes.  All repository authentications are done via ssh.

## Installing  and running REACT was done following all tutorial steps
![](https://github.com/iam-gage/krypto/blob/7256d216d957f0586ba3d09be80ead254f6d201c/screenshots/Screenshot%20from%202022-01-12%2000-24-09.png)





