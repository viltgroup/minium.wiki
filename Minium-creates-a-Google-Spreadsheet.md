Minium needs to create a new Google Spreasheet and edit a specific cell. Let's help it doing that.

* we need to tell Minium a valid Google username and password:

```javascript
GOOGLE_USER = "<your google username>";
GOOGLE_PASS = "<your google password>";
```

* Now, Minium needs to open firefox and access Google Drive:

```javascript
wd = firefoxDriver();
get(wd, "http://drive.google.com");
```

* Minium can now login! (that's a very easy task. by the way...)

```javascript
userFld = $(wd, "#Email");
passFld = $(wd, "#Passwd");
signInBtn = $(wd, ":submit").withValue("Sign in");

fill(userFld, GOOGLE_USER);
fill(passFld, GOOGLE_PASS);
click(signInBtn);
```

* To create a Spreadsheet, Minium just has to click on the `Create` button and then click the `Spreadsheet` option in the menu that just appeared. Told like that, it seems easy, right? And it is...

```javascript
createBtn = $(wd, "[role=button]").withText("CREATE");
spreadsheetMenuItem = $(wd, "div").withText("Spreadsheet").below(createBtn);

click(createBtn);
click(spreadsheetMenuItem);
```

**Two notes:** Minium is very pacient, it waits until the menu item is visible and then clicks it. The other thing is that `below` method: that is a position method and they are **very** useful in Minium!

* Minium has a challenge at this point: by creating a new Spreadsheet, it opened a new window. So let's help Minium access that window: 

```javascript
spreasheetWnd = $(wd).window().find(".docs-title").withText("Untitled spreadsheet").root().freeze();
```

**Translation**: `spreasheetWnd` matches the window where an element with class `docs-title` and text "Untitled spreadsheet" exists. The `freeze` method forces Minium to always use the matching window afterwards when using `spreasheetWnd` variable (otherwise, it would always try to find a new window with that "Untitled spreadsheet", which would only work as long as the document title did not change...).

* So, let's tell Minium how to change the document title: 

```javascript
titleEditTrigger = spreasheetWnd.find(".docs-title-inner");

promptDialog = spreasheetWnd.find(".waffle-prompt-dialog");
titleFld = promptDialog.find(".modal-dialog-userInput");
okBtn = spreasheetWnd.find("button").withText("OK");

click(titleEditTrigger);
fill(titleFld, "Minium creates a Spreadsheet");
click(okBtn);
```

* Now, the fun part: how can Minium select a specific cell in the page (let's say, cell **B5**)? First of all, find header cell for column **B** and then find all cells that appear **below** it:

```javascript
headerColB = spreasheetWnd.find(".column-header-row th").withText("B");
cellsColB = spreasheetWnd.find(".waffle td").below(headerColB);
```

* Then, find header cell for row **5** and then find all cells that appear at the **right of** that header cell:

```javascript
headerRow5 = spreasheetWnd.find(".waffle .row-header-wrapper").withText("5");
cellsRow5 = spreasheetWnd.find(".waffle td").rightOf(headerRow5);
```

* Minium can now find the **B5** cell by intersecting column **B** cells and row **5** cells:

```javascript
cellB5 = cellsColB.filter(cellsRow5); // or cellB5 = cellsColB.overlaps(cellsRow5);
```

* Now Minium only has to edit its value. This has a trick: after double-clicking the cell, the editable element is not the cell itself, but Minium can just send the text to the window and it will write in the active element:

```javascript
doubleClick(cellB5);
sendKeys(spreasheetWnd, [ "Minium can edit a Google Spreasheet!", Keys.ENTER ]);
```

* Minium has done it! It can now close the spreadsheet:

```javascript
close(spreasheetWnd);
```