# Metadata API - data structures

TODO

* add logical/domain model (updated version of https://ars.els-cdn.com/content/image/1-s2.0-S0167642314002925-gr004.jpg)
* describe namespaces (from https://app.assembla.com/spaces/crce/wiki/Metadata_API_model)
* list existing defined namespaces (from https://app.assembla.com/spaces/crce/wiki/Metadata_logical_definition_overview)

CRCE metadata API represents basic objects which are used and maintained inside of CRCE. Relations between those artefacts can be seen on this diagram:
<a href="https://github.com/ReliSA/CRCE/blob/sar-2019/arch/metadata.png">![Metadata API diagram](https://raw.githubusercontent.com/ReliSA/CRCE/sar-2019/arch/metadata.png)</a>

All objects marked with label _Entity_ extends [`Entity`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Entity.java) interface. 
[`Property`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Property.java), [`Capability`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Capability.java), [`Requirement`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Requirement.java) and [`Resource`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Resource.java) also implement [`EqualityComparable`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/EqualityComparable.java) interface which enables deeper comparation.

* [`Resource`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Resource.java) - artifact which is uploaded, indexed and stored inside of CRCE
* [`Property`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Property.java) - property of given Resource
* [`Capability`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Capability.java) - properties which are provided by given Resource
* [`Requirement`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Requirement.java) - properties which are required by given Resource
* [`Attribute`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/Attribute.java) - represents one attribute of given metadata type
   * [`AttributeType`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/AttributeType.java) - information about data type of `Attribute`
* [`Store`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-repository-api/src/main/java/cz/zcu/kiv/crce/repository/Store.java) - object which stores all metadatas
* [`MetadataFactory`](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-api/src/main/java/cz/zcu/kiv/crce/metadata/MetadataFactory.java) - object which provides creation of metadatas

