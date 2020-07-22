## The API

The BusinessController class handles all API called from this Web Application.

The URL needed to call the API is:

`https://localhost:xxxxx/api/business/search/[Category]/[Name]`

`[Category]` - This refers to the type of business, e.g. Restaurant, Shopping, Pets, etc

`[Name]` - This refers to the name of the business.


## How to search for an individual business

If you wanted to bring up the data for **Snoqualmie Ice Cream **under **Restaurants**, use the API call:

`https://localhost:xxxxx/api/business/search/Restaurant/Snoqualmie%20Ice%20Cream`


## Searching for all restaurants in a specific category

Replace the `[Name]` field with null instead

`https://localhost:xxxxx/api/business/search/Restaurant/null`

This will return all results under Restaurants.