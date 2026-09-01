> [!WARNING]
> ### This page is deprecated!
> The documentation for the Maven-based build has been moved and integrated into the repository README.
> 
> Please refer to the **[Palladio-Build-MavenParent README](https://github.com/PalladioSimulator/Palladio-Build-MavenParent#readme)** for the up-to-date documentation.

![Parent_POMs_Hierarchy](https://github.com/user-attachments/assets/401967a7-a84f-4484-81a1-69903c19e116)

For further detail (e.g., what the POMs cover and differences between them), please refer to the respective repository: [Palladio Build Parent POMs](https://github.com/PalladioSimulator/Palladio-Build-MavenParent)

# Release New Versions of Palladio Build Parent POMs
1. In [Palladio Build Parent POMs](https://github.com/PalladioSimulator/Palladio-Build-MavenParent), remove the `-SNAPSHOT` suffix from the `eclipse-parent` version in the following files.  
   For example, change `<version>0.7.4-SNAPSHOT</version>` to `<version>0.7.4</version>`:  
   - `eclipse/pom.xml`
   - `eclipse/updatesite/pom.xml`
1. Create a temporary branch, commit the changes, and push the branch to GitHub.
1. Use the existing GitHub Action "Release to Sonatype" to fully release the new version on [Sonatype](https://central.sonatype.com/).
1. In all files from step 1, increment the `eclipse-parent` version and add the `-SNAPSHOT` suffix to prepare for the next development cycle.  
   For example, update `<version>0.7.4</version>` to `<version>0.7.5-SNAPSHOT</version>`.
1. Commit to the temporary branch, push to GitHub, create pull request, and have it approved.
</details>