## Development Machine Setup:



### Vagrant file:

`Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|`
  `config.vm.box = "onozaty/redmine-3.2"`
  ``
  `config.vm.provider "virtualbox" do |vb|`
     `# Show the VM GUI when it starts`
     `#vb.gui = true  `
     `# Total allocated memory`
     `vb.memory = "1024"`
  `end`
  ``
  `#######  Development Machine  ########`
  `config.vm.define :rails do |build_config|`
    `build_config.vm.hostname = "rails"`
    `build_config.vm.network :private_network,`
                            `:ip => "192.168.33.15"`
    `#build_config.vm.provision "puppet" do |puppet|`
    `#  puppet.manifest_file = "servidor.pp"`
    `#end`
    `config.vm.provider :virtualbox do |vb|`
        `vb.customize ["modifyvm", :id, "--memory", "3048"]`
    `end    `
  `end`
`end`



### Additional Configuration for the Development Environment:

#### Redhat:

`yum install geany`
`yum groupinstall "X Window System"`
`yum install gnome-classic-session gnome-terminal nautilus-open-terminal control-center liberation-mono-fonts`
`yum install xclip `
`yum install pgadmin3`

#### Debian:

`# Install Geany (text editor)`
`sudo apt update`
`sudo apt install geany`

`# Install X Window System`
`sudo apt install xorg`

`# Install GNOME Classic session, GNOME Terminal, Nautilus with open-terminal integration, and other GNOME utilities`
`sudo apt install gnome-session-flashback gnome-terminal nautilus-open-terminal gnome-control-center fonts-liberation`

`# Install xclip (clipboard utility)`
`sudo apt install xclip`

`# Install pgAdmin 3 (for PostgreSQL management)`
`sudo apt install pgadmin3`

