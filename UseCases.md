|Use Case 1|View Orcastar Businesses On Mobile App|
|----------|------------------------|
|User|Mobile App|
|Precondition|None|
|Description|When the Mobile App searches for a business via API, the Web Application can receive the URL request for that search and use the business name, category, or other filter to query the database and return matching businesses as a Json format string. |
|Post Condition|A Json string or strings is returned containing all business information that can then be received and parsed by the Mobile Application.|
|Exception|If null is passed for the business name and category then an exception will be thrown.|


|Use Case 2|Search for Businesses On Web Application|
|----------|------------------------|
|User|Administrator|
|Precondition|None|
|Description|The user enters a search, and all businesses that match are displayed.|
|Post Condition|Businesses are displayed in order of best match, and then proximity to the user.|
|Exception|If the user doesn’t put in a query, they will be prompted to do so.|


|Use Case 3|Apply for Orca Star verification|
|----------|------------------------|
|User|Business Owner|
|Precondition|None|
|Description|A business enters information about their business, and applies for Orcastar verification.|
|Post Condition|A message is sent to the Orcastar administrator in charge of applications that a new application is available.|
|Exception|If the application is incomplete the business will be prompted to enter the missing information.|

|Use Case 4|Entering and saving business data to the database|
|----------|------------------------|
|User|Administrator|
|Precondition|A business has been approved for the OrcaStar App.|
|Description|An administrator enters the business' name into a form, and submits it to the OrcaStar database.|
|Post Condition|The business' information is stored in the OrcaStars database.|
|Exception|If necessary information is incomplete, the administrator will be prompted to enter the missing information.|

|Use Case 5|Uploading a business image and/or store logo as part of the web form|
|----------|------------------------|
|User|Administrator|
|Precondition|A business has been approved for the OrcaStar App.|
|Description|An administrator selects and chooses an image/s to upload to the OrcaStar database.|
|Post Condition|The business image and or store logo is stored in the OrcaStars database.|
|Exception|If no image is chosen, then a default OrcaStars image is used in it's place.|