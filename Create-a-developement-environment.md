# Basic Flow

To give you an insight to my development process for ProBIND, here’s an example of how I take a newly formatted development workstation to a fully setup development machine:

1. Install Git and Composer.
1. Install VirtualBox and Vagrant on your workstation.
1. Clone the Git repository for ProBIND.
1. Run Composer to install the Composer dependencies and run Laravel’s bootstrap file generation tool.
1. php vendor/bin/homestead make
1. Run `vagrant up` to launch a new virtual machine. Wait until setup is complete
1. Run `vagrant ssh` to launch a SSH session into the VM

After these steps are done, I can point my web browser to homestead.local to see a development version of ProBIND running. 
