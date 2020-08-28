|Priority|Product Name|Description|Assigned to|Status|
|--------|------------|-----------|-----------|------|
|1.|Link Mobile app and Database|The mobile app needs to draw information from the database to display to the users.|Unassigned|TBC|
|2.|Delete Users|The web application does not have a way to remove users in the system.  This needs to be added so that the OrcaStars team can remove users who no longer will use the system.|Unassigned|TBC|
|3.|Make images be stored on a Blob|Currently, the web application will store images on a local database, or on the Azure database.  But in the long run, this will cause issues and thus the code will need to ensure that images are stored and can be accessed on a Blob instead|Unassigned|TBC|
|4.|Ensure old images are deleted if we edit a business's image|When we edit a business image, the business's images get updated, but the previous images do not get removed, and as more business images get updated, the database will store redundant images, eating up storage space.  We need to code the application so that if the images for a business do get updated, then the images that are overridden are removed from the database/blob.|Unassigned|TBC|
|5.|Adding 'OrcaStar of the Month' to the database|The web application does not store or make a reference to who is the OrcaStar of the month.  This will need to be added in, discussed with the OrcaStars team as well for the appropriate place and use of this variable.|Unassigned|TBC|
|6.|Map of OrcaStars clients|To reveal on a map the location of all OrcaStars Conservancy members|Unassigned|Will this be used?|
|7.|Business page View Model/View in the web application|When accessing the database as an admin, the user should be able to select and have the application show a/the business in an appropriate view|Unassigned|TBC|
|8.|Email notification of new business application|A notification that lets the OrcaStars Conservancy group know when a business has completed and requested a site visit as part of their application for OrcaStars Conservancy status|Unassigned|TBC|
|9.|Downloadable checklist|A business would have a web form to fill in their business detais, an option to download the 'checklist'. When this form is completed, a notification goes to the orcastars conservancy team to let them know of a pending application, so that they can go out to view the site. Once approved, the data is submitted to the database, if disapproved, the application is gotten rid of.|Unassigned|TBC|
|10.|Add Spellcheck to form|Add spellchecker to the business application form for fields like description.|Unassigned|TBC|
|11.|Terms and Conditions Document|When businesses sign up for OrcaStars Conservancy, they must review a terms and conditions document where they give consent for the OrcaStars Conservancy group use of their business name, logo, etc on their website|Unassigned|TBC|

|Completion Date|Product Name|Description|Assigned to|Status|
|---------------|------------|-----------|-----------|------|
|5/27/2020|Embed Map|Include a map in the confirmation page|Nathan|Completed|
|5/27/2020|Business Web Form|Creating the controller to form the basis of the web application's web form for data to be obtained from the View Model|Matin|Completed|
|5/27/2020|Web Application Controller Business Model|Getting the Web Application's Web Form controller functionality to work with the corresponding View Model|Nathan|Completed|
|5/27/2020|Business Logo file upload|Allow the application to set uploading the logo image to the application|Edmund|Completed|
|5/27/2020|Business Logo Icon appearing on confirm form|When confirming Business details on web form, the confirm page shows the icon of the logo|Edmund|Completed|
|5/27/2020|Fix github files|Hide the debug folder so that future GitHub Pull Requests don't pull unnecessary files|Edmund|Completed|
|5/27/2020|Login Authentication Controller|Controller to form the basis for the Web Application's Login screen|Will|Completed|
|5/27/2020|Login View Model|The View Model to form the basis for the Web Application's Login screen|Matin|Completed|
|5/27/2020|Store Logo file upload and appearing on confirmation screen|Allow the application to upload a store image to the application and appear on a confirmation screen|Edmund|Completed|
|5/27/2020|Research into image storage with Database|Research on the use of BOGUS to handle the use of business logos with the database of the web application|Edmund|Completed|
|5/27/2020|Find and use appropriate database datatypes|Investigate and research the use of appropriate data types for the data in our database|Madelyn|Completed|
|6/01/2020|Learn TDD|Learning how TDD is used in Web Applications with the goal to be confident enough to apply TDD to the OrcaStars Web Application in a future issue|Edmund|Completed|
|6/10/2020|View for displaying list of businesses in Web Application|View to show a list of Orcastars approved businesses with options to edit / remove them from the database|Edmund|Completed|
|6/10/2020|Add Form Validation|Make sure the form is completed before it is submitted for confirmation|Nathan|Completed|
|6/10/2020|Business Database|A database that will hold all the business data for all approved OrcaStars verified businesses.|Madelyn|Completed|
|6/10/2020|Package information for API integration with Android app|Web application will be set up to accept API URLs in the application|Will|Completed|
|6/10/2020|Option to enter in a name of a social media company|When entering social media details as part of the Business information the web form, there should be another option to enter in the name of a social media company|Matin|Completed|
|6/10/2020|Use and Retrieval of business data|Research ways in how the business data is retrieved and accessed from the database and used throughout the application|Madelyn and Will|Completed|
|7/23/2020|Use Business ID to Pass Data|Pass business information by Business ID, and update the SearchResults page to View Update and Delete businesses from the database|Nathan|Completed|
|8/26/2020|Login communicated controller|description - authentication/authorization|Madelyn|Complete|
|8/27/2020|Host Database on Azure|Put the database onto a server that can communicate with the mobile apps.|Nathan/Madeline/Edmund/Adele|Complete|
|8/27/2020|Individual Business landing page|Each OrcaStars verified business with have their own landing page and description of their company which they will be able to modify and edit themselves.|Nathan|Complete|