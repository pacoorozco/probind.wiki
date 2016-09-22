# Basic Flow

To give you an insight to my development process for ProBIND, here’s an example of how I take a newly formatted development workstation to a fully setup development machine:

## Requirements
* **Git** - Install via package manager

      $ sudo apt-get install git-all

* **Composer** - Follow [this instructions](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) to install it. I prefer **Global installation** method.
* **VirtualBox** - Follow [this instructions](https://help.ubuntu.com/community/VirtualBox/Installation) to install it.
* **Vagrant** - Go to [vagrantup.com](https://www.vagrantup.com/downloads.html). Download and install latest Vagrant package:

    $ sudo dpkg -i vagrant_1.8.5_x86_64.deb 
   
* **Bower** - Follow [this instructions](https://bower.io/) to install it:

    $ sudo npm install -g bower

## Development setup
1. Clone the Git repository for ProBIND.

    $ cd /var/www

    $ git clone https://github.com/pacoorozco/probind.git probind

1. Configure Laravel:

    $ cd /var/www/probind

    $ cp .env.example .env

    $ php artisan key:generate

1. Run Composer to install the Composer dependencies and run Laravel’s bootstrap file generation tool.

    $ composer install

1. Install Bower dependencies:

    $ bower install

1. Configure Homestead environment:

    $ php vendor/bin/homestead make

1. Edit `/etc/hosts` to map `192.168.10.10` VM ip address to `homestead.local` hostname:

    $ cat /etc/hosts

    127.0.0.1         localhost

    127.0.1.1         hal9000

    
    192.168.10.10     homestead.local

1. Run `vagrant up` to launch a new virtual machine and wait until setup is complete

    $ vagrant up

After these steps are done, I can point my web browser to `homestead.local` to see a development version of ProBIND running. 
