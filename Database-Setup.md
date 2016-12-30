                                  **Welcome to the wiki for our Movie-Database**

#Install PostgreSQL:
    1. **Download from here** : (https://www.bigsql.org/postgresql/installers.jsp)
    2. Run the PostgreSQL application
    3. Keep pressing "Next" in the wizard, till you see this:
![http://i.imgur.com/1QLZqbf.jpg](http://i.imgur.com/1QLZqbf.jpg)

#Create movie_database!
    1. Start->Search for "PSQL"
    2. ![Run command] 
 ![http://i.imgur.com/qOY0fbE.png](http://i.imgur.com/qOY0fbE.png)

    3. You just created a database!Done!

#Add a server to pgAdmin
    1. Start->Search for pgAdmin -> Run it
    2. In pgAdmin window select File->Add server...
    3. ![Add Name and Host] 
![http://i.imgur.com/5DZ8fnQ.jpg](http://i.imgur.com/5DZ8fnQ.jpg)

    4. ![Till now you should something like that]
![http://i.imgur.com/N0eSxIm.jpg](http://i.imgur.com/N0eSxIm.jpg)

#Time to create the tables!
    1. Expand _localhost->Databases->Select movie_database->Right click->Create script_
    2. You just open SQLeditor,so open create_table_query.sql from our repo
    3. ![Execute]
![http://i.imgur.com/6AM92ej.jpg](http://i.imgur.com/6AM92ej.jpg)
    4. Start to believe in God if execution worked properly.

#ODBC Driver
An ODBC Driver is something like a pre-agreed set of functions that makes the linking between 
our PostgreSQL code and Microsoft Acess.
`Just for clarification: System DSN---> for all users in the same machine
                         File DSN ---> for *anyone* that has the (.dsn) file

 ## For System DSN Steps 1,2 and for File DSN steps 1 (only installation) , 3 , 4

    1. [Follow this guide to install and create System DSN](https://astuntech.atlassian.net/wiki/display/ISHAREHELP/Connect+Microsoft+Access+to+PostgreSQL)
    2.     

    3. ![Jump to Fle DSN](http://imgur.com/6AM92ej)
    4. If movie_data_source not appear create one or take our .dsn from repo
    OPTIONAL: If you want to create a SYSTEM DSN, you can use the following settings:
           Data Source: use an appropriate name
           Database: movie_database
           Server: localhost
           User Name: postgres
           SSL Mode: disable
           Port: 5432
           (Just like when you register a server from pgAdmin!)

#Microsoft Access

    1. Use (.accdb) Microsoft Access files from the repo or create new accdb(blank database) files on your own!
    2. For new files , you need to link it with data source so after the creation go to External Data->ODBC Server
    3. ![Are you here with me ?](http://imgur.com/ivMCrhm)
    4. ![Done ?](http://imgur.com/uHqDwJg)

