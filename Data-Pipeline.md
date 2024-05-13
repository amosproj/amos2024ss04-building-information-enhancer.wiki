# Set up Visual studio to take a path as argument in debug mode

To make the import of a `.yaml` file work when starting the application from inside Visual Studio you need to set it up in the properties.

1. right click on the solution -> properties.
2. go to Debug
3. click "open debug launch profiles UI"
4. set the arguments as `test.yaml` (or another yaml file) and the working directory as the `/yaml` directory in the projects directory.