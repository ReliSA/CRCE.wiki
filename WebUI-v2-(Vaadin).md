## New graphical user environment module for CRCE `crce-webui-v2`
### User documentation
The following chapters describe the recommended assembly procedure, installation of the application, and a complete user guide.

### Assembly and installation
A complete repository project, including new web interface modules and support for downloading artifacts from external sources, is available in the CRCE project repository in the Git distributed version management system:

[https://github.com/ReliSA/crce/tree/rpesek](https://github.com/ReliSA/crce/tree/rpesek)

Assembly and installation can be done with a command: `mvn install` in the case of saved mvn paths in `$HOME_PATH` or `<maven_path> mvn install`. If the build fails due to the inaccessibility of the packages from the _thitd-party_ folder, it is recommended to build these modules first and then run the CRCE installation. After successful installation of the project to a local repository, you can run the `mvn pax:run` command in the modules folder in the project. Even before you run it, you must have the Mongo database system installed and running for proper functionality.

### Program control
After successfully running CRCE, the new application is available at: [http://server_address:8080/crce-webui](http://server_address:8080/crce-webui), where the `server_address` is the address of the computer where the storage program is running. Figure 1 is an example of a sign-in page.
