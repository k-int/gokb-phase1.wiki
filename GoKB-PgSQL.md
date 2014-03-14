    apt-get install postgresql-server-dev-all postgresql-9.1 postgresql-client

    sudo su - postgres
    psql template1

    CREATE USER knowint WITH PASSWORD 'knowint';
    CREATE DATABASE gokb;
    GRANT ALL PRIVILEGES ON DATABASE gokb to knowint;

Test with

    
    psql -W -h localhost gokb knowint
