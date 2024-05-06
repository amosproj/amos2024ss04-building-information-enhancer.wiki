Welcome to the amos2024ss04-building-information-enhancer wiki!

The infrastructure of the backend is split into four components:
-	API Project
-	Database
-	Preprocessing
-	Data pipeline

![image](https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/131356247/5d2eebe5-5586-4887-ab35-93e6bcb706ab)

**API Project:**

The API project receives the requests from the frontend. Based on the request the data is read from the database. This data is processed and send to the frontend.

**Database:**

The database stores the data from the csv-source files, the pre-processed data and information about the datasets.

**Preprocessing:**

The preprocessing reads the raw data from the database. Does some calculations and filtering, and saves the new data in the database.

**Data pipeline:**

The data pipeline reads the data from a given csv-source file. This data gets parsed and filtered, and is the stored in the database. 
