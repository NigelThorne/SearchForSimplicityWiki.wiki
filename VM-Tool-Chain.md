I want to get my head around management of VMs. 

## [Vagrant](http://www.vagrantup.com/)

Tool to download and run a pre-defined VM image.

It's a ruby tool so:

    gem install vagrant

Using it as follows: 

    vagrant init precise32 http://files.vagrantup.com/precise32.box 

..generates a `Vagrantfile` file 

    vagrant up

..will create the vm and update it to meet the desired configuration.  

    vagrant ssh

.. will ssh into the box

    vagrant destroy

.. will tear it down again

The generated Vagrantfile has a section commented out for using Chef.

Chef has two modes server and solo. I'll try Solo.

    config.vm.provision :chef_solo do |chef|
      chef.cookbooks_path = "../my-recipes/cookbooks"
      chef.roles_path = "../my-recipes/roles"
      chef.data_bags_path = "../my-recipes/data_bags"
      chef.add_recipe "mysql"
      chef.add_role "web"
      # You may also specify custom JSON attributes:
      #    chef.json = { :mysql_password => "foo" }
    end

This lets you put recipes into folders and have them run on the VM when you run `vagrant up`.

## Chef

So lets make some folders for Chef to use

     mkdir -p ../my-recipes/cookbooks
     mkdir -p ../my-recipes/roles
     mkdir -p ../my-recipes/data_bags

