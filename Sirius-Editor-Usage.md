# Benefits
The new editors have several benefits compared to the old GMF-based ones:

* Improved synchronization over several models and diagrams, no more discarding changes
* Greatly improved allocation editor (with drag & drop of AssemblyContexts)
* No more remnant model elements when deleting something in the diagram (e.g. AssemblyConnectors)
* Keep your diagrams on most metamodel migrations
* No more buffer overflows when opening huge diagrams
* Graphical modeling of DataTypes in the Repository diagram
* Graphical modeling of ResourceRoles in the Repository diagram

# Installation
Currently, the new Sirius editors for the PCM are only contained in the nightly build. They can be installed either trough the [update site](https://github.com/PalladioSimulator/.github/wiki/Nightly-Build) or by downloading the [nightly build drop](https://sdq.kastel.kit.edu/wiki/PCM_Installation#Install_PCM_Drop_.28Bundled_with_Eclipse.29).

![Update_site_sirius_pcm_editors](https://github.com/PalladioSimulator/.github/assets/58919977/64b7987a-d464-4912-beb7-470ce8294606)

# Issue Tracker
If you encounter bugs or have improvement suggestions, please report them through our [issue tracker](https://sdqbuild.ipd.kit.edu/jira/secure/IssueNavigator.jspa?jqlQuery=project+%3D+EDITORS+AND+component+%3D+Sirius).

# Currently known issues
**MINOR: Project creation using a template (not an editor problem)**
Creating new Palladio projects using a template might result in uncaught exceptions. As a workaround, don't use the problematic templates. Some models contained in the templates might be outdated. This does not impair the general functionality of the editors. However, the template models might be broken and/or the editors might not work properly for these templates.

# Creating new Palladio projects and models
The creation of a Palladio project and PCM models can be easily done through the creation wizards either by using the toolbar buttons or the "New" Wizard under the "Palladio Modeling" category.

| ![Toolbar](https://github.com/PalladioSimulator/.github/assets/58919977/8820637f-4747-4943-bbd5-ab8e13a27115) |
|:--:| 
| *Palladio project and models creation toolbar buttons - In the red frame: Palladio project creation toolbar button; in the green frame, from left to right: Repository, Assembly, ResourceEnvironment, Allocation and UsageModel model creation toolbar buttons* |

## Creating a Palladio project
To create a new Palladio project, simply click on the Palladio project creation toolbar button. This will open a creation wizard, where you can choose the name and the location of the project.

![New_Palladio_Project](https://github.com/PalladioSimulator/.github/assets/58919977/ba86e0a2-e8cb-4ae6-bb30-0a9dda00a7ed)

Optionally, click on "Next" so you can select an initiator Architectural Template to create an initial Palladio model. Otherwise, simply click on "Finish" to complete the project creation.

![Templates](https://github.com/PalladioSimulator/.github/assets/58919977/c2b4ecb5-a559-4916-a63a-ce04c4d168f6)

Eventually you will be asked to open the Palladio perspective, which has the Model Explorer view enabled. Click on "Ok" if you want to, otherwise click on "Cancel".

![Open_perspective](https://github.com/PalladioSimulator/.github/assets/58919977/75d0a7f2-5de1-4345-9dec-bc1dc9db3df3)

## Creating a Palladio Model
To create a Palladio model, simply click on the toolbar button corresponding to the model you want to create. This will open a creation wizard, where you can choose the location and the name of the model file. By default, a representation will be automatically created for your model, but you can choose to disable this on the second page of the creation wizard. By clicking "Finish", the corresponding viewpoint is selected and the representation eventually gets opened.

# Location of the representations
The diagrams are located in the "representations.aird" file. In the Model Explorer view, the representation also displayed directly in the model tree under the corresponding model element.

![Tree](https://github.com/PalladioSimulator/.github/assets/58919977/9d81d249-9053-491f-b393-4bfe2d5237be)

# Enabling Sirius editor support for existing projects
If you wish to use the Sirius editors in an already existing project, please follow the steps below. As a requirement, you will need to have Eclipse Neon and the Sirius plugin installed.

To be able to work properly with the Sirius Editors, you need to open the Model Explorer view. For this purpose, open the Palladio perspective or the Modeling perspective, since they already have the Model Explorer view enabled. Alternatively, open the Model Explorer view in the perspective of your choice.

![Perspective](https://github.com/PalladioSimulator/.github/assets/58919977/e63b71ee-fba1-4b1f-85b2-c67b728eded0)

Add then the modeling nature to the project in question by performing a right-click on it > Configure > Convert to Modeling Project

![Modeling_Nature](https://github.com/PalladioSimulator/.github/assets/58919977/08d0fd22-9786-4ced-aac5-580bc06b7cc0)

Activate the relevant viewpoints by right-clicking on the project and clicking on Viewpoint Selection. Select then the relevant viewpoints.

![Viewpoints](https://github.com/PalladioSimulator/.github/assets/58919977/bc6d48fb-6f81-43f0-9642-c497987acfd6)

After activating the needed viewpoints, a representation is automatically created for each model corresponding to the selected viewpoints. The representation can be found either directly under the model element in question or under the file "representations.aird".

![Tree](https://github.com/PalladioSimulator/.github/assets/58919977/b314f00e-85a5-49ee-b47b-bcbc2637813c)

Double clicking the representation opens the corresponding Sirius Editor.

![Editor](https://github.com/PalladioSimulator/.github/assets/58919977/3b246c64-12d7-4798-99b5-11fba17206fb)

# Repairing Sirius editor support for existing projects
If you are facing the issue that you cannot create or view new diagrams, you can perform the following steps to recover your diagrams. Not all steps might be necessary, so check if the error still exists after every step.

1. If possible: Revert the project to the last working state via your version control system or via the local history
1. Make sure you are in the PCM or Modeling perspective
1. Close and reopen the project via the context menu
1. Remove the Modeling nature from the project via the context menu Configure - Remove Modeling Project Nature
1. Execute the [steps for enabling Sirius editors described above](#enabling-sirius-editor-support-for-existing-projects)

If you still cannot create or view diagrams, you have to remove all your diagrams (not your models) and start over:

1. Remove the modeling nature as described above
1. Delete the *.aird file from the project
1. Execute the [steps for enabling Sirius editors described above](#enabling-sirius-editor-support-for-existing-projects)
# Deleting and adding diagrams
Diagrams can be deleted by deleting the representation of the model in question via the model tree in the Model Explorer view. Multiple diagrams can exist for a single model element. To create further representations for a given model element, right click on this element in the Model Explorer view and click on new representation.