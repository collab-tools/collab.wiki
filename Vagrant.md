# Vagrant

Vagrant allows developers to have consistent development environments. Consider using this for a quick setup, or if you simply don't want to pollute your existing dev environment with the services required for this project.

### NOTE!

- This exact `Vagrantfile` is untested in the sense that I haven't used it to provision an environment from scratch. It does contain the commands I ran when setting up my environment manually. If it doesn't work, it should get you 90% of the way there at least. Please update this page when you've verified that it works!
- Those leaning towards team Docker should feel free to dockerize this setup!
- Yes, I know ubuntu/trusty64 isn't the latest LTS right now. It was just what I had installed at the time. 😛 

### Prerequisites

There are a couple of prerequisites to be installed first:

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads) - or `brew cask install virtualbox`
- [Vagrant](https://www.vagrantup.com/downloads.html) - or `brew cask install vagrant`

### Set up directory structure

The following directory structure is assumed, where all the collab-tools repositories are siblings to your `Vagrantfile`. The name of the parent directory does not matter.

The contents of `Vagrantfile` can be found at the bottom of this page.

```
▾ collab-tools/
  ▸ collab/
  ▸ collab-db-application/
  ▸ collab-db-logging/
  ▸ collab-dashboard/
  ▸ collab-analytics/
  ▸ Vagrantfile
```

### Provision Vagrant

Run `vagrant up` to start provisioning Vagrant.

This would be a good time to take a tea / coffee break / or lunch. It will take around 30 minutes if you are setting it up for the first time. Subsequent runs will not require the lengthy installation process again.

### Using Vagrant

Run `vagrant ssh` to SSH into your VM. You might be prompted for your password in order to mount the shared folders.

The shared folders are located in `/vagrant`. Proceed to carry on with setting up your local configuration, as outlined in the readme.

### Additional info

Vagrant automatically syncs your the project folder into the virtual machine, so you can continue using your favourite editor on your machine and run the web application inside the VM.

You can stop the vagrant VM with `vagrant halt`

and start it up again (fast startup after the initial run) with `vagrant up`

### Vagrantfile

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure(2) do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://atlas.hashicorp.com/search.
  config.vm.box = "ubuntu/trusty64"

  # Disable automatic box update checking. If you disable this, then
  # boxes will only be checked for updates when the user runs
  # `vagrant box outdated`. This is not recommended.
  config.vm.box_check_update = false

  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  config.vm.network "forwarded_port", guest: 8080, host: 8080

  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  config.vm.network "private_network", ip: "100.168.1.100"

  # Share an additional folder to the guest VM. The first argument is
  # the path on the host to the actual folder. The second argument is
  # the path on the guest to mount the folder. And the optional third
  # argument is a set of non-required options.
  # config.vm.synced_folder "../data", "/vagrant_data"
  config.vm.synced_folder "./", "/vagrant", type: "nfs" 

  # Use host's SSH key (be sure to enable the forwarding agent on the host)
  # Make sure your ssh key is added to your agent.
  # On OSX: `ssh_add` or `ssh_add <path_to_private_key>`
  config.ssh.forward_agent = true

  # To run tests, machine needs enough memory so that background services 
  # don't get killed during testing
  config.vm.provider "virtualbox" do |v|
    v.memory = 1024
    v.cpus = 2
  end

  config.vm.provision "shell", privileged: false, inline: <<-SHELL
    sudo apt-get update
    sudo apt-get install -y build-essential software-properties-common git

    # Install MariaDB (specific for a ubuntu/trusty64 box)
    # root password: 12341234
    sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
sudo add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://sgp1.mirrors.digitalocean.com/mariadb/repo/10.1/ubuntu trusty main'
    sudo apt-get update
    export DEBIAN_FRONTEND=noninteractive
    debconf-set-selections <<< 'mariadb-server mysql-server/root_password password 12341234'
    debconf-set-selections <<< 'mariadb-server mysql-server/root_password_again password 12341234'
    sudo apt-get install -y mariadb-server

    # Create databases
    mysql -u root -p12341234 -e "CREATE DATABASE collab;"
    mysql -u root -p12341234 -e "CREATE DATABASE collab_logging;"

    # Install node LTS using the n version manager
    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    sudo apt-get install -y nodejs
    sudo npm install -g n
    sudo n lts

    # Install collab-db-logging as npm local module
    cd /vagrant/collab-db-logging
    npm install
    sudo npm link

    # Install collab-db-application as npm local module
    cd /vagrant/collab-db-application
    npm install
    sudo npm link

    # Install collab-analytics as npm local module
    cd /vagrant/collab-analytics
    sudo npm link collab-db-logging collab-db-application
    npm install
    sudo npm link
    
    # Install collab
    cd /vagrant/collab
    sudo npm link collab-analytics collab-db-application
    npm install

    cp /vagrant/collab/config/_local-template.json /vagrant/collab/config/local-dev.json
  SHELL
end

```