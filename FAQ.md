# PCM Tools
## General
### When modeling the ressource environment, how can i add memory when there only exists opions for CPU, HDD and Delay?
There is no built-in dedicated support for simulation of memory consumption (e.g. acquire and release of memory). Please use passive ressources to simulation acquire and release of memory. If multiple components share the same memory, you will need to use a separate components which is responsible for memory management.

Besides using passive ressources, Palladio can be extended by own ressources (e.g. memory). Such resources can be defined on the instance-level. Still, to benefits from a newly introduced ressource, you have to define simulation semantics in terms of a scheduler. If you need detailled memory behaviour, please contact the Palladio development community.

### Is it possible to create more than 1 System Model? If yes, how I can connect them to other provided role and required role or even other components? How can I use composite component?
The easiest way to create more than one system model is having multiple system model files (just use the creation wizard). Systems themselves cannot be further connected to other system. In PCM, systems are by definition the outer most entities which defines the system under study. To connect multiple subsystems, use the subsystem entities or composite components.

Composite components are defined in the repository (like all other components). Create a assembly context to use composite components inside other components (and to connect them to other components). The contents (internals) of composite components can be edited using the composite editor.

### If I need to set the think time of users (e.g. 5 seconds) in an openworkload (for example to model a user which fills a web form) how can I do that?
PCM 3.2 has special support for "intermediate" think time (i.e. a user executes some behaviour, thinks for a while and the continues. Such thinking can be modelled as "Delay" in the usage model. This action is new in PCM 3.2.

### How can I model multiple UsageScenarios?
Multiple usage scenarios are a way to model for example multiple user groups which concurrently interact with a software system.

The support of multiple usage scenarios in the graphical editors is currently limited. The PCM generally supports multiple usage scenarios but one cannot initiate them from the graphical editors. Please create a new UsageScenario below the UsageModel in the tree-based editor of the usagemodel file. If the graphical editor now is re-opened, it will show a new UsageScenario at the default position. This new UsageScenario can be edited as usual. Do not forget to add start stop action and a open/closed workload including thing times etc.

This hint refers to [PCM 3.1](https://sdq.kastel.kit.edu/wiki/PCM_3.1) and [PCM 3.2](https://sdq.kastel.kit.edu/wiki/PCM_3.2).

### Is there a way to perform reverse engineering activities in order to get Palladio models from code?
Yes. The [Q-ImPrESS](http://www.q-impress.eu/) toolchain offers reverse engineering tools. Reverse engineering tools comprise [SISSy](http://sissy.sourceforge.net/), [SoMoX](http://www.somox.org/), and GAST2SEFF. These tools are able to reconstruct components and component behaviour from source code.

Install the [Q-ImPrESS toolchain](http://www.q-impress.eu/wordpress/software/) in order to use reverse engineering.

### I get an ExceptionInInitializer when running SimuCom. What can I do?
If you experience either a

```
java.lang.ExceptionInInitializerError at de.uka.ipd.sdq.workflow.mdsd.oaw.PerformOAWCheckValidation.getExecutionContext(PerformOAWCheckValidation.java:123) 
... 
Caused by: org.apache.commons.logging.LogConfigurationException: org.apache.commons.logging.LogConfigurationException: No suitable Log constructor 
... 
Caused by: java.lang.NoClassDefFoundError: org/apache/log4j/Category 
...
```
or
```
java.lang.NoClassDefFoundError: Could not initialize class org.eclipse.xtend.expression.ExecutionContextImpl at de.uka.ipd.sdq.workflow.mdsd.oaw.PerformOAWCheckValidation.getExecutionContext(PerformOAWCheckValidation.java:123)
```

or something similar, your plugins do not work correctly with each other. Try the following: - restart your Eclipse with -clean option If you were starting a second Eclipse from within that Eclipse and tried to simulate in that second Eclipse, also do this: - reload the target platform (Go to Windows -> Preferences -> Plugin Development -> Target Platform. Click on "Running Platform (active)" or whichever is you target platform. Then click the reload button. - also start your second Eclipse (= target platform) with -clean. To do so, add -clean to the program arguments in your run configuration. You can remove the flag again after you successfully ran the simulation. You might need to set it again once each time the PCM plugins are updated.

Alternative solution: Uninstall all PCM plugins and then re-install them:

1. Go to "Help" > "About Eclipse Platform"
1. click "Installation details" > "Installed software" tab
1. Select all PCM Feature
1. Press the "uninstall..." button and remove all PCM Feature
1. Then re-install the PCM using the update site: "Help" > "Install New Software"
1. Pick the PCM update site and re-install the full PCM
1. Restart Eclipse

### SimuCom simulation fails with "unable to create new native thread"
This happens when the process-based simulation tries to create a lot of threads, for example due to nested forks, or an OpenUserWorkload with a lot of users that are simulated at the same time.

When simulating under Linux, the operating system can be adapted to support a larger number of parallel threads (the following works with Fedora Linux):

In the /etc/security/limits.conf file, add the following lines:

```
username     soft      nofile      20000
username     hard      nofile      20000
username     soft      stack       256
username     hard      stack       256
username     soft      nproc       10000
username     hard      nproc       10000
```
username has to be replaced with the linux user account.

nofile denotes the number of Linux file handles the user can acquire. stack denotes the standard stack size in kilobytes (default stack size is much larger, thus, less threads can be created) nproc denotes the number of threads that can be created at the same time

Reboot the linux before continuing.

In addition, add
```
-Xss:256k
```
to the eclipse.ini of your PCM eclipse installation. Otherwise, eclipse might override the system-wide stack size setting and chooses a larger stack size.

### No Palladio icons and menus are shown when starting Eclipse
Check you Java version. Java 1.6 is required to run the PCM Bench.

### What's the PCM Bench?
The PCM Bench is a RCP application for editing the Palladio Component Model.

### The default models (primitive types, etc.) are not available in the tree editors
Default models are loaded automatically if you use the PCM tree editors (e.g. Repository Editor). Other editors including the sample reflective editor do not load the default models if they are not already used in the model. In the latter case, load the models explicitly via the pathmap URI or consider using the PCM tree editors.