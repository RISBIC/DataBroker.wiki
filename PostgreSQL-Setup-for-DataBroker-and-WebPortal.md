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

To set the user password:

    sudo -u postgres psql
    ALTER ROLE <user name> WITH PASSWORD '<password>';
    \q

To create a PostgreSQL data base, issue the following commands:

    sudo -u postgres createdb <Data Base Name>
