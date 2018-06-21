
Everything starts here: http://eclipse.github.io/kura/dev/kura-setup.html.

Below are my steps for quick environment setup.


 Download JDK from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html. Important - I've chosen version 1.8 because the same version was running on Raspbian. If on developer's machine there is JDK 1.9 and on Raspbian 1.8 - bundles will not be loaded!
 Download Eclipse IDE from https://www.eclipse.org/downloads/download.php?file=/oomph/epp/oxygen/R/eclipse-inst-win64.exe (64-bit, in my case Eclipse Oxygen).
 Download Kura Developer's Workspace from https://www.eclipse.org/kura/downloads.php. In my case it was user_workspace_archive_3.1.0.zip file.


To keep everything in one place I created the folder "vicinity" (can be found in attachment here or in git repo), where I copied folder with eclipse IDE and created folder for storing Eclipse workspace. So the structure is:

vicinity\
vicinity\eclipse
vicinity\kura-ws

 Install git if it's not installed, go to vicinity\ folder and clone vicinity-adapter-UNIKL-Kura repository there, so the structure looks like this:


vicinity\
vicinity\eclipse
vicinity\kura-ws
vicinity\vicinity-adapter-UNIKL-Kura

 Launch eclipse and set created folder "vicinity\kura-ws" as a workspace.
 Install mtoolkit plugin for eclipse as described here: http://eclipse.github.io/kura/dev/kura-setup.html in section "Installing mToolkit".
 File -> Open Projects from File System -> Directory - navigate to vicinity\vicinity-adapter-UNIKL-Kura -> Ok
Here the most top folder should be unchecked:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/36d0cb386338945cd228dfb3c213a722/Capture2.PNG)


Press Finish.


 Import developer's workspace: File -> Open Projects from File System -> Archive - navigate to user_workspace_archive_3.1.0.zip -> Ok 


Uncheck everything except target-definition:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/04554d877e7c07051eaff21975ebe462/Capture3.PNG)

Press Finish.


 Now IDE screen should look like:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/2d5d43b8d5b9fa31a6134ba65545f9a3/Capture4.PNG)


so, workspace should be configured.

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/706cc435607f1ba46db53b4a7bcc8e59/Capture5.PNG)

 Open kura-equinox_3.11.1.target file and edit locations:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/706cc435607f1ba46db53b4a7bcc8e59/Capture5.PNG)


New locations should be like:

..\vicinity\kura-ws\user_workspace_archive_3.1.0.zip_expanded\target-definition\common\repository\plugins
..\vicinity\kura-ws\user_workspace_archive_3.1.0.zip_expanded\target-definition\equinox_3.11.1\repository\plugins
![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/b51ddfef76649a7b9c4c0f83c311fb5b/Capture6.PNG)


 If locations do not indicate an error anymore, click on "Set as Active Target Platform" (Right upper corner):

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/862d3fe43f0849bc6cdac58f511ab41f/Capture7.PNG)


Theoretically now the workspace is ready for Eclipse Kura Development, but for VICINITY there is also REST API needed. How to configure it read here: https://cpsgit.informatik.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/wikis/Eclipse-Kura-with-Jersey

After adding "OSGi - JAX-RS Connector" and "OSGi - JAX-RS Providers" Target Platform should be reloaded:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/9543812f99fd216c2e7a91792ca6c511/Capture9.PNG)


And this should fix errors in integrator, VicinityObjectInterface and philipshue projects.


 Build VICINITY plugins: right click one the project (e.g. org.unikl.adapter.integrator) -> Export -> Plug-in Development -> Deployable plug-ins and fragments -> Next -> select other plugin projects if needed, select directory for output files and press finish.


In the new versions of Eclipse The Plug-in Development Environment (PDE) is not installed by default. This can cause two problems:


 Unable to create component description
 It will be impossible to build any plugin.


To fix this go to Help -> Install New Software... -> search in all repositories for PDE or Plug-in Development Environment and install it.