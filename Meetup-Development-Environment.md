# Newspack Development Environment

This is the initial environment setup to be used for [Newspack](https://newspack.blog/) development. It should be improved and refreshed often, especially in the initial stage.

## VVV setup

### Install VVV

The basic instructions for installing VVV are in their [documentation](https://varyingvagrantvagrants.org/docs/en-US/installation/software-requirements/). Complete the setup per their instructions before continuing below.

### Using Existing VVV Sites

The VVV comes bundled with the `wordpress-trunk` site (`vvv-custom.yml` file) which contains all the WP test dependencies. It is definitely a solid option to reconfigure this existing installation, and install Newspack on top of it. This makes PHP testing a bit simpler and avoids the need for some extra configuration.

However, creating a new site might be more flexible (for example the `wordpress-trunk` might already be in use by another project), and the following instructions explain how to do just that.

### Creating a New VVV Site

Adding a new site is as simple as adding it under the sites section of `vvv-custom.yml`.
If the `vvv-custom.yml` file does not exist, you can create it by copying `vvv-config.yml` to `vvv-custom.yml`.

Edit the `vvv-custom.yml` in the main VVV folder like this:
```
sites:

  .... other sites...

  newspack-dev:
    repo: https://github.com/Varying-Vagrant-Vagrants/custom-site-template-develop.git
    hosts:
      - dev.newspack.test
```

Be sure to indent correctly as whitespaces matter in YAML files, and VVV prefers to indent using 2 spaces.

After making changes to `vvv-custom.yml`, VVV always needs to be reprovisioned.
If the VVV is not already up and running, you can run `vagrant up --provision`.
Otherwise, run `vagrant reload --provision` to update VVV with the new site.

### DB Access

#### phpMyAdmin
To use the readily available phpMyAdmin which gets installed with VVV by default:
* http://vvv.test/database-admin/
* user: `root`
* pass: `root`

#### Local DB client

If you're using a different DB client, you can either create a MariaDB/MySQL DB connection via an SSH tunnel, or use the "direct connection" functionality (on port 3306, created for new VVV versions) which and has a simpler setup.

A DB connection via an SSH tunnel:
* SSH host: `192.168.50.4`
* SSH user: `vagrant`
* SSH password: `vagrant` 
* DB host: `127.0.0.1`
* DB port: `3306`
* DB user: `root`
* DB pass: `root`

To use the direct connection, create a use the following credentials (based on the default VVV configuration values):
* host: `192.168.50.4`
* port: `3306`
* user: `external`
* pass: `external`

### VVV Dashboard and Docs

Additional tools are available in VVV at [http://vvv.test](http://vvv.test): phpMyAdmin, phpMemcachedAdmin, Opcache Status, MailHog, Webgrind, PHP Info, PHP Status.

## Newspack Site Setup

### Plugin and Theme Installation

To install the Newspack Plugin or the Newspack Theme, first SSH into the VVV with `vagrant ssh`.

To install and activate the plugin, copy-paste and run from any location inside the VVV:
```
cd /srv/www/newspack-dev/public_html/build/wp-content/plugins && git clone https://github.com/Automattic/newspack-plugin.git && cd /srv/www/newspack-dev/public_html/build/wp-content/plugins/newspack-plugin && composer install && npm install && cd /srv/www/newspack-dev && wp plugin activate newspack-plugin
```

To install and activate the theme:
```
cd /srv/www/newspack-dev/public_html/build/wp-content/themes && git clone https://github.com/Automattic/newspack-theme.git && cd /srv/www/newspack-dev/public_html/build/wp-content/themes/newspack-theme && composer install && npm install && cd /srv/www/newspack-dev && wp theme activate newspack-theme
```

Next, feel free to test the site at http://dev.newspack.test

### PHP Tests

#### Setup PHP Tests

This part of the setup should be done once.

Create the `wp-tests-config.php` file:
```
cp /srv/www/newspack-dev/public_html/wp-tests-config-sample.php /srv/www/newspack-dev/public_html/wp-tests-config.php
```

Now update the DB credentials:
```
vim /srv/www/newspack-dev/public_html/wp-tests-config.php
```
by changing these lines:
```
define( 'DB_NAME', 'newspackdev' );
define( 'DB_USER', 'root' );
define( 'DB_PASSWORD', 'root' );
```

#### Setup PHP Tests

From within VVV, edit the `.bash_profile` (a VVV's equivalent part of the `.bashrc`) using your favorite editor:
```
sudo vim ~/.bash_profile
```
And add the following line at the end of the file:
```
export WP_TESTS_DIR=/srv/www/newspack-dev/public_html/tests/phpunit/
```

Now either log out, then ssh back into VVV, or reload the file:
```
source ~/.bash_profile
```

#### Running Plugin Tests

To execute the plugin's tests run these two commands:
```
cd /srv/www/newspack-dev/public_html/build/wp-content/plugins/newspack-plugin/
phpunit
```

### Main Workflow

To develop a new feature, plugin or theme, use a standard GitHub workflow:
* create a new feature branch
* push the branch to origin
* create a Pull Request
* pass the code review
* merge the feature branch to master
* delete the feature branch

## Use Cases

### Building a New Plugin

Creating a custom plugin for Newspack requires first creating a new GitHub repository. Once the new repository is available, it is to be cloned by following the same steps as described under "Plugin and Theme Installation" above.

### Importing Individual Publishers' Sites From Dumps
TODO, in progress

### Content Syncing between Local Machines
TODO, in progress

### Building Guthenberg blocks
TODO, in progress

# Next steps
* shared dev server instances
* simplify - provisioning scripts
