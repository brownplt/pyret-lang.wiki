# Pyret + Google Sheets

This page serves as a tutorial for creating tables in Pyret
from data contained in Sheets documents in your Google Drive.  If you are unfamiliar
with Sheets, Sheets is Google's free spreadsheet software.  After this
tutorial, you will be able to import tabular data from Sheets documents and 
manipulate it with Pyret.

**Warning:** This tutorial is still under development, so the content 
is subject to change.

### Table of Contents
- [0. Terminology](#terminology)
- [1. Creating a Sheets Document](#importing)
- [2. Loading Tables from Sheets Documents](#loading)
- [3. Sanitizing Data](#sanitizing)

## <a id="terminology"></a>0. Terminology
| Terminology | Meaning |
| ----------- | ------- |
| Sheets | Google's spreadsheet software |
| Sheets document | A file to be opened in the Sheets software |
| sheet | A single page containing tabular data within a Sheets document |

## <a id="importing"></a>1. Creating a Sheets Document
First, visit [code.pyret.org](https://code.pyret.org/) and sign in with your Google account.  Once you've signed in, the [code.pyret.org](https://code.pyret.org/) homepage should look like this:

![](https://s18.postimg.io/pwx486auh/image.png)

Click on **My Programs**.  This will take you to a screen that looks like this:

![](https://s18.postimg.io/v722zgv3b/image.png)

**NOTE**:  The name of this folder is **code.pyret.org**.  When referring to this folder, we use bold text: **code.pyret.org**.  

When referring to the development environment, we use a hyperlink: [code.pyret.org](https://code.pyret.org/).

This folder contains all of the programs you will write using [code.pyret.org](https://code.pyret.org/).  First, we need to create a Sheets document that will contain our tabular data.  Right click in some empty space in the folder, then select the **Google Sheets** icon like so:

![](https://s18.postimg.io/gayhurdd5/image.png)

This will take us to a completely blank Sheets document.

![](https://s18.postimg.io/c0jtz68a1/image.png)

Name and fill out this Sheet as shown below. 

![](https://s18.postimg.io/gxxekaa95/image.png)

Now if you open the **code.pyret.org** folder in your Google Drive, you should see a new Sheets document titled _music_.  This will be our first example of loading tabular data from a Google Spreadsheet.

Now go back to [code.pyret.org](https://code.pyret.org/) and hit **Start Coding**.

## <a id="loading"></a>2. Loading Tables from Sheets Documents
Now that we've made our Sheets document, it's time to use it.  For the rest of this tutorial, you will be adding provided code to your own program.  Code will look like this:

`print("Ahoy world!")`

For each snippet of code, type it into the definitions window (the editor on the left) of your program on [code.pyret.org](https://code.pyret.org/), then run your program.

First, we need to use Pyret's library for interacting with files in the Google drive sheets:

`import gdrive-sheets as GDS` 

Next, we'll use this library to access the Sheets document we created.

`msheet = GDS.my-spreadsheet("music")`

TODO(Sam): Create example referencing sheet by Google ID.  What is the method for this?

However, we're not ready to access the data just yet.  Navigate back to the Sheets document we've created.  In the bottom left corner you should see the following:

![](https://s18.postimg.io/jqqm4ball/image.png)

Each Sheets document can have one or multiple sheets in it.  In the case of our music data, there is only one sheet called "Sheet1".  Related tabular data will often be placed in separate sheets within a single Sheets document.  This next snippet of code will use what we've written so far to load a table from data on a particular sheet within our Sheets document:

```
music-sheet = load-table: title, artist, album, plays
  source: music-sheets-doc.sheet-by-name("Sheet1", true)
end
```

This code loads our table, and assigning the names **title, artist, album, plays** to the columns of the data.  These names could be anything we want (EX. **{a, b, c, d}**, **{sail, the, high, seas}**, etc.) but we recommend naming columns to inform users about the data contained in these columns.

The source (TODO(Sam): word choice? parameter? argument?) will load the sheet identified by the first argument (for our music data, it's "Sheet1".  The second argument is a [boolean](https://www.pyret.org/docs/latest/A_Tour_of_Pyret.html#%28part._.Booleans%29) representing whether or not to skip the first row during loading.  For our "Sheet1" data, the first row contains column titles, and the rest of the rows contain the actual data.  Since we define the table's column names explicitly, the first row should be skipped.  Real world data sets may not have header rows, so it's important to tell Pyret how the data in the sheet is organized.

Congratulations, you've loaded your first table!  Now, if you type `music-sheet` into the interactions window (the editor on the right), you should see the table like so:

![](https://s18.postimg.io/tmrp3ygdl/image.png)

You can now manipulate this tabular data using the commands outlined [here](https://github.com/brownplt/pyret-lang/wiki/TM027---Tables).

## TODO(Sam): Currently fleshing out this tutorial, creating example sheets of messy data for exercises
## <a id="sanitizing"></a>3. Sanitizing Data

We've successfully loaded a small, organized example dataset.  Unfortunately, when using real world data sets, it won't always be this easy.

For this next exercise, add a row to your music Sheets document like so:

//Put screenshot 8 here
