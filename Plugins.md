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

Note: The following plugins have been supplied by our community and may not have been tested by dokku maintainers.

### Datastores

| Name / Link                                                                            | GitHub-User                                     | Compatible with 0.2.x  | upstream/master    |
| -------------------------------------------------------------------------------------- | -------------------------------------           | ---------------------- | ------------------ |
| [MariaDB](https://github.com/Kloadut/dokku-md-plugin)                                  | [Kloadut](https://github.com/Kloadut)           | Yes                      | ?                  |
| [MongoDB (single container)](https://github.com/jeffutter/dokku-mongodb-plugin)        | [jeffutter](https://github.com/jeffutter)       | ?                      | ?                  |
| [PostgreSQL](https://github.com/Kloadut/dokku-pg-plugin)                               | [Kloadut](https://github.com/Kloadut)           | Yes                      | ?                  |
| [PostgreSQL (single container)](https://github.com/jeffutter/dokku-postgresql-plugin)  | [jeffutter](https://github.com/jeffutter)       | ?                      | ?                  |
| [PostgreSQL](https://github.com/jezdez/dokku-postgres-plugin)                          | [jezdez](https://github.com/jezdez)             | Yes                    | ?                  |
| [Redis](https://github.com/jezdez/dokku-redis-plugin)                                  | [jezdez](https://github.com/jezdez)             | Yes                    | ?                  |
| [Redis](https://github.com/luxifer/dokku-redis-plugin)                                 | [luxifer](https://github.com/luxifer)           | ?                      | ?                  |
| [RiakCS (single container)](https://github.com/jeffutter/dokku-riakcs-plugin)          | [jeffutter](https://github.com/jeffutter)       | no (p: [dccee02702](https://github.com/jeffutter/dokku-riakcs-plugin/commit/dccee02702e7001851917b7814e78a99148fb709))     | ?                  |
| [MySQL](https://github.com/hughfletcher/dokku-mysql-plugin)                            | [hughfletcher](https://github.com/hughfletcher) | ?                      | ?                  |
| [Memcached](https://github.com/jezdez/dokku-memcached-plugin)                          | [jezdez](https://github.com/jezdez)             | Yes                    | ?                  |
| [Neo4j](https://github.com/Aomitayo/dokku-neo4j-plugin)                                | [Aomitayo](https://github.com/Aomitayo)         | ?                      | ?                  |
| [RabbiMQ](https://github.com/jlachowski/dokku-rabbitmq-plugin) | [jlachowski](https://github.com/jlachowski) | ? | ? | 

### Process Managers

| Name / Link                                                                 | GitHub-User                               | Compatible with 0.2.x | upstream/master |
| --------------------------------------------------------------------------- | ----------------------------------------- | --------------------- | --------------- |
| [Circus](https://github.com/apmorton/dokku-circus)                          | [apmorton](https://github.com/apmorton)   | ?                     | ?               |
| [Shoreman ](https://github.com/statianzo/dokku-shoreman)                    | [statianzo](https://github.com/statianzo) | yes                     | ?               |
| [Supervisord](https://github.com/statianzo/dokku-supervisord)               | [statianzo](https://github.com/statianzo) | yes                     | ?               |
| [Logging Supervisord](https://github.com/sehrope/dokku-logging-supervisord) | [sehrope](https://github.com/sehrope)     | no                    | yes (d: [c77cbf1d3a](https://github.com/progrium/dokku/commit/c77cbf1d3ae07f0eafb85082ed7edcae9e836147))               |

### Other

| Name / Link                                                                 | GitHub-User                                               | Compatible with 0.2.x | upstream/master                    |
| --------------------------------------------------------------------------- | --------------------------------------------------------- | --------------------- | ---------------                    |
| [Node](https://github.com/pnegahdar/dokku-node)                             | [pnegahdar](https://github.com/pnegahdar)                 | ?                     | ?                                  |
| [Chef cookbooks](https://github.com/fgrehm/chef-dokku)                      | [fgrehm](https://github.com/fgrehm)                       | ?                     | ?                                  |
| [Bower install](https://github.com/alexanderbeletsky/dokku-bower-install)   | [alexanderbeletsky](https://github.com/alexanderbeletsky) | ?                     | ?                                  |
| [Bower/Grunt](https://github.com/thrashr888/dokku-bower-grunt-build-plugin) | [thrashr888](https://github.com/thrashr888)               | ?                     | ?                                  |
| [Multiple Domains](https://github.com/wmluke/dokku-domains-plugin)          | [wmluke](https://github.com/wmluke)                       | yes                     | ?                                  |
| [Custom Domains](https://github.com/krisrang/dokku-domains)                 | [krisrang](https://github.com/krisrang)                   | yes                   | yes (p: [22a7029](https://github.com/krisrang/dokku-domains/commit/22a7029c90520928931a397cf5e449abfd313803), d: [8fca220](https://github.com/progrium/dokku/commit/8fca2204edb0017796d6915ca9157c05b1238e28)) |
| [git rev-parse HEAD in env](https://github.com/nornagon/dokku-git-rev) | [nornagon](https://github.com/nornagon) | yes | ?
| [Rebuild application](https://github.com/scottatron/dokku-rebuild)          | [scottatron](https://github.com/scottatron)               | ?                     | ?                                  |
| [Elasticsearch](https://github.com/robv/dokku-elasticsearch)                | [robv](https://github.com/robv)                           | ?                     | ?                                  |
| [Elasticsearch](https://github.com/jezdez/dokku-elasticsearch-plugin)       | [jezdez](https://github.com/jezdez)                       | Yes                   | ?                                  |
| [Multi-Buildpack](https://github.com/pauldub/dokku-multi-buildpack)         | [pauldub](https://github.com/pauldub)                     | ?                     | ?                                  |
| [Persistent Storage](https://github.com/dyson/dokku-persistent-storage)     | [dyson](https://github.com/dyson)                         | no (p: [98332de4b5](https://github.com/dyson/dokku-persistent-storage/commit/98332de4b5b640610bee535f4d5260263074e18b))    | yes (p: [98332de4b5](https://github.com/dyson/dokku-persistent-storage/commit/98332de4b5b640610bee535f4d5260263074e18b), d: [c77cbf1d3a](https://github.com/progrium/dokku/commit/c77cbf1d3ae07f0eafb85082ed7edcae9e836147)) |
| [Graphite/statsd] (https://github.com/jlachowski/dokku-graphite-plugin) | [jlachowski] (https://github.com/jlachowski)| ? | ? |
| [user-env-compile](https://github.com/musicglue/dokku-user-env-compile)[1]  | [musicglue](https://github.com/musicglue)                 | ?                     | ?                                  |
| [SSH Deployment Keys](https://github.com/cedricziel/dokku-deployment-keys)[2]  | [cedricziel](https://github.com/cedricziel)                 | ?                     | yes                                  |
| [SSH Hostkeys](https://github.com/cedricziel/dokku-hostkeys-plugin)[3]  | [cedricziel](https://github.com/cedricziel)                 | ?                     | yes                                  |

[1]: similar to the heroku-labs feature (see https://devcenter.heroku.com/articles/labs-user-env-compile)

[2]: Adds the possibility to add SSH deployment keys to receive private hosted packages

[3]: Adds the ability to add custom hosts to the containers known_hosts file to be able to ssh them easily (useful with deployment keys)