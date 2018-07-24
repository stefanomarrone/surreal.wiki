# Survivability profile 

The survivability profile enables to specify survivability/security requirements and properties 
in UML Use Case diagrams. 
It is aimed at supporting automatic transformations of UML models to formal models for verification purposes.

The profile has been implemented as a Papyrus-Eclipse plugin. 
The following picture shows the profile.

![SurvivabilityProfile](figs/Survivability.profile.png "Survivability Profile")

* MisuseCaseExtensions: includes the set of stereotypes used to annotate a Use Case diagram
* SAMExtensions: includes the set of stereotypes used to generate the Survivability Analysis Model (SAM) 
* SurvTypes: includes the enumeration and data-types used to define the stereotype tags

Below some screenshots that illustrate the application of the profile to a running example.


![ProfileApplication1](figs/SurvProfile1.png "Selection of the registered profile")

![ProfileApplication2](figs/SurvProfile2.png "Selection of the profile packages")

![ProfileApplication3](figs/SurvProfile3.png "Stereotyping threatens/mitigates dependences")

![ProfileApplication4](figs/SurvProfile4.png "Assignment of tagged-values to service cases")

![ProfileApplication6](figs/SurvProfile6.png "Assignment of tagged-values to misuse cases")

![ProfileApplication9](figs/SurvProfile9.png "Stereotyping constraints for the service modes definition")

Although the SAMExtensions are used by the tool to generate the SAM model, the following screenshot
shows the application of mode/scenario stereotypes to state/transitions of a State Machine model: 

![ProfileApplication11](figs/SurvProfile11.png "Stereotyping modes/scenarios in the SAM")

The following screenshot shows the final model in the UML Model Editor view:

![ProfileApplication12](figs/SurvProfile12.png "UML Model Editor view of the running example")


