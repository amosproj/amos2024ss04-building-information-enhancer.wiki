# Metadata Object

This is how a metadata object is structured:

```
{
    basicData: {
      DatasetId: "EV_charging_stations",
      Name: "Charging stations",
      ShortDescription: `Locations of all charging stations in Germany.`,
      Icon: '<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" fill="#000000" viewBox="0 0 256 256"><path d="M134.62,123.51a8,8,0,0,1,.81,7.46l-16,40A8,8,0,0,1,104.57,165l11.61-29H96a8,8,0,0,1-7.43-11l16-40A8,8,0,1,1,119.43,91l-11.61,29H128A8,8,0,0,1,134.62,123.51ZM248,86.63V168a24,24,0,0,1-48,0V128a8,8,0,0,0-8-8H176v88h16a8,8,0,0,1,0,16H32a8,8,0,0,1,0-16H48V56A24,24,0,0,1,72,32h80a24,24,0,0,1,24,24v48h16a24,24,0,0,1,24,24v40a8,8,0,0,0,16,0V86.63A8,8,0,0,0,229.66,81L210.34,61.66a8,8,0,0,1,11.32-11.32L241,69.66A23.85,23.85,0,0,1,248,86.63ZM160,208V56a8,8,0,0,0-8-8H72a8,8,0,0,0-8,8V208Z"></path></svg>',
    },
    additionalData: {
      Icon: '<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" fill="#000000" viewBox="0 0 256 256"><path d="M134.62,123.51a8,8,0,0,1,.81,7.46l-16,40A8,8,0,0,1,104.57,165l11.61-29H96a8,8,0,0,1-7.43-11l16-40A8,8,0,1,1,119.43,91l-11.61,29H128A8,8,0,0,1,134.62,123.51ZM248,86.63V168a24,24,0,0,1-48,0V128a8,8,0,0,0-8-8H176v88h16a8,8,0,0,1,0,16H32a8,8,0,0,1,0-16H48V56A24,24,0,0,1,72,32h80a24,24,0,0,1,24,24v48h16a24,24,0,0,1,24,24v40a8,8,0,0,0,16,0V86.63A8,8,0,0,0,229.66,81L210.34,61.66a8,8,0,0,1,11.32-11.32L241,69.66A23.85,23.85,0,0,1,248,86.63ZM160,208V56a8,8,0,0,0-8-8H72a8,8,0,0,0-8,8V208Z"></path></svg>',
      Type: "markers",
      DataType: "CSV",
      LongDescription: `A map of EV charging stations displays the locations of electric vehicle charging points located in Germany, helping drivers plan routes and manage charging needs. It is essential for supporting the adoption and convenience of electric vehicles.`,
      MinZoomLevel: 11,
      MarkersThreshold: -1,
      DisplayProperty: "name",
      Tables: [],
    },
  }
```

# Datapipeline

After inserting data into the databases the datapipeline will also add information about this data to the metadata database.

- Every datasource (yaml file) has an associated dataset.
- Every dataset has an entry in the metadata database.
- The array `Tables` in the `AdditionalData` object of this entry holds a record of every table associated with the dataset. This record is created by the datapipeline. The record saves:
  - the name of the table.
  - the number of lines in the table.
  - the bounding box of the geometry data in the table.

# Api Composer

In the Api Composer the metadata is used to enable querrying of whole datasets instead of individual tables.

How a request for objects in a bounding box from a dataset is handled:
- first the metadata for that dataset is requested from the metadata database.
- a `DatasetHandler` for the Type of the dataset is created. (`SHAPE`, `CSV`,...)
- the `DatasetHandler` used the records listed in the metadatas `Tables` field to determine wich tables to querry and creates the needed return objects.

# How to add new datasets

To add a new dataset you have to manually add an object to the array in the file: `/backend/metadata-database/init-db.js`.

The updating of the table data happens in the `MetadataDbHelper` class (`/backend/lib/BieMetadata/MetadataDbHelper.cs`) which is called from the datapipeline.

Depending on the type of the dataset it might require a new implementation of `IDatasetHandler` in the Api Composer.