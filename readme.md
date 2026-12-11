# Homestead Improved

A fork of the original Laravel Homestead, this improved version aims to make things even simpler.
See full explanation with quickstart tutorial [here](http://www.sitepoint.com/quick-tip-get-homestead-vagrant-vm-running/).

## Configuration map

Start with [Homestead.yaml](Homestead.yaml). The checked-in example selects VirtualBox, maps this directory to `/home/vagrant/Code`, and serves `homestead.test` from `/home/vagrant/Code/Project/public`. Adjust the folder and site mappings to match your local project.

[Vagrantfile](Vagrantfile) loads the settings and delegates provisioning to [scripts/homestead.rb](scripts/homestead.rb). The [after.sh](after.sh) script and [aliases](aliases) file are the entry points for local shell customization.

This fork preserves an older Homestead setup. See the [upstream repository](https://github.com/Swader/homestead_improved) for its project history.
