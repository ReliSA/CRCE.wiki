# WIP:Architecture

This page is based on [old assembla wiki page](https://app.assembla.com/spaces/crce/wiki/Project_structure).

Overall repository architecture

todo: arch picture

## Project structure

![Project structure diagram](https://i.imgur.com/xbNTq4V.png)

`/` (cz.zcu.kiv.crce:crce-reactor)

- Reactor for whole project build. 
- Global information about project.
- Modules, profiles, repositories and distribution management declaration.
- System properties used by PAX on mvn pax:provision or mvn pax:run.

`/poms` (cz.zcu.kiv.crce.crce-reactor.build:shared-plugin-settings)

- Shared projects setting for modules (sub-projects).
- Plugin management.
- Dependency management.

`/poms/compiled` (cz.zcu.kiv.crce.crce-reactor.build:compiled-bundle-settings)

- Build settings for bundles compiled from sources.

`/poms/wrappers` (cz.zcu.kiv.crce.crce-reactor.build:wrapper-bundle-settings)

- Build settings for bundles created by wrapping non-OSGi library.

`/provision` (cz.zcu.kiv.crce.crce-reactor.build:provision)

- Additional dependencies which will be provided to running OSGi container launched by mvn pax:provision or mvn pax:run.

`/crce-...` (cz.zcu.kiv.crce:crce-...)

- Sub-projects for regular modules.
- Compiled bundles if its parent is /poms/compiled.
- Wrapped 3rd party libraries if its parent is /pom/wrappers.

`/crce-target` (cz.zcu.kiv.crce:crce-target, not on picture)

- Creates bundled stand-alone distribution package with application.

## Maven scopes

Regular module should use scope provided for its dependencies. This scope is similar to scope compile, but provided dependency it is not resolved as transitive – it's expected that it will be provided by runtime environment (OSGi container). It's useful to declare dependencies as provided in dependency management (in /poms sub-project) so it's not needed to declare the scope in each particular module which uses that dependency.

PAX provision (mvn pax:provision or mvn pax:run) provides dependencies declared in modules (including dependencies with scope provided) unles they are declared as optional. Additional libraries / 3rd party bundles which are not declared as a dependency in any sub-project (e.g. logging implementation) may be provided by declaring as a dependency in /provision sub-project; scope type is not too important here.

crce-target sub-project won't add any dependency to distribution package built by it so each artifact including all CRCE modules must be declared as dependencies. Scope declaration is important for that into which directory in distribution package will dependendies be placed (it helps to distinguish CRCE modules and 3rd party libaries):

 - _provided_ dependencies will be placed into 'required-bundles' directory,
 - _runtime_ dependencies will be placed into 'crce-bundles' directory.
