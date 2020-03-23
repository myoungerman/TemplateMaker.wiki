This tutorial will teach you how to create a modular Google Doc template that can populate itself with user input as well as other Google Docs. You can complete this tutorial without _any_ prior coding experience!

In this tutorial, you will:
1. Create a Google Doc that will act as the master template.
2. Use clasp to link the template code with your code editor.
3. Set up version control by creating a GitHub repository.
4. Create the user interface (UI), which in this tutorial is a sidebar.
5. Pass input from the UI to a specific location in the template.
6. Append a document to the end of the template.  
7. Commit your changes to the GitHub repository.

## Prerequisites
To create your own modular Google Doc template, make sure you have:
* [Node.js](https://nodejs.org/en/) version 4.7.4 or later
* a code editor, like [Visual Studio Code](https://code.visualstudio.com/download)
* [GitHub Desktop](https://desktop.github.com/)
* a [GitHub](https://github.com/) account

## 1. Create a Google Doc that will act as the master template
1. Create a new Google document.
2. Get the script ID of the document by clicking Tools > Script Editor. Once the Script Editor opens, click File > Project properties. Copy and paste the script ID to Notepad or somewhere else; we'll use it in the next section.
3. Click File > New > HTML file. Name the file "SidebarContent" and click **Ok**.

## 2. Use clasp to link the template code with your code editor
1. Open Node.js command prompt.
2. Type `npm install @google/clasp -g` to install clasp.
3. Type `clasp login`. Your web browser will prompt you to enable clasp access for your email account. Select the email account you used to create the template. Node.js command prompt will return `Authorization successful.` once you've logged in.
4. Type `clasp clone <scriptId>` to clone your project, where `<scriptId>` is the script ID you copied in Section 1, Step 2. Node.js command prompt will return the file path of the cloned project on your computer.

## 3. Set up version control by creating a GitHub repository
With the script editor that's built into Google Docs, there's no way to roll your code back to a previous version if something goes wrong. To solve this, we'll create a GitHub repository, or repo, to store your working code.
1. Login to your GitHub account.
2. [Add your local repository to GitHub Desktop](https://help.github.com/en/desktop/contributing-to-projects/adding-a-repository-from-your-local-computer-to-github-desktop), using the file path of your cloned project from Section 2, Step 4.
3. [Publish your local repository to GitHub](https://help.github.com/en/desktop/contributing-to-projects/adding-an-existing-project-to-github-using-github-desktop), skipping Steps 1 and 2 of the help page.

## 4. Create the user interface (UI)
1. In your code editor, paste this code into Code.js, overwriting the default code. This will add a button to the template's toolbar, where we'll access our macro:
```javascript
function onOpen() // onOpen runs as soon as you open the document.
{
  DocumentApp.getUi()
      .createMenu('My First Macro') // Add a button named 'My First Macro' to the toolbar.
      .addItem('Load the sidebar', 'loadSidebar') // Show 'Load the sidebar' as the option when you click 'My First Macro'.
      .addToUi();
}

function loadSidebar() // loadSidebar runs when you click 'Load the sidebar'.
{
  var html = HtmlService.createHtmlOutputFromFile('SidebarContent'); // Create an HTML output from our HTML file.
  html.setTitle("The Sidebar"); // Set the title of the sidebar.
  DocumentApp.getUi() 
      .showSidebar(html); // Display the HTML file as a sidebar.
}

function populateData(form)
{
  // Paste code here.
}
```
2. In SidebarContent.html, add a sidebar to the template by pasting this code between the `<body>` and `</body>` tags:
```html
  <form id="myFirstForm">
    <p>What's your favorite color?</p>
    <input type="text" name="favoriteColor" value="" />
  </form>
<input type="button" class="action" onclick="formSubmit()" value="Submit" />
```
3. Save SidebarContent.html and Code.js, and then open Node.js command prompt.
4. Navigate to the location of your cloned project from Section 2, Step 4 using 2 commands, `cd` (change directory) and `dir` (directory). To see all of the folders and files in the current file path, type `dir`. To move into a specific folder, type `cd <folderName>`, where `<folderName>` is the directory you want to move into. To return to the previous directory, type `cd ..`.
5. Once you've navigated to your cloned project, type `dir` again. You should see a list of all the files in your project, including SidebarContent.html and Code.js.
6. Type `clasp push` to push your changes from the code editor to the template code on Google Docs.
7. Open or refresh the Google Doc and click **My First Macro** > **Load the sidebar** on the toolbar. If you're prompted to authorize the script, then authorize it and click **My First Macro** > **Load the sidebar** again. The sidebar will appear.
![The sidebar that appears after clicking My First Macro and Load the sidebar.](https://github.com/dorrzun/TemplateMaker/blob/master/Images/createTemplateUserInterface.PNG)

## 5. Pass input from the user interface to a specific location in the template
1. In the Google Doc, type "My favorite color is {placeholder}". {placeholder} is the text our input will replace.
2. In SidebarContent.html, paste this code after the `</body>` tag but before the `</html>` tag:
```javascript
<script type="text/javascript">
  var form = document.forms[0]; /* [0] identifies the first form in the HTML, "myFirstForm". [1] would identify the second
  form, and so on.*/

  function formSubmit()
  {
      google.script.run.populateData(form); // Execute populateData() in Code.js using "myFirstForm" for information.
  }
</script>
```
3. In Code.js, paste this code between the curly braces of `populateData(form)`.
```javascript
  var marker = ['{placeholder}']; // The text to replace.
  var fieldName = [form.favoriteColor]; // What replaces the text.
  var body = DocumentApp.getActiveDocument().getBody();
  for (i=0; i<marker.length; i++)
  {
    if (fieldName[i] != "") // Continue only if the text box isn't blank.
    {
      body.replaceText(marker[i], fieldName[i]); // First argument is the location in the document, second argument is the matching text field on the sidebar.
    }
  }
```
4. In Node.js command prompt, push your changes using `clasp push`. Make sure you saved both files before pushing.
5. Open the Google Doc and click **My First Macro** > **Load the sidebar** on the toolbar. The sidebar will appear.
6. In the sidebar, type a color into the text box, and then click **Submit**. In the body of the Google Doc, {placeholder} will be replaced by the color you typed.

## 6. Append a document to the end of the template
1. Paste this code into Code.js.
```javascript
function appendDocument(url)
{
  var thisDoc = DocumentApp.getActiveDocument();
  var thisBody = thisDoc.getBody();
  var templateDoc = DocumentApp.openByUrl(url); // Pass in url of doc to append.
  var templateBody = templateDoc.getBody();

  for (var i = 0; i < templateBody.getNumChildren(); i++) // Iterate through the elements of the template doc's Body.
  { 
    switch (templateBody.getChild(i).getType()) // Determine what kind of element we're dealing with.
    { 
      case DocumentApp.ElementType.PARAGRAPH: // If it's a paragraph, copy it.
        thisBody.appendParagraph(templateBody.getChild(i).copy());
        break;
      case DocumentApp.ElementType.LIST_ITEM: // If it's a list item...
        var typeOfList = templateBody.getChild(i).getGlyphType(); // Determine if the list item is a bullet or number. Returns an object.
        var typeOfListAsString = JSON.stringify(typeOfList); // Convert the type from an object to a string that will be used in the if statement.
        if (typeOfListAsString = "NUMBER") // If it's a number, copy it as a number.
        {
          var item = thisBody.appendListItem(templateBody.getChild(i).copy());
          item.setGlyphType(DocumentApp.GlyphType.NUMBER);
        } else if (typeOfListAsString = "BULLET") // If it's a bullet instead, copy it as a bullet.
        {
          thisBody.appendListItem(templateBody.getChild(i).copy()).setGlyphType(DocumentApp.GlyphType.BULLET);
        } else { // If it's not a bullet or a number, copy it as a lowercase letter.
          thisBody.appendListItem(templateBody.getChild(i).copy()).setGlyphType(DocumentApp.GlyphType.LATIN_LOWER);
        }
        break;
      case DocumentApp.ElementType.TABLE: // If it's a table, copy it as a table.
        thisBody.appendTable(templateBody.getChild(i).copy());
        break;
      case DocumentApp.ElementType.INLINE_IMAGE: // If it's an image, copy it as an image.
        thisBody.appendImage(templateBody.getChild(i).copy());
        break;
    }
  }
}
```
2. Choose either Option 1 or Option 2 below to append another Google Doc to this one.
### Option 1: Manually paste the URL into a text box
1. In SidebarContent.html, paste this code between lines `<input type="text" name="favoriteColor" value="" />` and `</form>`.
```html
    <p>Enter the URL of the document you want to append:</p>
    <input type="text" name="documentUrl" value="" />
```
2. In Code.js, paste this code immediately after the first curly brace of `appendDocument(url)`.
```javascript
url = url.documentUrl;
```
3. Save both files and push your changes in Node.js command prompt using `clasp push`.
4. Open the Google Doc and click **My First Macro** > **Load the sidebar** on the toolbar. The sidebar will appear.
5. Paste https://docs.google.com/document/d/1fWUositHOmclYu2WRsstfpNX7ptre5R2Ef8Aj0xRXrA/edit?usp=sharing into the new text box, and then click **Submit**. The sample Google document will be appended to the template.
### Option 2: Choose a document from a drop-down list
1. In SidebarContent.html, paste this code between lines `<input type="text" name="favoriteColor" value="" />` and `</form>` to add a drop-down list to the sidebar.
```html
    <select name="sampleDocs">
      <option value="breakfast">Breakfast</option>
      <option value="lunch">Lunch</option>
      <option value="dinner">Dinner</option>
    </select>
```
2. Paste this code anywhere between the curly braces of `formSubmit`.
```javascript
google.script.run.appendDocument(form);
```
3. In Code.js, paste this code immediately after the first curly brace of `appendDocument(url)`.
```javascript
  switch (url.sampleDocs) {
    case ("breakfast"):
      url = "https://docs.google.com/document/d/19-xOA0gCyuZmETEPkR7zujq3g1l0m3TWJBUraST14w4/edit#";
      break;
    case ("lunch"):
      url = "https://docs.google.com/document/d/1H70CvjtOSEzQsh4URso5yigyjotxEwSpx5ZxsfEaBy4/edit?usp=sharing";
      break;
    case ("dinner"):
      url = "https://docs.google.com/document/d/1eG7WzB-45dVZhdbaUlRVfdn2epRUH5ImzOK-hWJs1II/edit#";
      break;
  }
```
4. Save both files and push your changes in Node.js command prompt using `clasp push`.
5. Open the Google Doc and click **My First Macro** > **Load the sidebar** on the toolbar. The sidebar will appear.
6. Select an option from the drop-down list and click **Submit**. The Google Doc will append the document corresponding to your selection.
## 7. Commit your changes to the GitHub repository
1. [Commit the changes you've made to the project.](https://help.github.com/en/desktop/contributing-to-projects/committing-and-reviewing-changes-to-your-project)
## Conclusion
Congratulations, you've successfully created your first modular Google Doc template! Want to further enhance your template? Read some of my other tutorials.