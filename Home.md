Welcome to the installer wiki!

* [Installation notes for a remote prod server with deployment with capistrano](Install-prod-server)
* Installation notes for a local dev env to be deployed with capistrano


# Setup a new remote production server (e.g. on Gandi.net)

Server config:
 * 1Gb RAM
 * Ubuntu 22.04 (the installer failed with Ubuntu 24.04, but it might just be a python issue)

### create/update the ReverseDNS record for the subdomain: 
 E.g., in gandi.net>Domain names>yourDomain.ext>DNS records:
add the following record via the form, and/or check the IP address (here, for a subdomain):
```
subdomain	A	10800	00.000.00.000
```
### update the ssh fingerprint for the doe user and the destination domain:
```
ssh-keygen -f "/home/doe/.ssh/known_hosts" -R "subdomain.yourDomain.foo"
```

### Update the IP addr in config files (group_vars/all, hosts, )

### in installer/group_vars/all: set the group of the deploy user to sudo:
```
deploy_group: sudo
```
### in installer/group_vars/all: uncomment and set the domain var:
```
domain: subdomain.yourDomain.foo
```
### uncomment letsencrypt_email in the local config file and set its value:
```
letsencrypt_email: "contact@yourDomain.foo"
```
### create installer/hosts file with:
```
00.000.00.000 ansible_user=ubuntu ansible_ssh_extra_args='-o StrictHostKeyChecking=no' ansible_port=22
```
### on the remote host: create and setup a 2Gb swap file:
 - [ ] create the file:
```
sudo dd if=/dev/zero of=/mnt/2Gbfile.swap bs=1024 count=2097152
sudo chmod 600 /mnt/2Gbfile.swap
sudo mkswap /mnt/2Gbfile.swap
sudo swapon /mnt/2Gbfile.swap
echo '/mnt/2Gbfile.swap swap swap defaults 0 0' | sudo tee -a /etc/fstab
```
 - [ ] verification:
```
cat /proc/swaps
```
### install python3.13 on the remote server:
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.13
```

# SETUP DEPLOYMENT WITH CAPISTRANO

- [ ] IMPORTANT: should prefer rbenv to other ruby version managers, in order to be able to use the right version through `.ruby-version`, but the guidelines, so far, have only bee tested with rvm (bottom-line: keep rvm until you can shift to rbenv)

- [ ] run `rvm install "ruby-3.1.4"` (where 3.1.4 is the same as in `.ruby-version`), then `rvm use ".ruby-version"`