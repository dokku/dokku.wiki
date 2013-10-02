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

## Community plugins

* PostgreSQL : https://github.com/Kloadut/dokku-pg-plugin
* MariaDB : https://github.com/Kloadut/dokku-md-plugin
* Shoreman : https://github.com/statianzo/dokku-shoreman
* Redis: https://github.com/luxifer/dokku-redis-plugin
* Supervisord: https://github.com/statianzo/dokku-supervisord
* Node: https://github.com/pnegahdar/dokku-node
* Circus: https://github.com/apmorton/dokku-circus
* PostgreSQL (single container): https://github.com/jeffutter/dokku-postgresql-plugin
* MongoDB (single container): https://github.com/jeffutter/dokku-mongodb-plugin
* RiakCS (single container): https://github.com/jeffutter/dokku-riakcs-plugin