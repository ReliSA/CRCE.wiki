# Welcome to CRCE!

Component Repository with Compatibility Evaluation is a research project by the [Reliable Software Architectures group](https://relisa.kiv.zcu.cz/) at University of West Bohemia, Pilsen, CZ. 

The old wiki is at [Assembla.com project page](https://app.assembla.com/spaces/crce/wiki).

## Using CRCE

The [default source Readme](https://github.com/ReliSA/CRCE/tree/dev#crce---component-repository-supporting-compatibility-evaluation) describes how to build and run the thing.

Given that the meta-data of indexed resources can be rather complex, the Web UI should be understood as only a "general preview" on the resources.  Details are better studied via the REST API.  Typical workflow:

1. find resource in Web UI, via Repository > Store
2. select the resource, open the Detail
3. copy the Properties > Id UUID string
4. paste it after the [REST resource metadata endpoint](http://localhost:8080/rest/v2/metadata/)

## The Architecture of CRCE

Application architecture is described in separate [CRCE Architecture](Architecture) page (work still in progress).

## CRCE Modules

Core

* [WebUI v2 (Vaadin based)](WebUI-v2-(Vaadin))

Experimental / research oriented

* [Web Services indexer](WS-indexer)
* [REST implementation indexer](REST-impl-indexer)
* [Component collection](Component-collection)

## Java 11
Tested on OpenJDK 11.0.4

Some bundles (mostly those from the third parties) either require a particular version of OSGi runtime environment or require the capability `osgi.ee` to be set to a specific value. This may or may not work with newer versions of Java and to avoid runtime problems, these requirements need to be removed.

To remove them, it is necessary to edit manifest (`META-INF/MANIFEST.MF`) of such bundle and remove lines containing: `Require-Capability: osgi.ee;` or `Bundle-RequiredExecutionEnvironment: J2SE-`. This is done in the `deploy/prepare-bundles.sh` script.

An ideal solution would be to either found newer version of such bundles or replace them with different bundles with the same functionality. This however may introduce compatibility issues (as some other bundles may depend on the current versions) or may not even be possible (replacement bundle does not exist).


### PAX plugin abandoned

When running CRCE compiled on Java 11 by [PAX plugin](https://mvnrepository.com/artifact/org.ops4j/maven-pax-plugin), `java.lang.UnsupportedClassVersionError` exception may occur during startup. The runtime (Apache Felix) used by PAX (the most current plugin version is 1.6.0 at the time of writing) only supports classfile versions up to 52.0 (Java 8). Because of this PAX is not used anymore and CRCE can be run in Docker or manually (user can copy bundles to his own Felix instance).
