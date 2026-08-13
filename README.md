WinServe Dictionary

1. Project Title

WinServe Dictionary — Windows Server Terminology Reference

2. Project Description

WinServe Dictionary is a browser-based offline dictionary application for learning Windows Server Operating System terminology.

The current application contains 100 Windows Server-related terms. Each terminology can include a definition, category, practical example, and image. The application provides local account registration/login, terminology search, category filtering, favorites, and a detailed view for selected terms.

The application is designed to work without an internet connection after the application files and local data are available on the device.

3. Purpose of the Application

The purpose of WinServe Dictionary is to provide a simple reference tool for students, learners, and users who need to review Windows Server terminology.

Instead of searching the internet for every term, users can search the application's local dictionary and view the definition and practical example directly in the browser.

4. Main Features

Local Sign Up and Log In

Local user account storage

Password hashing using SHA-256 through the Web Crypto API

Automatic recognition of the previously logged-in user

Log Out

100 Windows Server terminology entries

Terminology categories

Search by terminology, definition, category, and practical example

Category filtering

Clear search/filter button

Favorite and unfavorite terminology

Favorites-only filtering

Favorite count

Total terminology count

Showing/filter result count

Category count

Clickable terminology cards

Detailed terminology panel

Practical examples

Local terminology images

Default image fallback when a terminology image cannot be loaded

Local/offline operation using browser storage

The application does not currently include a separate online account server, remote database, or cloud synchronization.

5. Technologies Used

The current project uses:

HTML5 — application structure and interface

CSS3 — visual design and responsive layout

JavaScript — application logic and user interaction

IndexedDB — local storage of terminology data, favorite status, and user accounts

LocalStorage — stores the username of the currently logged-in user

Web Crypto API — SHA-256 password hashing

Browser DOM APIs — rendering, searching, filtering, and interaction

The terminology data is defined in the application's JavaScript data structure in the current project. A separate JSON-based database is not required by the current implementation.

6. Project File Structure

The current project can be organized around the files/assets used by the application as follows:

WinServe-Dictionary/
│
├── index.html
├── style.css
│
├── images/
│   ├── active-directory.jpg
│   ├── ad-ds.jpg
│   ├── domain-controller.jpg
│   ├── group-policy.jpg
│   ├── powershell.jpg
│   ├── server-manager.jpg
│   ├── default.jpg
│   └── ... other terminology images
│
└── README.md

The exact filenames in the images/ folder depend on the terminology entries included in the current project.

The current implementation contains the main application JavaScript inside index.html, including authentication, terminology data, IndexedDB handling, searching, filtering, favorites, and rendering.

7. How to Run the Application

Recommended method: local web server

Open the project folder in Visual Studio Code.

Open index.html.

Start the project using a local web server such as VS Code Live Server.

Open the local address provided by the server in a modern browser.

For example, the project may run at an address similar to:

http://127.0.0.1:5500/index.html

First run

Open the application.

Select Sign Up.

Create a username and password.

Confirm the password.

Log in using the account you created.

The account is stored locally in the browser's IndexedDB database.

8. How to Use the Application

After logging in, the main dictionary interface displays:

WinServe Dictionary title

Current user

Log Out button

Knowledge Base description

Total terms

Showing count

Favorites count

Category count

Search box

Category selector

Favorites button

Clear button

Terminology cards

Detail panel

Click a terminology card to open its detailed explanation and practical example.

9. Search Functionality

The search box searches the current terminology collection. It checks:

Term
Definition
Category
Practical Example

The search is case-insensitive. The Showing counter updates according to the current search results.

If nothing matches, the application displays:

No terminology matched your search.

10. Category Filtering

The category selector provides an All categories option and dynamically generated categories from the terminology data.

Selecting a category limits the displayed terms to that category. Category filtering works together with search and the Favorites filter.

To return to the complete list, select All categories or use Clear.

11. Favorites

Favorites are implemented and stored in IndexedDB, not LocalStorage.

Users can:

Add a term to Favorites

Remove a term from Favorites

See the total number of favorite terms

Turn on the Favorites filter to display only favorite terms

The application does not currently provide a separate Favorites page. Favorites are viewed by enabling the Favorites filter.

If there are no favorites while the Favorites filter is active, the application displays:

No favorite terms yet.

12. Offline Functionality

The current application is designed as a local/offline dictionary.

The terminology data and favorite states are stored in the browser using IndexedDB. User account information is also stored locally. Local images are loaded from the project's images/ folder.

The application does not require an online database or remote API for its dictionary operations.

Once the application files are available locally and the application has been opened through the local web server, the dictionary functions do not require an internet connection.

13. Service Worker

A Service Worker is not implemented in the reviewed current project.

There is no current service worker registration or service worker file used by the application.

Therefore, the application should not be described as a Service Worker-based Progressive Web App.

Offline operation currently comes from local application resources and browser storage, especially IndexedDB.

14. Cache API

The Cache API is not implemented in the reviewed current project.

The project does not currently use caches.open(...) or a service-worker cache strategy.

The application therefore does not depend on Cache API storage for its offline dictionary data.

15. LocalStorage

LocalStorage is used in the current authentication system.

After successful login, the application stores:

winserveUser

The stored value is the username of the logged-in user.

When the application starts, it checks this value to determine whether a previous login exists. When the user logs out, the application removes winserveUser.

Favorites are not stored in LocalStorage. They are stored in IndexedDB.

16. Offline Architecture Explanation

The current application uses browser-side storage instead of a remote server/database.

                    WinServe Dictionary
                            │
                            ▼
                     HTML / CSS / JS
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
       Authentication                Dictionary
              │                           │
              ▼                           ▼
     IndexedDB: users              IndexedDB: terms
              │                           │
              │                    ┌──────┴──────┐
              │                    │             │
              ▼                    ▼             ▼
       LocalStorage            Favorites      Term Data
       winserveUser             status        + Images

Authentication storage

The application creates WinServeAuthDB with a users object store. User passwords are hashed using SHA-256 before being stored.

Dictionary storage

The application creates WinServeDictionaryDB with a terms object store. Each term can contain:

id

term

definition

category

example

image

favorite

Why this supports offline use

The dictionary does not make a request to an online database when searching or filtering. Search, category filtering, favorite handling, and detail display operate on data already stored in the browser.

17. Browser Requirements

Use a modern browser with support for:

IndexedDB

LocalStorage

Web Crypto API

Modern JavaScript

HTML5 and CSS3

Recommended browsers include current versions of:

Microsoft Edge

Google Chrome

Mozilla Firefox

A local web server is recommended for running the project during development.

18. Testing Offline Mode

Start the project using a local web server.

Open the application.

Create an account and log in.

Search for a terminology.

Add a terminology to Favorites.

Disconnect Wi-Fi or unplug the network connection.

Continue using the already-open application.

Test search, category filtering, terminology details, Favorites, Clear, and Log Out.

These functions should continue to operate because the dictionary and account information are stored locally.

Important limitation

The current project does not have a Service Worker or Cache API implementation. Therefore, this documentation does not claim that the browser can automatically load a completely uncached application from a new browser session with no network connection.

19. Troubleshooting

The page does not load correctly

Make sure the project is being opened through a local web server. Check that index.html, style.css, and the images/ folder are in the correct locations.

IndexedDB could not be opened

Use an updated Edge, Chrome, or Firefox. Make sure browser storage is not blocked and try opening the project through a local web server.

Images are missing

Check that the image path stored in the terminology data matches the actual file in the images/ folder. The application has a fallback to images/default.jpg when a terminology image fails to load.

Favorites disappeared

Favorites are stored in the browser's IndexedDB. They may be lost if the browser's site data/storage for the application is deleted or cleared.

Cannot log in

Check the username and password, make sure the account was created in the same browser/device, and make sure browser storage is enabled. The account system is local and is not connected to an online user database.

Still logged in after reopening

This is expected when the winserveUser LocalStorage value is still present. Use Log Out to remove the saved login state.

Search shows no results

Click Clear, check spelling, select All categories, and make sure the Favorites filter is not active.

Important Implementation Note

This README documents only features found in the current project code:

IndexedDB is used.

LocalStorage is used for the current username.

Favorites are stored in IndexedDB.

A Service Worker is not currently implemented.
The Cache API is not currently implemented.
There is no online/cloud database in the current implementation.