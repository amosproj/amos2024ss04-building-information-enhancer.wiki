The datapipeline is a CLI application. It is used to insert a dataset into the database.

currently it can handle the following filetypes: .csv, shape

A datasource is described using a yaml file.

execution:

```
DataPipeline datasource.yaml
```

**Options**:

-b | --behaviour

Behaviour when inserting into a database:
- replace: drop existing table before inserting.
- skip: do not insert when table already exists.
- ignore: always try to insert regardles if table already exists or not.


# Example Yaml file:

```yaml
# describe the source
source:
  # link | filepath
  type: URL
  # filepath or URL pointing to the file.
  location: https://data.bundesnetzagentur.de/Bundesnetzagentur/SharedDocs/Downloads/DE/Sachgebiete/Energie/Unternehmen_Institutionen/E_Mobilitaet/Ladesaeulenregister.csv
  # the format of the data. Options: CSV, SHAPE
  # SHAPE expects .zip file.
  data_format: CSV
options:
  # skip lines at the beginning
  skip_lines: 0
  # discard any rows that have null values
  discard_null_rows: false
  # how to deal with existing table. Options: ignore, replace, skip (default).
  if_table_exists: replace
# the name of the table in the database
table_name: EV_charging_stations
# the delimiter used for CSV datatype.
delimiter: ";"
table_cols:
  - name: Betreiber
    name_in_table: operator
    # if this is true, will discard any row that has this column as null. defaults to false.
    is_not_nullable: true
  - name: Bundesland
    name_in_table: state
    # the sql type of this column. defaults to VARCHAR(500)
    type: INT
```

# Set up Visual studio to take a path as argument in debug mode

To make the import of a `.yaml` file work when starting the application from inside Visual Studio you need to set it up in the properties.

1. right click on the solution -> properties.
2. go to Debug
3. click "open debug launch profiles UI"
4. set the arguments as `test.yaml` (or another yaml file) and the working directory as the `/yaml` directory in the projects directory.

# To Install and set up SQL Server locally

 - Download sql server developer version from [here](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
 - Then install sql server
 - After that download and install SQL Server Management Studio (SSMS) from [here](https://aka.ms/ssmsfullsetup)
 - Now you will be able to use sql server from SSMS.
 - In SSMS left click on db server then go to properties -> Security. Then in server authentication, select sql server and Windows authentication mode.
 - Then restart the sql server.
 - First create DB using below command:

>     IF EXISTS(select 1 from sys.databases where [name]='BIEDB')
>                    DROP DATABASE [BIEDB]
>     
>     GO
>     USE [master]
>     CREATE DATABASE [BIEDB]
>     GO
>     
>     USE [BIEDB]
>     GO



 - Now create user by following below step:
    1. In SSMS navigate to Security
    1. Then enter Login name
    1. Then select sql server authentication and enter password
    1. Then in User Mapping select db you created and also select db_owner

 - After the user is created, you need to give it permissions for that follow the below steps
    1. You to go into Database properties
    1. Then in to permissions 
    1. Then provide relevant permissions like create table and insert.

# To establish DB Connection

To establish connection with SQL server you need to pass follow environment variables:
>      - DB_NAME=BIEDB             // Specifies the name of the database.
>      - DB_PASSWORD=MyPass@1234   // Specifies the password for the SQL Server user profile.
>      - DB_SERVER=db              // Specifies the hostname or IP address of the SQL Server instance.
>      - DB_USERNAME=sa            // Specifies the SQL Server user profile name.
>      - DB_TYPE=SQL               // Specifies the type of database server being used.
>      - TRUSTED=False             // By setting false indicates that Windows Authentication is not used, and instead, SQL Server login credentials are provided.


*  For local use, you can pass environment variables by following these steps:
      1. right click on the solution -> properties.
      2. go to Debug
      3. click "open debug launch profiles UI"
      4. then set the environment variables

*  On server you can pass these parameter to DataPipeline service as environment variables in docker compose file.
 
# Csv-Importer documentation

The csv-importer is used to read the data from a given csv-file and prepares it for storage in the database. The path to the csv-file and other arguments are give via the yaml-file.

The csv-Importer can work with local csv-files (given as a file path) or remote csv-files (given has http-links).

The filtering process inside of the csv-importer includes:
*	Removing empty rows
*	Removing columns not mentioned in the yaml-file
*	Removing rows where fields, that are market not empty in the yaml-file, are empty.
