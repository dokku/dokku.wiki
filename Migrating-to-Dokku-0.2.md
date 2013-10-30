This should be summary of breaking changes between 0.1 and 0.2 version with instructions to upgrade.

# Gitreceive removed

Dokku is no longer depends on [Gitrecieve](https://github.com/progrium/gitreceive) component. All existing applications have to be migrated to git plugin instead.

There is upgrade [script](https://gist.github.com/plietar/7201430) prepared for migration.

## Usage

1. run the script as root
2. `git checkout` to get the git-plugin branch
3. make install
4. `dokku deploy:all`
5. correct git remotes?

TDB.