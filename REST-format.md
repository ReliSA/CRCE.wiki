# REST format
REST requests are handled by classes from module **modules/crce-rest-v2** in [package ws.jersey](https://github.com/ReliSA/CRCE/tree/dev/modules/crce-rest-v2/src/main/java/cz/zcu/kiv/crce/rest/v2/internal/ws/jersey) (for all possible commands please see ws.jersey package). These classes can consume and provide requests and responses in XML or JSON format. To specify what format you want to use you have to add one of these headers into request:
* `Content-Type: application/xml;` - for request (and response) in XML
* `Content-Type: application/json;` - for request (and response) in JSON

Data from DB (or from checking compatibility process) are mapped to value object from module **modules/crce-vo**. Classes for storing value objects are stored in [package model](https://github.com/ReliSA/CRCE/tree/dev/modules/crce-vo/src/main/java/cz/zcu/kiv/crce/vo/model). Mapping data into these value objects is done by [MappingServiceDozer](https://github.com/ReliSA/CRCE/blob/dev/modules/crce-vo/src/main/java/cz/zcu/kiv/crce/vo/internal/service/MappingServiceDozer.java) (in package internal.service). This mapper implements interface [MappingService](https://github.com/ReliSA/CRCE/tree/dev/modules/crce-vo/src/main/java/cz/zcu/kiv/crce/vo/service) (in service package).

### Example usage - getting metadata for resource through REST:
* `http://localhost:8080/rest/v2/metadata` - list all resources, copy resource's uuid
* `http://localhost:8080/rest/v2/metadata/<uuid>` - get list of all metadata for given resource