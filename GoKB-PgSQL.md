at the command line

    sudo su - postgres    
    createdb GoKBFunctional

    createuser knowint

    psql -u GoKBFunctional
    alter user knowint password 'knowint';

Check connection with

    psql --host=localhost --username=knowint --password GoKBFunctional

https://www.digitalocean.com/community/tutorials/how-to-use-roles-and-manage-grant-permissions-in-postgresql-on-a-vps--2
