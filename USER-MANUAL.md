WinServe Dictionary User Manual

Introduction

Welcome to WinServe Dictionary.

WinServe Dictionary is an offline Windows Server terminology reference application containing 100 Windows Server-related terms.

You can use it to:

Search for Windows Server terms

Filter terms by category

Read definitions

View practical examples

Add terms to Favorites

View only your favorite terms

Use the dictionary without an internet connection

Your account information and dictionary information are stored locally in your browser.

1. Opening the Application

Open the WinServe Dictionary project using the local web address provided by your local web server.

For example:

http://127.0.0.1:5500/index.html

The application will display the login screen.

You will see:

Log In

Sign Up

2. Creating an Account

If you do not have an account yet:

Click Sign Up.

Enter a username.

Enter a password.

Confirm your password.

Click Create Account.

Return to the Log In form.

Enter your username and password.

Click Log In.

The account is stored locally in the browser on the device where you created it.

There is no online account server in the current application.

3. Logging In

Enter your username.

Enter your password.

Click Log In.

If the information is correct, the dictionary interface will open.

The application can remember the current logged-in username on the same browser using local browser storage.

4. Searching for a Terminology

After logging in, locate the search box labeled:

Search terminology, definition, category...

Click inside the search box.

Type the word or phrase you want to find.

For example, type Active Directory, DNS, or authentication.

The results update automatically as you type.

The search can look through:

Term name

Definition

Category

Practical example

The Showing number also changes to indicate how many terms match.

5. Using Category Filters

The application has a category dropdown.

Click the category dropdown.

Choose the category you want.

The dictionary will display terms from that category.

You can combine category filtering with the search box.

To return to all terms, select All categories or click Clear.

6. Opening and Reading a Definition

The dictionary displays terminology cards.

Each card can show:

Term number

Term name

Image

Definition

Category

Favorite button

Find the terminology you want to read.

Click the terminology card.

The detailed panel will display the selected terminology.

The detail view contains:

Category

Term number

Image

Term name

Full definition

Practical example

Favorite button

7. Adding a Terminology to Favorites

You can save a terminology as a Favorite.

From a terminology card

Find the terminology.

Click the star button on the card.

The star changes to the selected/favorite state.

From the detail panel

Click the terminology card.

Read the detailed definition.

Click ☆ Add favorite.

The application saves the Favorite state locally.

8. Removing a Favorite

There are two ways to remove a Favorite.

From the terminology card

Find the term marked with a filled star.

Click the star button.

The term is removed from Favorites.

From the detail panel

Open the term.

Click ★ Remove favorite.

9. Viewing Favorites

The application has a ☆ Favorites button.

Click Favorites.

The button changes to the active Favorites state.

The dictionary displays only terminology that you have marked as Favorite.

If you have not saved any Favorites, you will see:

No favorite terms yet.

Click the Favorites button again to turn the filter off. You can also use Clear to reset the search, category, and Favorites filter.

10. Using the Application While Offline

WinServe Dictionary is designed to use local browser storage.

The dictionary data is stored in the browser using IndexedDB. Favorites are also stored in IndexedDB. Your local account information is stored in the browser. The terminology images are local project files.

Because the main dictionary operations use local information, you can continue using the dictionary without an internet connection once the application is available locally.

You can still:

Search

Filter categories

Open definitions

Read examples

Add Favorites

Remove Favorites

View Favorites

Clear filters

Log out

11. What Happens When There Is No Internet Connection?

The current application does not depend on an online database for its dictionary search and filtering.

Therefore, losing the internet connection does not stop the main dictionary operations when the application is already available locally.

For example, you can disconnect Wi-Fi and still use Search, Category Filter, Favorites, Definitions, and Examples.

Important note

The current application does not use a Service Worker or the Cache API. This means it should not be described as having browser-cache-based offline installation or automatic offline loading of previously uncached application files.

The offline behavior is based on the local application files and browser storage.

12. Understanding the Main Screen

Total Terms

Shows the total number of terminology entries in the dictionary.

Showing

Shows how many terms currently match your search, category, and Favorites filters.

Favorites

Shows how many terminology entries you have marked as Favorites.

Categories

Shows the number of categories currently available in the dictionary.

13. Clearing Your Search

If you have entered a search term or selected filters, click Clear.

The application will:

Remove the search text

Return the category to All categories

Turn off the Favorites filter

Refresh the terminology list

Reset the detail message

14. Logging Out

When you are finished using the application:

Locate the Log Out button.

Click Log Out.

The application returns to the login screen.

The saved current-user value is removed when you log out.

Your locally stored dictionary data and Favorites are separate from this login-state value.

15. Basic Troubleshooting

The application does not open

Make sure the local web server is running and check the address provided by your development server.

The dictionary is empty

Try refreshing the page, checking that the browser allows IndexedDB, opening the project through a local web server, and checking the browser console for errors.

A terminology image is missing

The terminology image files must be located in the project's images folder using the paths specified by the application. If an image cannot be loaded, the application uses its default image fallback when available.

My Favorites are gone

Favorites are stored in browser IndexedDB. If the browser's stored site data has been deleted or cleared, locally stored Favorites can also be removed.

I cannot log in

Check your username and password, make sure you created the account in the same browser, and make sure browser storage is enabled. The account system is local to the browser/device.

Search does not find anything

Try:

Click Clear.

Use a shorter search word.

Check the spelling.

Select All categories.

Make sure the Favorites filter is not limiting the results.

16. Important Privacy and Storage Information

WinServe Dictionary currently stores its user and dictionary information locally in the browser.

The application does not use an online account server.

The current authentication system stores a hashed password in the local IndexedDB database and stores the current username in LocalStorage.

Favorites are stored in the local dictionary database.

Because the data is local, it is tied to the browser/device where it was created and is not automatically synchronized with another computer.

17. Quick Reference

Task

Action

Create account

Click Sign Up

Log in

Enter username/password → Log In

Search

Type in the search box

Filter

Select a category

Read details

Click a terminology card

Add Favorite

Click the star or Add favorite

Remove Favorite

Click the filled star or Remove favorite

View Favorites

Click Favorites

Reset filters

Click Clear

Log out

Click Log Out

Final Note

WinServe Dictionary is a local/offline terminology reference application. Its current offline design uses browser storage, particularly IndexedDB, rather than an online database.

The application currently does not use a Service Worker or Cache API.