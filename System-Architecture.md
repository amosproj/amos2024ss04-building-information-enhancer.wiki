## ⛓️ System Architecture

The overall architecture of our system can be seen in the diagram below, with a detailed description of individual components below the diagram.

![Reworked_BE_Architecture drawio](https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/9498156/aa540414-addb-41d9-9f25-36d7aefb5740)

## 💻 Frontend

## ⛩️ API Gateway

Following the principles of the API Gateway, it is the first and only backend component to which the Frontend container connects to. Our gateway provides all necessary API endpoints for accessing our backend micro-services, with its main function being HTTP Request routing and propagation of requests to appropriate backend services. We provide the following endpoints:

- `getDatasetLists` - queries metadata database and provides a list of all available datasets that can be queried, including their name, ID, a short description, and the main menu icon. 
- `getDatasetMetadata` - queries metadata database and requires a dataset ID to be passed. Returns the metadata of a specific dataset, including its map marker type, map icon, and minimum zoom level.
- `getDatasetVieportData` - returns the data for a specified viewport window and the requested dataset. This endpoint corresponds to the viewport of the map window on the Frontend, with top-left and bottom-right coordinates of the map and the zoom level. Returns a list of datapoints in the `JSON FeatureCollection` format.
- `getLocationData` - returns data corresponding to a specific location (coordinate or area), querying all available datasets in the spatial database.

Lastly, the communication between the frontend and the API Gateway happens through REST HTTP Requests with GeoJSON as a payload.
 

## 📊 Metadata Database

## 📦 API Composer

## 🗺️ Geospatial Databases

## 🔌 Data Pipeline
For more information about the Data Pipeline, visit a dedicated [Data Pipeline](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/Data-Pipeline) page.