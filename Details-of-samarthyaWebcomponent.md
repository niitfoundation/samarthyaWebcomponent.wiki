## Details of samarthyaWebcomponent
- this repo consists of UI that is commonly served to both platforms candidate portal as well as coordinator portal

### profileSectionTest
- contains e2e folder and webclient folder
- webclient folder has the following 

#### app folder
- it contains services that are to be used by samarthyaWebcomponent and app component files

#### assets
- contains image files necessary 

#### environments
- contains env related files for production and development

#### also contains the main DOM file and other configuration files

### sam-profile
- this section or component contains UI that belong to the profile card of a candidate that is used in both candidate portal and coordinator portal
- components have been explained below

#### sam-profile-card
- this UI component has the UI for the profile card itself and also the services that are used in it on the client end

#### sam-profile-section
- this UI component dynamically updates the information updated on the sections in candidate dashboard

#### sam-profile-section-form
- this component help fetching info from the section in candidate dashboard

#### sam-profile-thumbnail
- this component helps fetching thumbnails for samarthya profile card

### sam-dynamic-section
- this UI component is responsible for providing UI to the dynamically changing section of the profile card

#### sam-dynamic-element
- this UI component contains view-elements which consist of all the elements that are displayed in profile card

#### sam-dynamic-form
- this UI component contains form elements that are used in profile card
 
#### sam-dynamic-form-elements
- UI for form elements has been mentioned in this repo

#### sam-dynamic-view
- the UI for the dynamic view 

### The main package.json file, tslint file, tsconfig file are also there.
