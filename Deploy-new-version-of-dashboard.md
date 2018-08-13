## Login SSH of the server
```
ssh user@host -p port
```

## Connect to AWS RDS
```
psql --host=XXX.XXX.ap-southeast-2.rds.amazonaws.com --port=5432 --username=XXX --password --dbname=XXX
```

## Postico
Visually manage the database

## Update Database

```
sudo service postgresql start
postgres=# drop database <dbname>
postgres=# create database <dbname>
```

Knex migration
```
knex migrate:latest --env development
```

Clean Table Data
```
[database]=# truncate [table name];
```

Copy table data
```
postgres=# \c [database]
postgres=# \copy [table name] from './xxx.csv' delimiter ',' csv header
```

## Update site files

upload the zip file to the server via FTP
unzip and change folder mode

```
unzip xxx.zip
sudo chmod -Rf 755 app
```

## Change file to deploy

- knexfile.js (ignore this as RDS)
- comment the code below for server.js
```
//import "babel-polyfill";
```
- change .env or env.js

## PM2 proxy

```
pm2 stop old
pm2 delete old
pm2 start --interpreter babel-node ./server.js --name "dashboard"
pm2 save
```

## Testing



