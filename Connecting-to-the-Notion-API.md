## Creating a Notion Database
All databases are stored within the HackMelbourne Website Workspace within Notion. Ask your website director if you do not have permission to access this. Within the workspace, all accessible databases are stored within "website dynamic content" page.

### Creating a new database
1. Navigate into "website dynamic content"
2. Create a new page by typing `/page`
3. Click into the page and type `/database` to create a new database

### Customising the database
* You can create new entries with the tables and add in attributes that are able to be accessed.
* The view of the database can be anything but "table" and "board" are the most useful. Select whatever makes the most sense for your task
* IMPORTANT: Only fields within the database can be queried within this guide. This means that whatever you write in the content part of the page will be unavailable. (Though it is possible to get, but requires a bit more work)

![image](https://github.com/HackMelbourne/HackMelbourne.github.io/assets/30622247/0a29982c-3ad3-4c98-bd05-12ba1e13367c)

## Fetching from the Notion DB
We will use Firebase cloud functions to perform this action and return the information through firebase to our front-end.

### Setting up environment files
.env files are sensitive data that will not be available on github as it contains the notion API key. To create this file open the HackMelbourne.github.io folder.
`cd functions
`

