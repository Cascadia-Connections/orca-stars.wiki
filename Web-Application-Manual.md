## This Web Application was designed and built through ASP.NET Core and Visual Studios, using C#, HTML, CSS and Javascript.

Breakdown of the Web Application:
* [Login Page](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#login-page)
* [Register a new user](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#how-to-register-a-new-account)
* [Index Page](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#index-page)
* [Adding a business form](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#how-to-add-a-business)
* [Confirm Display](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#confirm-display)
* [Searching for a business](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#searching-for-a-business)
* [Search Results](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#search-results)
* [Viewing a business](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#viewing-a-business)
* [Updating a business](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#updating-a-business)
* [Deleting a business](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#deleting-a-business)


# Login Page
When you first run the web application, you'll be greeted with the login screen. If you have an account you can log in from this page.
## How to register a new account
Only Orcastars Administrators are able to register new accounts.  In order to create a new account, you would do so from the login screen.

# Index Page
Once you have logged into the web application, the first screen that you are presented with is this Index Page.  There are two main buttons and choices you can take, to add a new business to the Orcastars database or to search the database for a business/businesses.

Across the navigation bar at the top, you'll find navigation options to go to the **Index** Page (current page), the Business Application **Form**, to **Search** the database for businesses, a section to show who is currently logged into the application and an option to log out.

# How to add a business
Adding a business to the database can be done by going to the **Form** section of the web application.  Once here, you will be able to add a variety of information for the business, including:

* **_Contact's First Name and Last Name_**
* **_Contact's 10-Digit Phone Number_**
* **_Contact's Email_**
* **_Business Name_**
* **_Description of the business_**
* 10-Digit Business Phone number
* **_Category for the business_**
* Business Website
* Business Opening/Closing times
* **_Business Address, including the City, State and Country_**
* Business Social Media information
* Business Images including a Logo and a picture of the Store

Notice in the above, everything that is in bold is a required field for the application.  If the data fields are not filled in, the web application will fail to submit your business application to the database.  You will be given a warning from the system to let you know which information is missing to enable you to fill in those sections and submit the form again.

If an image is not used, either for the Business Logo or Store Image, then a default image will be used and attached to the business instead.

# Confirm Display
On submission of a business form, you will be greeted with a confirmation page.  Here, you are given the option to review the data you have entered in for a business.  If there is information that has been entered incorrectly, at the bottom of the page is a **Make Changes** button which will take you back to the business form in order to process changes.  Otherwise, if all the information is correct, you can save the business to the database with the **Confirm Business** button.

Please note, even if you confirm the business and realize later on that you missed out something for a business, you can still [update the business information from the Update page](https://github.com/Cascadia-Connections/orca-stars/wiki/Web-Application-Manual/#update) (see the Update section later in this manual)

# Searching for a business
To search from a business, you can either click the **Business Search** button from the index page or click the **Search** option from the navigation bar.  From here, you will be given 3 search parameters to use to search for a business.  You could search via:

* A business name
* The type of business - Category
* The City

On this page, when you enter in a name of a business or a city name, if what is entered begins to match something in the business database, an option to choose it will appear, making searches simpler.

The category selection is performed as a drop-down to easily choose a specific category.

Clicking search with no parameters or filters used will reveal the entire database of businesses.

# Search Results
Depending on the filters chosen from the **Search** page, this section will show you a list of businesses.

Each business will show a business logo, business name, the category it belongs too, its website, and City.

Just beneath the navigation bar is the search filter again.  This allows you to filter out the business you see on the current Search Results page.

On the right of each business are the **View**, **Update** and **Delete** options in which to modify the business data further.

## Viewing a business
Clicking on this button take you straight to a view of the business to view information about it.

## Updating a business
Clicking on this enables you to make changes to a business, where you can change any information about it, from the Contact name, address, images, etc.

## Deleting a business
To delete a business, navigate from the **Index Page** to the **Search view**.  You can either enter in the name of a business, or view all businesses and then hit search.  This will bring you to the **Search Results page** where you can browse and select a business.  Next to each business are the options to **View / Update / Delete**.  Select **Delete**.  On the next page, the system will ask you to confirm your decision to delete the business.  Once deleted, the business and all data related to it will be permanently removed from the database.  

This process **CANNOT** be reversed at a later date.
