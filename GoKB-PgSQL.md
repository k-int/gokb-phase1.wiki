
    apt-get install postgresql-server-dev-all postgresql-9.1 postgresql-client

    sudo su - postgres
    psql template

    CREATE USER knowint WITH PASSWORD 'knowint';
    CREATE DATABASE gokb;
    GRANT ALL PRIVILEGES ON DATABASE gokb to knowint;

