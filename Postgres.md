## Installation

http://exponential.io/blog/2015/02/21/install-postgresql-on-mac-os-x-via-brew/

## Update

Update via homebrew: brew upgrade postgresql

Blog I followed to upgrade from 9.4 to 9.5
https://kkob.us/2016/01/09/homebrew-and-postgresql-9-5/


## start and stop manually on OSX

- `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`
- `pg_ctl -D /usr/local/var/postgres stop -s -m fast`
- http://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x