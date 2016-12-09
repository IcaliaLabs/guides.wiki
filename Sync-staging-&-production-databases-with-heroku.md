In order to keep the development, staging and production databases in sync, just follow these steps.

## Synchronization

### Using `parity` to sync database with one command

`parity` is a simple tool to work with production, staging and development environments, you can sync to development from production, staging from production, development from staging and so on.

You need to have `brew` installed to install `parity`

After you've installed `brew` follow the following steps:

1. Clone [icalialabs/parity](http://github.com/icaliaLabs/parity.git)
2. run `brew tap thoughtbot/formulae`
3. change to `feature/add-dockerized-development-support`
4. run `rake package:osx`
5. run `mv parity-1.0.0-osx.tar.gz parity-development.tar.gz`
6. check where your brew setup stores cached files `brew --cache` (for me it's /Users/user/Library/Caches/Homebrew)
7. run `mv parity-development.tar.gz /Users/walreyes/Library/Caches/Homebrew`
8. finally `brew install parity --devel`

After these steps you should be able to run commands like `production backup`, `development restore-from production` or `staging restore-from production`. Have fun!

#### Copying the production app's data to the staging app's database

Type in the following command in the terminal, replacing the app names and database colors with the appropriate values. The database color can be found by looking at the Heroku dashboard for the app (in the add-on section).

```console
$ heroku pg:copy YOUR_PRODUCTION_APP_NAME::YOUR_PRODUCTION_APP_DATABASE_COLOR YOUR_STAGING_APP_DATABASE_COLOR --app YOUR_STAGING_APP_NAME
```
For example, this could look like:

```console
$ heroku pg:copy my-new-app::BRONZE BRONZE --app my-new-app-staging
```

Then confirm that you want to destroy all the staging app data by typing in the staging app name:

```console
> STAGING_APP_NAME
```

#### Replacing the local development database with a remote database (staging or production)

Sometimes it's useful to try out new features using real data; in this case it's handy to copy the remote database to your local database. This is achieved quickly with these two commands:

```console
$ rake db:drop
$ heroku pg:pull YOUR_REMOTE_APP_NAME YOUR_DEVELOPMENT_DATABASE_NAME --app YOUR_REMOTE_APP_NAME
```

If your app's name is "Awesome app" and you want to copy the staging database, this would look like:

```console
$ rake db:drop
$ heroku pg:pull HEROKU_POSTGRESQL_BRONZE awesome_app_development --app awesome_app-staging
```

## Adding a scheduler

Using a Heroku scheduler is a great way to automatically keep the staging database in sync with the production database.

#### Set up the needed Buildpack

Add the [Heroku Toolbelt](https://github.com/gregburek/heroku-buildpack-toolbelt). Before following the instructions outlined there run:

```console
$ touch .buildpacks
```
Then run the commands, starting with:

```console
 $ heroku config:add BUILDPACK_URL=https://github.com/ddollar/heroku-buildpack-multi.git --app YOUR_STAGING_APP_NAME
 ```
And ending with:

```console
$ heroku run 'vendor/heroku-toolbelt/bin/heroku auth:token' --app YOUR_REMOTE_APP_NAME
```

Check to make sure the buildpack is successfully installed by typing:

```console
$ heroku buildpacks --app YOUR_STAGING_APP_NAME
```

#### Set up the database sync file

Create a database sync file and make it executable:

```console
$ touch database_sync
$ chmod +x database_sync
```

Add the following lines into the database_sync:

```
curl -s https://s3.amazonaws.com/assets.heroku.com/heroku-client/heroku-client.tgz | tar xz
rsync -a heroku-client/* .
rmdir heroku-client
PATH="bin:$PATH"

heroku pg:copy YOUR_PRODUCTION_APP_NAME::YOUR_PRODUCTION_APP_DATABASE_COLOR YOUR_STAGING_APP_COLOR --app YOUR_STAGING_APP_NAME --confirm YOUR_STAGING_APP_NAME
```

For a real app, the last line would like something like:

`heroku pg:copy my-new-app::BRONZE BRONZE --app my-new-app-staging --confirm my-new-app-staging`

Commit all changes and push to your staging environment.

#### Set up scheduler

Add the [Heroku scheduler](https://elements.heroku.com/addons/scheduler) add-on to the **staging** app.

```console
$ heroku addons:create scheduler --app PRODUCTION_APP_NAME
```

Go to the Heroku dashboard for your staging app. At the bottom of the page, in the add-ons section, click on Heroku Scheduler. On the scheduler page, just add a command:

```
$ database_sync
```

Select the daily frequency option, and now you have a daily synchronization to keep the staging app up to date with the production.

NOTE: Heroku commands have been changing frequently. If these commands don't work check Heroku and/or Stack Overflow for the latest.
