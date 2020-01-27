# Metadata API - data structures

TODO

* add logical/domain model (updated version of https://ars.els-cdn.com/content/image/1-s2.0-S0167642314002925-gr004.jpg)
* describe namespaces (from https://app.assembla.com/spaces/crce/wiki/Metadata_API_model)
* list existing defined namespaces (from https://app.assembla.com/spaces/crce/wiki/Metadata_logical_definition_overview)

CRCE metadata API represents basic objects which are used and maintained inside of CRCE. Logical relations between those artefacts can be seen on this diagram (for more informations about implementation, please see javadoc which could be generated during build):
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

# Data in database
If plugin has to be able to store metadata, it has to implement [MetadataDao](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-dao-api/src/main/java/cz/zcu/kiv/crce/metadata/dao/MetadataDao.java) interface from **core/crce-metadata-dao-api**. There is currently primarly used MongoDB database engine as storage unit which has DAO implementation in [core/crce-metadata-dao-mongodb](https://github.com/ReliSA/CRCE/tree/dev/core/crce-metadata-dao-mongodb/src/main/java/cz/zcu/kiv/crce/metadata/dao/mongodb) module. MetadataDao interface is implemented by class [BaseMongoDao](https://github.com/ReliSA/CRCE/blob/dev/core/crce-metadata-dao-mongodb/src/main/java/cz/zcu/kiv/crce/metadata/dao/mongodb/BaseMongoDao.java). This class handles all work with the database. Mapping between stored format and system format is handled by mappers in [mapper package](https://github.com/ReliSA/CRCE/tree/sar-2019/core/crce-metadata-dao-impl/src/main/java/cz/zcu/kiv/crce/metadata/dao/internal/mapper). These mappers are using objects from [db package](https://github.com/ReliSA/CRCE/tree/sar-2019/core/crce-metadata-dao-impl/src/main/java/cz/zcu/kiv/crce/metadata/dao/internal/db) to map results from DB to system objects or system objects to DB queries.