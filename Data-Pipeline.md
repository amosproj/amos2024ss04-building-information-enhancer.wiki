* CLI application
* one dataset per execution
* use a yaml file as input to describe source

# Example Yaml file:

```
# describe the source
source:
  # link | filepath
  type: URL
  location: https://data.bundesnetzagentur.de/Bundesnetzagentur/SharedDocs/Downloads/DE/Sachgebiete/Energie/Unternehmen_Institutionen/E_Mobilitaet/Ladesaeulenregister.csv
options:
  # skip lines at the beginning
  skip_lines: 0
  # discard any rows that have null values
  discard_null_rows: false
table_name: EV_charging_stations
delimiter: ";"
table_cols:
  - name: Betreiber
    name_in_table: operator
    type: string
  - name: Bundesland
    name_in_table: state
    type: string
```

# Set up Visual studio to take a path as argument in debug mode

To make the import of a `.yaml` file work when starting the application from inside Visual Studio you need to set it up in the properties.

1. right click on the solution -> properties.
2. go to Debug
3. click "open debug launch profiles UI"
4. set the arguments as `test.yaml` (or another yaml file) and the working directory as the `/yaml` directory in the projects directory.