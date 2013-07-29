The name of remote repository is used as the name of application to be deployed, as for example above:

    $ git remote add progrium git@progriumapp.com:node-js-app
    $ git push progrium master

Is deployed to,

    remote: -----> Application deployed:
    remote:        http://node-js-app.progriumapp.com

You can also specify fully qualified names, say `app.progrium.com`, as

    $ git remote add progrium git@progriumapp.com:app.progrium.com
    $ git push progrium master

So, after deployment the application is be available at,

    remote: -----> Application deployed:
    remote:        http://app.progrium.com

This is in particular useful, then you want to deploy to root domain, as

    $ git remote add progrium git@progriumapp.com:progrium.com
    $ git push progrium master

    ... deployment ...

    remote: -----> Application deployed:
    remote:        http://progriumapp.com
