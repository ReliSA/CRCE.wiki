## Dependencies and Technologies Used
The functionality includes a module `crce-component-collection`. Management and support is integrated in the `crce-webui-v2` module of the graphical user interface web application. The functionality allows you to manage the life cycle of artefact sets. The existing Mongo DB database system is used to store collection records. The collection record is identified by a unique _id string in the database. Furthermore, the record contains the name, version, list of resources included (their id records in the Mongo database). Other record entries are a list of configuration parameters and version range defined artifacts. The function also allows you to export a set of artifacts, including their metadata in XML format, to archive ZIP. 
## Build notes

## Usage

## Author

Roman Pesek, 2019