                                  **Wiki/Tutorial for our Movie-Database**

#Creators:
* _**Eleftherios P. Loukas**_ @[eloukas](https://github.com/eloukas)
* _**Klainti Bodurri**_ @[klainti](https://github.com/klainti)

#Summary:
 In the following steps, we are going to need:

1.  **PostgreSQL** (_and pgAdmin_)

2.  **ODBC Drivers** (_x32/64 if you have x32/64 MS Access_)

3.  **Microsoft Access**

_**Disclaimer**_: Options and pictures shown may vary due to different versions of each local machine.



#Install PostgreSQL:
 
*   [Download PostgreSQL](https://www.bigsql.org/postgresql/installers.jsp)

*   Run the PostgreSQL application

*   Keep pressing "Next" in the wizard, till you see this:

 ![http://i.imgur.com/1QLZqbf.jpg](http://i.imgur.com/1QLZqbf.jpg)

(If PostgreSQL application does not include pgAdmin as a component,

 you should search and download it manually. 'pgAdmin v4' will work too)

#Create movie_database!
 *  Start->Search for _PSQL_

*   Run the following command:

  ![http://i.imgur.com/qOY0fbE.png](http://i.imgur.com/qOY0fbE.png)

*    You just created a database!Done!

(You can create a database in pgAdmin too, depends on your download versions)

#Add a server to pgAdmin
    1. Start->Search for pgAdmin -> Run it
    2. In pgAdmin window select File->Add server...
    3. ![Add Name and Host] 
![http://i.imgur.com/5DZ8fnQ.jpg](http://i.imgur.com/5DZ8fnQ.jpg)

    4. ![Now, you should see something like that up left in pgAdmin]
![http://i.imgur.com/N0eSxIm.jpg](http://i.imgur.com/N0eSxIm.jpg)

#Time to create the tables!
    1. Expand localhost->Databases->Select movie_database->Right click->Create script
    2. You just open SQLeditor, so open create_table_query.sql from our repo
    3. ![Execute]
![http://i.imgur.com/6AM92ej.jpg](http://i.imgur.com/6AM92ej.jpg)

    4. Start to believe in God if execution worked properly.

#ODBC Drivers
ODBC Drivers is something like a pre-agreed set of functions that makes the linking between 
our PostgreSQL code and Microsoft Access.

`Just for clarification: 

  `System DSN---> for all users in the _same machine_

  `File DSN ---> for *anyone* that has the (.dsn) file

 ## Steps to create a File DSN:

    1. [We will follow this guide(but instead of System DSN, we will choose File DSN)]
(https://astuntech.atlassian.net/wiki/display/ISHAREHELP/Connect+Microsoft+Access+to+PostgreSQL)

    2. ![Jump to File DSN]
![http://i.imgur.com/Cp23XZx.jpg](http://i.imgur.com/Cp23XZx.jpg)

    3. If movie_data_source does not appear, create one or take our (.dsn) file from the repo
    OPTIONAL: If you want to create a SYSTEM DSN, you can use the following settings:
           Data Source: use an appropriate name
           Database: movie_database
           Server: localhost
           User Name: postgres
           SSL Mode: disable
           Port: 5432
           (Just like when you register a server from pgAdmin!)

#Microsoft Access

    1. Use (.accdb) Microsoft Access files from the repo or create new .accdb(blank database) files on your own!
    2. For new files , you need to link them with the data source so:
       after the creation, go to External Data->ODBC Server
    3. ![Choose the 2nd option]
![http://i.imgur.com/ivMCrhm.jpg](http://i.imgur.com/ivMCrhm.jpg)

    4. ![Link it with the (.dsn) Data Source File DSN from above and you are done!]

![http://i.imgur.com/1WPXiig.jpg](http://i.imgur.com/1WPXiig.jpg)

#Database is all done, you can view/edit it now :)

