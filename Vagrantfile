Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.hostname = "dev-vm"

  config.vm.provider "parallels" do |prl|
    prl.name = "dev-vm"
    prl.memory = 16384
    prl.cpus = 6
    prl.update_guest_tools = true

    # Resize disk to 128GB
    prl.customize ["set", :id, "--device-set", "hdd0", "--size", 131072]
  end

  # Let Vagrant generate inventory automatically
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ansible/playbook.yml"
    ansible.compatibility_mode = "2.0"
    ansible.become = true
    ansible.limit = "all"    
    ansible.verbose = "v"   # increase if debugging (vvv)
  end
end