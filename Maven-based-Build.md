![Parent_POMs_Hierarchy](https://github.com/user-attachments/assets/04c6b6fe-2c56-4736-8cc8-c2d7319c6acc)

For further detail (e.g., what the POMs cover and differences between them), please refer to the respective repository: [Palladio Build Parent POMs](https://github.com/PalladioSimulator/Palladio-Build-MavenParent)

# Custom Maven Plugins
We use a set of custom maven plugins to meet some specific requirements. In the following, we describe these plugins as well as the specific requirements addressed by the plugins.

## Target Platform Refresher
The source code is available on [Github](https://github.com/PalladioSimulator/Palladio-Build-MavenTPPlugin). The plugin is deployed to [maven central](https://search.maven.org/search?q=g:org.palladiosimulator%20a:tycho-tp-refresh-maven-plugin).

Requirements:

* Merge multiple target platform definitions into one definition
* Filter entries of target platform definition

The target platform refresher is a maven lifecycle extension. It evaluates properties of the root POM, builds a target platform definition and provides it via a virtual project. The target platform plugin of maven tycho can refer to the virtual project to use the generated target platform definition. For a full documentation, please refer to the [Github repository](https://github.com/PalladioSimulator/Palladio-Build-MavenTPPlugin).

## Tycho JavaDoc Plugin
The source code is available on [Github](https://github.com/PalladioSimulator/Palladio-Build-MavenJavaDocPlugin). The plugin is deployed to [maven central](https://search.maven.org/search?q=g:org.palladiosimulator%20a:tycho-document-bundle-plugin).

Requirements:

* Generate a JavaDoc documentation for a whole project consisting of multiple bundles

The JavaDoc plugin is a fork of the [tycho-document-bundle-plugin](https://www.eclipse.org/tycho/sitedocs/tycho-extras/tycho-document-bundle-plugin/plugin-info.html). The introduced difference is that the plugin also considers the source folders of all projects, on which the current project depends. By adding the plugin to the lifecycle of the updatesite project, JavaDoc for all code shipped via the updatesite is generated. For a full documentation, please refer to the [Github repository](https://github.com/PalladioSimulator/Palladio-Build-MavenJavaDocPlugin).

# Release New Versions of Palladio Build Parent POMs
1. In [Palladio Build Parent POMs](https://github.com/PalladioSimulator/Palladio-Build-MavenParent), remove the `-SNAPSHOT` suffix from the `eclipse-parent` version in the following files.  
   For example, change `<version>0.7.4-SNAPSHOT</version>` to `<version>0.7.4</version>`:
   - `eclipse/pom.xml`
   - `eclipse/product/pom.xml`
   - `eclipse/updatesite/pom.xml`
   - `eclipse/updatesite-notp/pom.xml`
1. Create a temporary branch, commit the changes, and push the branch to GitHub.
1. Use the existing GitHub Action "Release to Sonatype" to fully release the new version on [Sonatype](http://oss.sonatype.org/).
1. In all files from step 1, increment the `eclipse-parent` version and add the `-SNAPSHOT` suffix to prepare for the next development cycle.  
   For example, update `<version>0.7.4</version>` to `<version>0.7.5-SNAPSHOT</version>`.
1. Revert the temporary branch created in step 2.
1. Commit to branch, push to GitHub, create pull request, and have it approved.
</details>