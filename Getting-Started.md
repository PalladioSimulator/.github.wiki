This article gives initial information of how to change the PCM Bench implementation (Either develop new features for the PCM, fix bugs or change things).

The two basic option to work with Palladio code as follows:

# Working with a PCM Installation
1. Install the PCM Nightly as described in the [installation guide](https://github.com/PalladioSimulator/.github/wiki/Download-%26-Installation)
    * the installation instructions are sufficient
    * for development purposes, it is useful to also install the Developer Resources from the update site
1. Check out projects from Github and import them in Eclipse (only import projects you want to change)
    * Installed Palladio plugins will be used by default
    * Plugins in the Eclipse workspace override installed plugins when open (therefore, you can change and test code)
1. Some project (e.g. metamodel projects) require the generation of source code before the projects compile within Eclipse
    * Simple way: run the Maven build (e.g. mvn verify) to trigger the code generation
    * Advanced way: look for the appropriate MWE2 workflow (files end with ".mwe2") within the project and run it
1. Select "Run as Eclipse application"
    * All opened plugin projects will be compiled and integrated in the started Eclipse.
    * Switch to the Java perspective to see the run configuration.

# Working with Source Code Only
As an alternative to installing the PCM and some source code (as described in the previous section), you might want to omit the PCM installation and check out the whole source code instead. This is useful if you want to avoid any incompatibilities between installed and checked out PCM plugins, or if you want a full overview over all source code affected by your change. However, you have to also install all dependencies. Proceed as follows:

1. Install a supported Eclipse (see [installation guide](https://github.com/PalladioSimulator/.github/wiki/Download-%26-Installation) for required version)
1. Install required Eclipse features:
    1. Install everything from a non-Palladio repository that is mentioned in our [aggregated update site](https://github.com/PalladioSimulator/Palladio-Build-UpdateSite/blob/master/palladiosimulator.aggr)
    1. TODO: Clarify instructions
1. Check out the source code from Github
    1. all non-archived repos: curl -s https://api.github.com/orgs/PalladioSimulator/repos?per_page=200 | jq -c '.[] | select( .archived == false).clone_url' | xargs -n 1 git clone
    1. Import the projects via the import feature for existing projects of Eclipse

Notes:
1. Ensure that your project is configured to UTF-8 file encoding
1. Ensure using our [coding conventions](https://github.com/PalladioSimulator/Palladio-Build-CodingConventions)