# Welcome to CRCE!

Component Repository with Compatibility Evaluation is a research project by the [Reliable Software Architectures group](https://relisa.kiv.zcu.cz/) at University of West Bohemia, Pilsen, CZ.  The idea behind CRCE is described in two research papers: [Ensuring Component Application Consistency on Small Devices: A Repository-Based Approach](http://www.computer.org/csdl/proceedings/seaa/2012/4790/00/4790a109-abs.html) and [Repository and meta-data design for efficient component consistency verification](http://www.sciencedirect.com/science/article/pii/S0167642314002925).

The old project wiki is at [Assembla.com project page](https://app.assembla.com/spaces/crce/wiki).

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
* [Web services comparator](Web-services-comparator)
