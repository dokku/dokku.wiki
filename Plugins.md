Dokku uses [pluginhook] for its plugin system. In essence a plugin is a collection of scripts that will be run based on naming convention.

[pluginhook]: https://github.com/progrium/pluginhook

Let's take a quick look at the current dokku nginx plugin that's shipped with dokku by default.

    nginx-vhosts/
    ├── commands     # contains additional commands
    ├── install      # runs on dokku installation
    └── post-deploy  # runs after an app is deployed

## Installing a plugin

```bash
cd /var/lib/dokku/plugins
git clone <git url>
dokku plugins-install
```
todo: add a command to dokku to install a plugin, given a git repository `dokku plugin:install <git url>`?

## Creating your own plugin

If you create your own plugin:

1. take a look at the plugins shipped with dokku and hack away!
2. upload your plugin to github with a repository name in form of `dokku-<name>` (e.g. `dokku-mariadb`)
3. edit this page and add a link to it below!
4. subscribe to the [dokku development blog](http://progrium.com/dokku/) to be notified about API changes and releases

## Community plugins

Datastores:

* MariaDB : https://github.com/Kloadut/dokku-md-plugin
* MongoDB (single container): https://github.com/jeffutter/dokku-mongodb-plugin
* PostgreSQL : https://github.com/Kloadut/dokku-pg-plugin
* PostgreSQL (single container): https://github.com/jeffutter/dokku-postgresql-plugin
* Redis: https://github.com/luxifer/dokku-redis-plugin
* RiakCS (single container): https://github.com/jeffutter/dokku-riakcs-plugin

Process Managers:
* Circus: https://github.com/apmorton/dokku-circus
* Shoreman : https://github.com/statianzo/dokku-shoreman
* Supervisord: https://github.com/statianzo/dokku-supervisord

Other:
* Node: https://github.com/pnegahdar/dokku-node
* user-env-compile (similar to the [heroku labs feature](https://devcenter.heroku.com/articles/labs-user-env-compile)) https://github.com/musicglue/dokku-user-env-compile
* [Chef](http://www.opscode.com/chef/) cookbooks: https://github.com/fgrehm/chef-dokku
* Bower install: https://github.com/alexanderbeletsky/dokku-bower-install
* Multiple Domains: https://github.com/wmluke/dokku-domains-plugin
* Rebuild application: https://github.com/scottatron/dokku-rebuild