REST API in Eclipse Kura (or how to force OSGi and Jersey to get married)

Developer's workspace preparation

Navigate to "target-definition" folder in Eclipse and open kura-equinox_3.11.1.target file



The kura-equinox_3.11.1.target file supposed to look like this:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/ab3fbd03e5643fc82490a0f40f942207/2.PNG)


In "Locations" field press "Add" (button on the right side); in "Add Content" pop-up window select "Software Site" and press "Next" button

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/ffd27f70ade8bf84e22b6a2703975309/3.PNG)


In the next window press button "Add" (located on the right side from "Work with:" input field); in new "Add Repository" pop-up window in the first field enter some [sane] name for repository (in my case "OSGi-JAX-connector") and in "Location:" field paste this: "http://hstaudacher.github.io/osgi-jax-rs-connector" and press "OK"

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/962285959440ffe6d537f5716c60ed4a/4.PNG)


In text field select "OSGi - JAX-RS Connector" and "OSGi - JAX-RS Providers" checkboxes. In the bottom of the window uncheck "Include required software". Press Finish.

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/1522ceb9f1e1aa0af34dcfbddb4e260e/Capture8.PNG)



Now your kura-equinox_3.11.1.target file looks like this:

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/9b1d973b89c2356ef7fee52421f1d0a6/6.PNG)


Do not forget to save changes!!! After saving changes click "Reload Target Platform" (Right-Upper corner in "Target Definition" window).