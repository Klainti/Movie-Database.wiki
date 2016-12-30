                                  **Welcome to the Movie-Database wiki!**

#Install PostgreSQL:
    1. [Download from here](https://www.bigsql.org/postgresql/installers.jsp)
    2. Run the PostgreSQL application
    3. Its time for the Next button :), till this option appear! 
        ![](http://imgur.com/1QLZqbf) 
![<blockquote class="imgur-embed-pub" lang="en" data-id="1QLZqbf"><a href="//imgur.com/1QLZqbf"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>](<blockquote class="imgur-embed-pub" lang="en" data-id="1QLZqbf"><a href="//imgur.com/1QLZqbf"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>)
#Create movie_database!
    1. Start->Search for PSQL
    2. ![Run command](http://imgur.com/1QLZqbf) 
    3. Done with creation of database!

#Add a server to pgAdmin
    1. Start->Search for pgAdmin -> Run it
    2. In pgAdmin window select File->Add server...
    3. ![Add Name and Host](http://imgur.com/1QLZqbf)
    4. ![till now you should something like that](http://imgur.com/36UrxEz)

#Time to create tables!
    1. Expand localhost->Databases->Select movie_database->Right click->Create script
    2. You just open SQLeditor,so open create_table_query.sql from our repo
    3. ![Execute](http://imgur.com/6AM92ej)
    4. Start to believe in God if execution worked properly.

#ODBC driver coming bitchezz
`Just for clarification: System DSN---> ALL existing users ,File DSN ---> ΑΝΥΟΝΕ who has the file!`

 ## For System DSN Steps 1,2 and for File DSN steps 1 (only installation) , 3 , 4

    1. [Follow this guide for install and create System DSN](https://astuntech.atlassian.net/wiki/display/ISHAREHELP/Connect+Microsoft+Access+to+PostgreSQL)
    2.     Data Source: use an appropriate name
           Database: movie_database
           Server: localhost
           User Name: postgres
           SSL Mode: disable
           Port: 5432
           Just like when you register a server from pgAdmin!

    3. ![Jump to Fle DSN](http://imgur.com/6AM92ej)
    4. If movie_data_source not appear create one or take our .dsn from repo.

#Access baby!

    1. Use access files from repo or create new accdb files!
    2. For new files , you need to link it with data source so after the creation go to External Data->ODBC Server
    3. ![Are you here with me ?](http://imgur.com/ivMCrhm)
    4. ![Done ?](http://imgur.com/uHqDwJg)

