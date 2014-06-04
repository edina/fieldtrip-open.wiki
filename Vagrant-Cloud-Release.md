Follow the [steps](https://github.com/edina/fieldtrip-open/blob/master/docs/VAGRANT.md) for installing the latest vagrant version.

Then login to vbox by:
`vagrant sh`

Install the packages you'd like and logout. You should rename the virtual machine to ubuntu32 by stopping it:
`vagrant suspend`
Rerun the vbox with the new name:
`vagrant up`
Finally, package it to a vbox by running:
`vagrant package --base ubuntu32`
After it finishes, vagrant will provide you with a path of the packaged vbox that needs to be uploaded to the right server:
`scp <local path of packaged vbox> <user>@<domain>:~/dist/vms/32/<version>/package.box`

Finally go to [VagrantCloud](https://vagrantcloud.com/) make a new release and add the self-hosted url of the new released vbox.