### Dev meeting 28/05/2021

#### Prototype
Needs ironing out and tying together 
- define the metadata that we need for running into the workflow - everything that is in the {indicator} package 
TODO: developers to review the indicators in the {indicator} package and sign them off
- bookdown - we need to work on the automated organisation of the metadata files inside the long-form docs 
TODO: Daniel to share his original workflow 
- add a description of the improvements that we made compared to the original Eurostat datasets 
- new CRAN release of {iontables}
TODO: Daniel to make changes 
TODO: other devs to review the package and play with it to get their head around the env indicators 

#### Strategy
- automation pulling the data from source and versioning it
- Leo: Is there a risk of having to manually amend datasets on a regular basis? What overhead are we expecting?
- we have to accept that there will be certain datasets that will be hard to harmonize programmatically, but there will be some that can be quickly corrected with a high level of certainty (e.g. regional codes, country borders, etc.) 
