See (probably) `vendor/github.com/lib/pq/.travis.yml` for pointers:

    aptitude install apache2-utils postgres-9.5 postgresql-contrib-9.5
    
    perl -i -pe 's/^(local.*postgres.*)peer/$1trust/' /etc/postgresql/9.5/main/pg_hba.conf
    perl -i -pe 's/^(host.*127.0.0.1/32.*)md5/$1trust/' /etc/postgresql/9.5/main/pg_hba.conf
    
    service postgresql restart
    
    psql -c 'CREATE role test WITH LOGIN;' -U postgres
    psql -c 'CREATE database goby_test;' -U postgres
    psql -c 'CREATE database test;' -U postgres
    
    # Now what?
