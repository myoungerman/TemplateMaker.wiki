This tutorial will teach you how to create an automated Google Doc template that can populate itself with user input as well as other Google Docs. You can complete this tutorial without _any_ prior coding experience!

In this tutorial, you will:
1. Create a Google document that will act as the master template.
2. Use clasp to link the template code with your code editor.
3. Set up version control by creating a GitHub repository.
4. Create the user interface (UI), which in this tutorial is a sidebar.
5. Pass input from the UI to a specific location in the master template.
6. Append a document to the end of the master template.  

## Prerequisites
To create your own modular Google Document template, make sure you have:
* [Node.js](https://nodejs.org/en/)
* a code editor, like [Visual Studio Code](https://code.visualstudio.com/download)
* [GitHub Desktop](https://desktop.github.com/)
* a [GitHub](https://github.com/) account

## 1. Create a Google document that will act as the master template
1. Create a new Google document.
2. Get the script ID of the document by clicking Tools > Script Editor. Once the Script Editor opens, click File > Project properties. Copy and paste the script ID to Notepad or somewhere else; we'll use it in the next section.
3. Click File > New > HTML file. Name the file "SidebarContent" and click **Ok**.

## 2. Use clasp to link the template code with your code editor
1. Open Node.js command prompt.
2. Type `npm install @google/clasp -g` to install clasp.
3. Type `npm login`. Your web browser will prompt you to enable clasp access for your email account. Select the email account you used to create the Google Document template. Node.js command prompt will return `Authorization successful.` once you've logged in.
4. Type `clasp clone <scriptId>` to clone your project, where `<scriptId>` is the script ID you copied in Section 1, Step 2. Node.js command prompt will return the file path of the cloned project on your computer.

## 3. Set up version control by creating a GitHub repository
With the script editor that's built into Google Docs, there's no way to roll your code back to a previous version if something goes wrong. To solve this, we'll create a GitHub repository, or repo, to store your working code.
1. Login to your GitHub account.
2. [Add your local repository to GitHub Desktop](https://help.github.com/en/desktop/contributing-to-projects/adding-a-repository-from-your-local-computer-to-github-desktop), using the file path of your cloned project from Section 2, Step 4.
3. [Publish your local repository to GitHub](https://help.github.com/en/desktop/contributing-to-projects/adding-an-existing-project-to-github-using-github-desktop), skipping Steps 1 and 2 of the help page.

## 4. Create the user interface (UI)
1. In your code editor, paste this code into your Code.js file to add a button to the template's toolbar, where we'll access our macro:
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
2. Add a sidebar to the template by pasting this code into your SidebarContent.html file:
```html
<html>
  <head>
    <base target="_top">
  </head>
  <body>
  <form id="myFirstForm">
    <p>What's your favorite color?</p>
    <input type="text" name="favoriteColor" value="" />
  </form>
<input type="button" class="action" onclick="formSubmit()" value="Submit" />
  </body>
</html>
```
3. Save both files, and then open Node.js command prompt.
4. Navigate to the location of your cloned project from Section 2, Step 4 using 2 commands, `cd` (change directory) and `dir` (directory). To see all of the folders and files in the current file path, type `dir`. To move into a specific folder, type `cd <folderName>`, where `<folderName>` is the directory you want to move into. To move backwards, type `cd ..`.
5. Once you've navigated to your cloned project, type `dir` again. You should see a list of all the files in your project, including SidebarContent.html and Code.js.
6. Type `clasp push` to push your changes from the code editor to the template code on Google Docs.
7. Open your Google Doc and click **My First Macro** > **Load the sidebar** on the toolbar. If you're prompted to authorize the script, then authorize it and click **My First Macro** > **Load the sidebar** again. The sidebar will appear.
![The sidebar that appears after clicking My First Macro and Load the sidebar.](https://github.com/dorrzun/TemplateMaker/blob/master/Images/createTemplateUserInterface.PNG)

## 5. Pass input from the user interface to a specific location in the template
1. In the template, type "My favorite color is {placeholder}". {placeholder} is the text our input will replace.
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
  var marker = ['{placeholder}'];
  var fieldName = [form.favoriteColor];
  var body = DocumentApp.getActiveDocument().getBody();
  for (i=0; i<marker.length; i++)
  {
    if (fieldName[i] != "")
    {
      body.replaceText(marker[i], fieldName[i]); // First argument is the location in the document, second argument is the matching text field on the sidebar.
    }
  }
```
4. In Node.js command prompt, push your changes using `clasp push`. Make sure you saved both files before pushing.