Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu-24.04-aarch64-local"
  config.vm.hostname = "dev-vm"
  config.vm.network "private_network", ip: "192.168.56.10"

  config.vm.provider "parallels" do |prl|
    prl.name = "dev-vm"
    prl.memory = 16384
    prl.cpus = 6
    prl.update_guest_tools = true
    prl.linked_clone = false
  end

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ansible/playbook.yml"
    ansible.compatibility_mode = "2.0"
    ansible.verbose = "vvv"
  end
end