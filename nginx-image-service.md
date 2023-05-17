## Install Nginx on MacOS

1. [Install Homebrew](https://brew.sh/) or run `brew update` if you already have it installed
2. Install Nginx with `brew install nginx`

## Setup Nginx on MacOS

Creates directories for Logs and Webroot. Updates the configuration files to have more familiar `sites-enabled` and `sites-available`
**Note: the script will ask for your password to create new directories under /Library and to restart nginx**
1. `git clone https://github.com/eosnetworkfoundation/enf-poap-service`
2. `cd enf-poap-service/scripts`
3. `./generic-nginx-setup.sh` 