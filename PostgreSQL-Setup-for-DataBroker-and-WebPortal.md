# PostgreSQL Setup for DataBroker and WebPortal

The follow instructions are for **Fedora 20**.

If PostgreSQL need to be installed, issue the following commands:

    sudo yum install postgresql postgresql-server

If PostgreSQL need to be initialized, issue the following commands:

    sudo postgresql-setup initdb

To start PostgreSQL issue the following commands:

    sudo systemctl start postgresql.service

To ensure ProgresSQL is started after reboot issue the following commands:

    sudo systemctl enable postgresql.service

Create a new user, issue the following commands:

    sudo -u postgres createuser --interactive

The command inputs are:

    Enter name of role to add: <user name>
    Shall the new role be a superuser? (y/n) y

To set the user password and privilages _(TODO: check)_:

    sudo -u postgres psql
    ALTER ROLE <user name> WITH PASSWORD '<password>';
    GRANT ALL PRIVILEGES ON DATABASE <data base> TO <user name>;
    \q

To create a PostgreSQL data base, issue the following commands:

    sudo -u postgres createdb <data base>

To permit access to the ProgreSQL's database edit `/var/lib/pgsql/data/pg_hba.conf` and add the line _(TODO: FIX)_:

    host <data base> <user name> 127.0.0.1/32 md5

For this to take effect a restart _(TODO: Replace with config reload)_ of PostgeSQL is required, with the command:

    sudo systemctl restart postgresql.service
