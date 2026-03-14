README.md
# Packer Multi-Platform VM Image Builging project kit


## Getting started
```bash

#Switch to Packer kit directory.
cd $PRJECT_DIR

# Initialize Packer template.

$ packer init module/ubuntu-linux-24-04/virtualbox/amd64/server/vagrant.pkr.hcl

# Validate Packer template.

$ packer validate module/ubuntu-linux-24-04/virtualbox/amd64/server/vagrant.pkr.hcl

# Build VM image using Packer template.

$ packer build --force module/ubuntu-linux-24-04/virtualbox/amd64/server/vagrant.pkr.hcl


## Get support
- [Issues](https://github.com/GKSDV/packer/issues)
```
