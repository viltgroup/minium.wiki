```javascript
GOOGLE_USER = "<your google username>";
GOOGLE_PASS = "<your google password>";

wd = firefoxDriver();

get(wd, "http://drive.google.com");

userFld = $(wd, "#Email");
passFld = $(wd, "#Passwd");
signInBtn = $(wd, ":submit").withValue("Sign in");

highlight(userFld);
highlight(userFld);

fill(userFld, GOOGLE_USER);
fill(passFld, GOOGLE_PASS);
click(signInBtn);

createBtn = $(wd, "[role=button]").withText("CREATE");
spreadsheetMenuItem = $(wd, "div").withText("Spreadsheet").below(createBtn);

click(createBtn);
click(spreadsheetMenuItem);

newWnd = $(wd).window().find(".docs-title").withText("Untitled spreadsheet").root().freeze();

titleEditTrigger = newWnd.find(".docs-title-inner");

promptDialog = newWnd.find(".waffle-prompt-dialog");
titleFld = promptDialog.find(".modal-dialog-userInput");
okBtn = newWnd.find("button").withText("OK");

click(titleEditTrigger);
fill(titleFld, "Minium creates a Spreadsheet");
click(okBtn);

headerColB = newWnd.find(".column-header-row th").withText("B");
cellsColB = newWnd.find(".waffle td").below(headerColB);

headerRow5 = newWnd.find(".waffle .row-header-wrapper").withText("5");
cellsRow5 = newWnd.find(".waffle td").rightOf(headerRow5);

cellB5 = cellsColB.filter(cellsRow5);
cellInput = newWnd.find(".cell-input").overlaps(cellB5); 

doubleClick(cellB5);
fill(cellInput, "Minium can edit a Google Spreasheet!");
sendKeys(cellInput, [ Keys.ENTER ]);

close(newWnd);
```