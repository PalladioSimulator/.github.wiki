# Prerequisites
<details>
  <summary>Before creating a release, ensure that all prerequisites are satisfied.</summary>
<br>

* Checkout all repositories ([Link](https://sdq.kastel.kit.edu/wiki/PCM_Development/Getting_Started#Working_with_Source_Code_Only))
* Before doing any batch changes using [Scripts](https://sdq.kastel.kit.edu/wiki/PCM_Development/Build_Infrastructure/Build_Tools#Scripts), the [branch protection](https://sdq.kastel.kit.edu/wiki/PCM_Development/Build_Infrastructure/Build_Tools#Disableing_Branch_Proctection_for_Administrators) needs to be adjusted.
* All projects are ready to be released
* If meta model has been changed, increment version in namespace URI and update version in all projects
* All bundle and feature versions have been updated to the new version -> [Link](https://sdq.kastel.kit.edu/wiki/PCM_Development/Build_Infrastructure/Upgrade_of_Eclipse_Version#Update_feature_and_bundle_versions_to_new_Palladio_release_version)
* The version information in the [PCM UI](https://github.com/PalladioSimulator/Palladio-Core-PCM/tree/master/bundles/org.palladiosimulator.pcm.ui) bundle has been updated
* Version in splash screen
* Version in about text of PalladioProduct extension
* All [manual test cases](https://jira.palladio-simulator.com/issues/?jql=type%20%3D%20Test%20AND%20status%20not%20in%20(invalid)%20ORDER%20BY%20project%20ASC) for the projects to be released have been successfully executed
* No [open issues](https://jira.palladio-simulator.com/issues/?jql=fixVersion%20%3D%20%22PCM%204.2%22%20AND%20status%20not%20in%20(Closed%2C%20Done%2C%20Invalid%2C%20Resolved)) for version to be released
* All nightly builds of bundles to be released work
* All examples have been migrated to work with nightly branch
</details>

# Release Process
To create a release, preform the following steps.
<details>
  <summary>Create and release a new target platform for new Eclipse version</summary><br>

1. Add a new target platform definition to the [Maven-Build-TargetPlatforms](https://github.com/MDSD-Tools/Maven-Build-TargetPlatforms)-Repository.
  * The list of features of the most recent eclipse version can be found [here](https://git.eclipse.org/c/epp/org.eclipse.epp.packages.git/tree/packages/org.eclipse.epp.package.modeling.product/epp.product).
  * Add the new target platform as target file for the target-platform-validation-plugin in the pom of the repository in order for it to be verified automatically.
2. Release a new version
  * Change version in the pom: Remove SNAPSHOT (<version>0.3.3-SNAPSHOT</version> --> <version>0.3.3</version>)
  * Merge to master so that the release is staged in Sonatype
  * Release in Sonatype (Staging Repositories -> Close -> Release)
3. Set new development version
  * Increment version number and append -SNAPSHOT (<version>0.3.3</version> --> <version>0.3.4-SNAPSHOT</version>)
  * Merge to master so that the release is staged in Sonatype
  * Release in Sonatype (Staging Repositories -> Close -> Release)
</details>


<details>
  <summary>Release new versions of parent POMs</summary><br>

### Release new MDSD-Tools/Maven-Build-Parents version
1. In [MDSD-Tools Build Parent](https://github.com/MDSD-Tools/Maven-Build-Parents), remove SNAPSHOT from eclipse-parent version <version>0.7.4-SNAPSHOT</version> --> <version>0.7.4</version>
    1. eclipse/pom.xml
    1. eclipse/product/pom.xml
    1. eclipse/updatesite/pom.xml
    1. eclipse/updatesite-notp/pom.xml
1. Create temporary branch, commit changes, push branch to GitHub
1. Use the existing GitHub Action Release to Sonatype to fully release the new version on [Sonatype](http://oss.sonatype.org/)
1. For all files in 1. increment version number and add SNAPSHOT (<version>0.7.4</version> --> <version>0.7.5-SNAPSHOT</version>)
1. Undo 2.
1. Commit to branch, push to GitHub, create pull request an let approve

### Release new PalladioSimulator/Palladio-Build-MavenParent version
1. In [PalladioSimulator Build Parent](https://github.com/PalladioSimulator/Palladio-Build-MavenParent), remove Remove SNAPSHOT from pom and parent version <version>0.7.4-SNAPSHOT</version> -> <version>0.7.4</version> and <parent> ... <version>0.7.4-SNAPSHOT</version> ... </parent> -> <parent> ... <version>0.7.4</version> ... </parent>
    1. product/pom.xml
    1. updatesite-notp/pom.xml
    1. updatesite/pom.xml
1. Follow 2. to 6. of [Maven-Build-Parents](https://sdq.kastel.kit.edu/wiki/PCM_Development/Build_Infrastructure/Maven-based_Build#Release_new_MDSD-Tools.2FMaven-Build-Parents_version)
</details>

<details>
  <summary>Make all Palladio project use the new parent version and update the individual target platform definitions</summary><br>

1. Update references to eclipse repository locations
    * Search in .XML, .target, .inf, .aggr und README.MD
    * http://download.eclipse.org/releases/>version</>subfolder</
    * http://download.eclipse.org/tools/orbit/downloads/>version</
    * http://download.eclipse.org/modeling/mdt/papyrus/updates/releases/>version</
    * https://download.eclipse.org/eclipse/updates/4.*/ (look [here](https://wiki.eclipse.org/Eclipse_Project_Update_Sites) for fitting version number)
    * do a text search for each repository and replace the old version with new version if appropriate
1. If possible: Change versions to 0.0.0 so the newest version in the repository is used. Exceptions apply to the following repositories:
    * Hamcrest
    * ...
1. Update tycho-pomless version, if newer compatible version is available ([Link](https://mvnrepository.com/artifact/org.eclipse.tycho.extras/tycho-pomless))
    * .mvn/extensions.xml <artifactId>tycho-pomless</artifactId>
    * If necessary, use versions released before the new eclipse release to avoid errors
</details>

<details>
  <summary>Increase the version of bundles/features to new release version</summary><br>

Set all versions of released artifacts to new release version, by using the [forked version](https://github.com/PalladioSimulator/Palladio-Build-MavenTychoVersionsPlugin) of tycho versions plugin.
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
  <summary>Release new version artefacts</summary><br>

* Ensure that the release update site aggregation file is up to date by regenerating it with the ant script located besides the aggregation file
* Perform a release for every project to be released
    * Adhere to the order used in the [nightly build job](https://build.palladio-simulator.com/view/all/job/Palladio%20Simulator%20-%20Nightly%20Build/) -> TODO: Add proper release order/dependency. The order is slightly different, as some projects from the nightly should not be released.
    * Start a parameterised build on the [build server](https://build.palladio-simulator.com/) with the release flag and the version set
    * Tag the commit used for the release on Github with the version number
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
