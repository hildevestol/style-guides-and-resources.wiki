TODO: Add some basic info

## Some resources
### deploy-hook-forker
> Many hosting services, like Heroku, only allow you to have one HTTP deploy hook. We needed more so we wrote this app. This app accepts a post to /:app and forwards the post and its params to all the urls listed for that app in the config file

[github](https://github.com/vhx/deploy-hook-forker)

### Neet gems

* [heroku pages](https://github.com/hyperoslo/heroku-pages) by Hyper: "*Easily inspect, view and upload your Heroku error and maintenance pages*" 

### DB

#### Copy db from heroku to your local dev environment

##### Example from staging
````
heroku pg:backups capture -r staging
````

````
curl -o staging.dump `heroku pg:backups public-url -r staging`
````

OS X
````
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U Home -d database_name staging.dump
````

Ubuntu:
````
pg_restore --verbose --clean --no-acl --no-owner -d database_name staging.dump
````

#### Copy db from production to stagin
* https://devcenter.heroku.com/articles/heroku-postgres-backups#restoring-backups 
* make sure there is a copy from the source (if not run `heroku pg:backups capture -r production` or use the webpage for the database)
* Find the *name* for the backup (go to heroku, click on the PG, go to PG backups and there you will find something like *b101*
* run `heroku pg:backups restore the-app-name::b101 DATABASE_URL -r staging` (you have to confirm by writing the target app-name)
* DONE

#### Copy db from local to heroku
https://devcenter.heroku.com/articles/heroku-postgres-import-export

##### Capture local db
````
pg_dump -Fc --no-acl --no-owner -h localhost local_db_name > wanted_file_name.dump
````

In order for PG Backups to access and import your dump file you will need to upload it somewhere with an HTTP-accessible URL. We recommend using Amazon S3.

DATABASE_URL represents the HEROKU_POSTGRESQL_COLOR_URL of the database you wish to restore to. You must specify a database configuration variable to restore the database. Be sure to use single quotes around the temporary S3 URL, because it might contain ampersands and other characters that will confuse your shell.
When you have completed the import process, delete the dump file from its storage location if it’s no longer needed.
 
````
heroku pg:backups restore 'https://s3.amazonaws.com/me/items/3H0q/mydb.dump' DATABASE_URL
````