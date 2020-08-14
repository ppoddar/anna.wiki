# set up EC2 machine for deployment

$ hostname
ip-172-31-37-160

$ uname -a
Linux ip-172-31-37-160 4.14.165-102.185.amzn1.x86_64 #1 SMP Wed Jan 15 01:39:43 UTC 2020 x86_64 x86_64 x86_64 GNU/Linux

## DNS setup

## Database setup

https://www.quora.com/How-can-I-install-PostgreSQL-on-AWS-EC2-and-how-can-I-access-that


/usr/pgsql-12

sudo chown -R ec2-user /var/lib/pgsql/
/usr/bin/postgresql-setup --initdb
 * Initializing database in '/var/lib/pgsql/data'
 * Initialized, logs are in /var/lib/pgsql/initdb_postgresql.log

amazon-linux-extras install postgresql11
    7  sudo amazon-linux-extras install postgresql11
   10  sudo yum install -y postgresql-server postgresql-devel
   16  sudo chown -R ec2-user /var/lib/pgsql/
   17  /usr/bin/postgresql-setup --initdb

which postgres
/usr/bin/postgres

postgres --version
postgres (PostgreSQL) 11.5

sudo chmod a+w /var/run/postgresql

export PGDATA=/var/lib/pgsql/data/

which pg_ctl
/usr/bin/pg_ctl


pg_ctl start
waiting for server to start....2020-08-14 18:36:11.458 UTC [4171] LOG:  listening on IPv4 address "0.0.0.0", port 5432
2020-08-14 18:36:11.458 UTC [4171] LOG:  listening on IPv6 address "::", port 5432
2020-08-14 18:36:11.459 UTC [4171] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2020-08-14 18:36:11.463 UTC [4171] LOG:  listening on Unix socket "/tmp/.s.PGSQL.5432"
2020-08-14 18:36:11.473 UTC [4171] LOG:  redirecting log output to logging collector process
2020-08-14 18:36:11.473 UTC [4171] HINT:  Future log output will appear in directory "log".
 done
server started
