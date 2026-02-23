 git clone https://github.com/chef/bento.git

bento build \
    --only=parallels-iso.vm \
    --gui \
    --vars disk_size=131072 \
    os_pkrvars/ubuntu/ubuntu-24.04-aarch64.pkrvars.hcl


## export VM as a box (untested)
vagrant package --output ubuntu-24.04-gnome-aarch64.box
vagrant box add ubuntu-24.04-gnome-aarch64 ubuntu-24.04-gnome-aarch64.box --provider parallels
vagrant box list
