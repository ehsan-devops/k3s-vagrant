# Vagrantfile
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  # Common config for all nodes
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 4096
    vb.cpus = 4
  end

  # Control plane node
  config.vm.define "k3s-server" do |server|
    server.vm.hostname = "k3s-server"
    server.vm.network "private_network", ip: "192.168.56.10"

    server.vm.provision "shell", inline: <<-SHELL
      set -e

      curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
        --node-ip=192.168.56.10 \
        --advertise-address=192.168.56.10 \
        --write-kubeconfig-mode=644" sh -

      sudo cp /var/lib/rancher/k3s/server/node-token /vagrant/node-token
      sudo cp /etc/rancher/k3s/k3s.yaml /vagrant/kubeconfig.yaml

      sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/kubeconfig.yaml
    SHELL
  end

  # Worker node 1
  config.vm.define "k3s-agent-1" do |agent|
    agent.vm.hostname = "k3s-agent-1"
    agent.vm.network "private_network", ip: "192.168.56.11"

    agent.vm.provision "shell", inline: <<-SHELL
      set -e

      while [ ! -f /vagrant/node-token ]; do
        echo "Waiting for K3s server token..."
        sleep 5
      done

      curl -sfL https://get.k3s.io | K3S_URL="https://192.168.56.10:6443" \
        K3S_TOKEN="$(cat /vagrant/node-token)" \
        INSTALL_K3S_EXEC="agent --node-ip=192.168.56.11" sh -
    SHELL
  end

  # Worker node 2
  config.vm.define "k3s-agent-2" do |agent|
    agent.vm.hostname = "k3s-agent-2"
    agent.vm.network "private_network", ip: "192.168.56.12"

    agent.vm.provision "shell", inline: <<-SHELL
      set -e

      while [ ! -f /vagrant/node-token ]; do
        echo "Waiting for K3s server token..."
        sleep 5
      done

      curl -sfL https://get.k3s.io | K3S_URL="https://192.168.56.10:6443" \
        K3S_TOKEN="$(cat /vagrant/node-token)" \
        INSTALL_K3S_EXEC="agent --node-ip=192.168.56.12" sh -
    SHELL
  end
end
