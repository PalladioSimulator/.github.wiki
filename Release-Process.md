# Prerequisites
<details>
  <summary>Before creating a release, ensure that all prerequisites are satisfied.</summary>
<br>

* Checkout all repositories
* All projects are ready to be released
* If meta model has been changed, increment version in namespace URI and update version in all projects
* All bundle and feature versions have been updated to the new version
* The version information in the [PCM UI](https://github.com/PalladioSimulator/Palladio-Core-PCM/tree/master/bundles/org.palladiosimulator.pcm.ui) bundle has been updated
* Version in splash screen
* Version in about text of PalladioProduct extension
* All [manual test cases](https://jira.palladio-simulator.com/issues/?jql=type%20%3D%20Test%20AND%20status%20not%20in%20(invalid)%20ORDER%20BY%20project%20ASC) for the projects to be released have been successfully executed
* No [open issues](https://jira.palladio-simulator.com/issues/?jql=fixVersion%20%3D%20%22PCM%204.2%22%20AND%20status%20not%20in%20(Closed%2C%20Done%2C%20Invalid%2C%20Resolved)) for version to be released
* All nightly builds of bundles to be released work
* All examples have been migrated to work with nightly branch
</details>

# Release Process
To create a release, preform the following steps. You can also use the [Palladio Release Script](TODO_LINK_TO_SCRIPT) to automate a lot of the release steps.
<details>
  <summary>Create and release a new target platform for new Eclipse version</summary><br>

1. Add a new target platform definition to [Maven-Build-TargetPlatforms](https://github.com/MDSD-Tools/Maven-Build-TargetPlatforms).
     * The list of features of the most recent eclipse version can be found [here](https://github.com/eclipse-packaging/packages/blob/master/packages/org.eclipse.epp.package.modeling.product/epp.product).
     * Add the new target platform as target file for the target-platform-validation-plugin in the pom of the repository in order for it to be verified automatically.
2. Release a new version of [Maven-Build-TargetPlatforms](https://github.com/MDSD-Tools/Maven-Build-TargetPlatforms)
     * Update version in the pom:
  
        ```<version>0.3.8</version>``` --> ```<version>0.3.9</version>```
     * Merge to master so that the release is staged in Sonatype
     * Release in Sonatype (Staging Repositories -> Close -> Release)
</details>


<details>
  <summary>Release new versions of parent POMs</summary><br>

The "main" parent POM is located in [Maven-Build-Parents](https://github.com/MDSD-Tools/Maven-Build-Parents).
If you release a new target platform or version of the parent POM do the following like in [this commit](https://github.com/MDSD-Tools/Maven-Build-Parents/commit/fccdfd8c0021786d20258aaefcbcea783bed7c1a).

1. Add a new parent POM version
     * Add a new parent POM version (**0.8.10** in the commit above)
     * Replace the old target platform version with the new one (**2023-09** in the commit above)
     * Replace the old orbit version with the new one (**4.29.0** in the commit above)
</details>

<details>
  <summary>Make all Palladio project use the new parent version and update the individual target platform definitions</summary><br>

1. Update the parent POMs of all Palladio Simulator repos which will be released
     * Replace the old version of the artifactId **eclipse-parent-updatesite** with the new one
        ```
        <parent>
		      <groupId>org.palladiosimulator</groupId>
		      <artifactId>eclipse-parent-updatesite</artifactId>
		      <version>0.8.10</version>
        </parent>
        ```
2. Update references to eclipse repository locations
    * Search in .XML, .target, .inf, .aggr und README.MD
    * http://download.eclipse.org/releases/>version</>subfolder</
    * https://download.eclipse.org/tools/orbit/simrel/orbit-aggregation/release>version</
    * http://download.eclipse.org/modeling/mdt/papyrus/updates/releases/>version</
    * do a text search for each repository and replace the old version with new version if appropriate
3. If possible: Change versions to 0.0.0 so the newest version in the repository is used. Exceptions apply to the following repositories:
    * Hamcrest
    * ...
4. Update tycho-pomless version, if newer compatible version is available ([Link](https://mvnrepository.com/artifact/org.eclipse.tycho.extras/tycho-pomless))
    * .mvn/extensions.xml <artifactId>tycho-pomless</artifactId>
    * If necessary, use versions released before the new eclipse release to avoid errors
</details>

<details>
  <summary>Increase the version of bundles/features to new release version</summary><br>

Update versions in **.xml** **.target** **.inf** **.aggr** **.md** **.MF** and **.product** files:

  * ```<version>5.3.0-SNAPSHOT</version>``` --> ```<version>5.3.1-SNAPSHOT</version>```
  * ```5.3.0.qualifier``` --> ```5.3.1.qualifier```
  * ```bundle-version=5.3.0``` --> ```bundle-version=5.3.1```
  * ```version=5.3.0``` --> ```version=5.3.1```

```
[TODO] obsolete? :
Set all versions of released artifacts to new release version, by using the [forked version](https://github.com/PalladioSimulator/Palladio-Build-MavenTychoVersionsPlugin) of tycho versions plugin.
```


Do **not** update the bundle/feature versions for the following repositories, as there exist dependencies to third-party tools, licenses, etc. that could result in errors:
* Palladio-Build-BuckminsterToTychoMigrationPlugin
* Palladio-Build-DependencyTool
* Palladio-Build-MavenJavaDocPlugin
* Palladio-Build-MavenParent
* Palladio-Build-MavenTP
* Palladio-Build-MavenTPPlugin
* Palladio-Build-MavenTychoVersionsPlugin
* Palladio-Supporting-Branding
* Palladio-ThirdParty-PerformanceModeleXtractor
* Palladio-ThirdParty-Wrapper
* Palladio-ThirdParty-YakinduStateCharts
</details>

<details>
  <summary>Build/Release new version artefacts</summary><br>

```
[TODO] obsolete? :
1. Ensure that the release update site aggregation file is up to date by regenerating it with the ant script located besides the aggregation file
```
  

1. If your release contains [Palladio-Analyzer-SimuLizar](https://github.com/PalladioSimulator/Palladio-Analyzer-SimuLizar) exclude its tests for the first build. Just remove the test directory from the repository and push it.

2. Build every project to be released
    * Use [Palladio-Build-Release](https://github.com/PalladioSimulator/Palladio-Build-Release) to build the repositories which are part of the release
      * Add proper release order/dependency. The order is slightly different, as some projects from the nightly should not be released.
    * Run the workflow of Palladio-Build-Release on the master or your custom branch
    * If [Palladio-Analyzer-SimuLizar](https://github.com/PalladioSimulator/Palladio-Analyzer-SimuLizar) is included in your release, you need to build it a second time. The first time without its tests and the second time including its tests.
      * If the first build was successful, you can add the tests for Palladio-Analyzer-SimuLizar back and push it
      * Change the workflow of Palladio-Build-Release so that it only contains Palladio-Analyzer-SimuLizar and Palladio-Build-UpdateSite like in [this commit](https://github.com/PalladioSimulator/Palladio-Build-Release/blob/7048baa604240f324da7b04f7c8c3ab90395f3cb/.github/workflows/release.yml)
      * Then start the workflow a second time


3. If the build was successful, tag the commit used for the release on GitHub with the version number (e.g. releases/5.3.1)
</details>

<details>
  <summary>Create marketplace entry</summary><br>

Remember to adhere to the [template](https://sdq.kastel.kit.edu/wiki/Eclipse_Marketplace) and add all [PCM strategists](https://sdq.kastel.kit.edu/wiki-intern/Rollen/PCM_Strategisch) to the owners list.
</details>

<details>
  <summary>Update documentation</summary><br>

* Create a new wiki page for the release (adhere to the structure of [existing wiki pages](https://sdq.kastel.kit.edu/wiki/PCM_4.1))
    * create release notes based on [solved and integrated (no pending pull requests) JIRA issues](https://jira.palladio-simulator.com/issues/?jql=fixVersion%20%3D%20%22PCM%204.2%22%20AND%20resolution%20in%20(Done%2C%20Fixed))
    * if fix version might not always be set correctly, the issues [resolved since last release](https://jira.palladio-simulator.com/issues/?jql=status%20in%20(Closed%2C%20Done%2C%20Resolved)%20and%20resolution%20not%20in%20(%22Won%27t%20Do%22%2C%20%22Won%27t%20Fix%22%2C%20Duplicate%2C%20%22Cannot%20Reproduce%22%2C%20Incomplete)%20and%20resolutiondate%20%3E%202019-11-27) might be helpful
    * update system requirements (Java, Eclipse version)
    * update notes about migration of models (if required)
* Create a section for the release on the [PCM Installation](https://sdq.kastel.kit.edu/wiki/PCM_Installation) page
* Update the redirect from the [PCM stable](https://sdq.kastel.kit.edu/wiki/PCM_stable) page to the new release page
* Add the release to [PCM Releases](https://sdq.kastel.kit.edu/wiki/PCM_Releases)
* Update release version number on [Palladio Component Model](https://sdq.kastel.kit.edu/wiki/Palladio_Component_Model) in section 'Installation -> Download Palladio-Bench Release XY'
</details>

<details>
  <summary>Update Palladio Website</summary><br>

Updating Palladio website content shall be done via typo3 webinterface

* Open https://www.palladio-simulator.com/typo3/ and login with your ATIS credentials
* Edit the following content sections
    * Update [header image](https://svnserver.informatik.kit.edu/i43/svn/marketing/PCM/Webseiten%C3%BCberarbeitung/Grafik/) with latest version number
    * Update version and links in section Tools - Download
    * Create a new release news entry visible in section Menu -> AboutPalladio -> Drop-down menu 'News'
        * Tab 'General'
            * Select in the left-hand menu WEB -> 'News Administration'
            * Select in the SDQ-Typo3 Tree view -> News storage => the News administration details view is displayed
            * Click the button 'Create new news record' on top of page of the displayed details view => a form to create the 'News' entry is displayed
            * Fill out the form with all required information
        * Tab 'Media'
            * Prerequisite: the icon is uploaded to left-hand menu File-list -> News -> <new release folder>
            * Upload news icon in section Media file
            * Set Image Metadata: Check 'Show in view, specify Title, Alternative Text and Description
        * Tab 'Categories'
            * Check 'Palladio News'
            * Click button 'Save' to publish new news entry
</details>

<details>
  <summary>Update versions in JIRA</summary><br>

Each project in JIRA has a set of versions, which can be selected in issues. After a release, we have to release the version corresponding to the released version and add a new version for the next release. Releasing the existing version adds the version to the list of released version, which eases the selection of appropriate versions in the issue. A new version is, obviously, necessary to keep track of issues, which shall be solved with the next release.

The versions have to be changed for each project, which has been released, individually. Because this affects many projects, it is beneficial to use the script below. The script uses a heuristic to find relevant projects: Every project, which has a defined version (e.g. PCM 5.0) will receive a new version and the defined version will be released. The following steps allow releasing a defined version in batch mode.

* Requires bash, curl and [jq](https://stedolan.github.io/jq/) to be installed
* Create a personal access token at [Atlassian](https://id.atlassian.com/manage-profile/security/api-tokens)
* Adjust the variables in the script below
* Run the script
```
#!/bin/bash

# Constants
USER=first.second@kit.edu
TOKEN=INVALID
DOMAIN=palladio-simulator.atlassian.net

# Input parameters
OLDVERSION="PCM 5.0"
OLDDESCRIPTION="2020-12 release"
NEWVERSION="PCM 5.1"
NEWDESCRIPTION="Upcoming release"

# no changes required after this line

APIURL="https://$DOMAIN/rest/api/3"
TODAY=$(date +"%Y-%m-%d")

# find all projects
PROJECT_QUERY_JSON=$(curl -s --request GET \
  --url "$APIURL/project" \
  --user "$USER:$TOKEN" \
  --header 'Accept: application/json')
echo "Found projects"
echo $PROJECT_QUERY_JSON | jq -r '.[] | "\t" + .id + " " + .name'
echo

PROJECT_IDS=$(echo $PROJECT_QUERY_JSON | jq -r '[.[].id]|join(" ")')
for PROJECT_ID in $PROJECT_IDS; do
    echo "Processing $PROJECT_ID"

    # test if old version is available
    OLDVERSIONID=$(curl -s --request GET \
      --url "$APIURL/project/$PROJECT_ID/versions" \
      --user "$USER:$TOKEN" \
      --header 'Accept: application/json' \
      | jq -r ".[] | select(.name == \"$OLDVERSION\").id")
    if [ -z "$OLDVERSIONID" ]; then
        echo -e "\tNo version $OLDVERSION found. Skipping project."
        continue
    fi

    # release old version
    curl -s --request PUT \
    --url "$APIURL/version/$OLDVERSIONID" \
    --user "$USER:$TOKEN" \
    --header 'Accept: application/json' \
    --header 'Content-Type: application/json' \
    --data "{\"releaseDate\": \"$TODAY\", \"released\": true, \"description\": \"$OLDDESCRIPTION\"}"

    # create new version
    curl --request POST \
    --url "$APIURL/version" \
    --user "$USER:$TOKEN" \
    --header 'Accept: application/json' \
    --header 'Content-Type: application/json' \
    --data "{\"name\": \"$NEWVERSION\", \"description\": \"$NEWDESCRIPTION\", \"projectId\": $PROJECT_ID}"

done
```
</details>

<details>
  <summary>Publish release</summary><br>

* Announce release via mail by using the [Palladio mailing list](https://sdqweb.ipd.kit.edu/wiki-intern/Mailinglisten/palladio)
* Create tweet announcing new release using Twitter account; account details available at [Passwörter Palladio Social Media Accounts](https://sdqweb.ipd.kit.edu/wiki-intern/Passw%C3%B6rter)
</details>