                                  **Welcome to the wiki for our Movie-Database**

#Install PostgreSQL:
    1. **Download from here** : (https://www.bigsql.org/postgresql/installers.jsp)
    2. Run the PostgreSQL application
    3. Keep pressing "Next" in the wizard, till you see this:
![http://i.imgur.com/1QLZqbf.jpg](http://i.imgur.com/1QLZqbf.jpg)

#Create 'movie_database'!
    1. Start->Search for "PSQL"
    2. ![Run command]  "Put image 2 here"
    3. You just created a database!Done!

#Add a server to pgAdmin
    1. Start->Search for "pgAdmin" -> Run 
    2. In pgAdmin window select File->Add server...
    3. ![Add Name and Host] "put image 3 here"
    4. ![till now you should something like that]
![http://i.imgur.com/N0eSxIm.jpg](http://i.imgur.com/N0eSxIm.jpg)


#Time to create tables!
    1. Expand localhost->Databases->Select movie_database->Right click->Create script
    2. You just open SQLeditor,so open create_table_query.sql from our repo
    3. ![Execute]
![http://i.imgur.com/6AM92ej.jpg](http://i.imgur.com/6AM92ej.jpg)
    4. Start to believe in God if execution worked properly.


#ODBC driver coming bitchezz
`Just for clarification:
 System DSN--->all users in same machine
 File DSN ---> ΑΝΥΟΝΕ who has this file (we use FILE DSN)

 ## How to create a File DSN:

    1. [Follow this guide for install and create System DSN](https://astuntech.atlassian.net/wiki/display/ISHAREHELP/Connect+Microsoft+Access+to+PostgreSQL)
    2. ![Jump to Fle DSN](http://imgur.com/6AM92ej)
    3. If movie_data_source does not appear, create one or take our (.dsn) file from the repo.
    ( Optional (step 4):if for some reason you want to create a System DSN, you can use the following settings:
           Data Source: use an appropriate name
           Database: movie_database
           Server: localhost
           User Name: postgres
           SSL Mode: disable
           Port: 5432
           (Just like when you register a server from pgAdmin!) )

#Access baby!

    1. Use access files from repo or create new accdb files!
    2. For new files , you need to link it with data source so after the creation go to External Data->ODBC Server
    3. ![Are you here with me ?](http://imgur.com/ivMCrhm)
    4. ![Done ?](http://imgur.com/uHqDwJg)

