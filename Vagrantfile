Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # SSH as vagrant, enable root login, copy Vagrant key to root
  config.ssh.username = "vagrant"
  config.ssh.insert_key = false

  config.vm.provider "virtualbox" do |vb|
    vb.cpus = 2
    vb.memory = 2048
    vb.customize ["modifyvm", :id, "--firmware", "bios"]
  end

  # Common provisioning: allow root login
  config.vm.provision "shell", inline: <<-SHELL
    set -eux
    mkdir -p /root/.ssh
    cp /home/vagrant/.ssh/authorized_keys /root/.ssh/authorized_keys
    chown -R root:root /root/.ssh
    chmod 700 /root/.ssh
    chmod 600 /root/.ssh/authorized_keys
    sed -i 's/^#\\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
    sed -i 's/^#\\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config
    systemctl restart ssh
  SHELL

  # Jumpbox
  config.vm.define "jumpbox" do |vm|
    vm.vm.hostname = "jumpbox"
    vm.vm.network "private_network", ip: "192.168.56.10"
  end

  # Server (control plane)
  config.vm.define "server" do |vm|
    vm.vm.hostname = "server"
    vm.vm.network "private_network", ip: "192.168.56.11"
  end

  # Worker nodes
  config.vm.define "node-0" do |vm|
    vm.vm.hostname = "node-0"
    vm.vm.network "private_network", ip: "192.168.56.21"
  end

  config.vm.define "node-1" do |vm|
    vm.vm.hostname = "node-1"
    vm.vm.network "private_network", ip: "192.168.56.22"
  end
end
