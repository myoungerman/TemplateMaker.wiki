This tutorial will teach you how to create an automated Google Docs template that can populate itself with user input as well as other Google Docs. You can complete this tutorial without _any_ prior coding experience!

In this tutorial, you will:
1. Create a Google document that will act as the master template.
2. Use clasp to work on the template code from your code editor.
3. Set up version control by creating a GitHub repository.
4. Set up the user interface (UI), which in this tutorial is a sidebar.
5. Append a specific document to the end of the master template.  
6. Pass data from the UI to a specific location in the master template.

## Prerequisites
To create your own modular Google Document template, make sure you have installed the latest versions of:
* [Node.js](https://nodejs.org/en/)
* a code editor, like [Visual Studio Code](https://code.visualstudio.com/download)
* [GitHub Desktop](https://desktop.github.com/)

## 1. Create a Google document that will act as the master template
1. Create a new Google document.
2. Get the script ID of the document by clicking Tools > Script Editor. Once the Script Editor opens, click File > Project properties. Copy and paste the script ID to Notepad or somewhere else; we'll use it in the next section.

## 2. Use clasp to work on the template code from your code editor
1. Open Node.js command prompt.
2. Type `npm install @google/clasp -g` to install clasp.
3. Type `npm login`. Your web browser will prompt you to enable clasp access for your email account. Select the email account you used to create the Google Document template. Node.js command prompt will return `Authorization successful.` once you've logged in.
4. Type `clasp clone <scriptId>` to clone your project, where `<scriptId>` is the script ID you copied in the previous section. Node.js command prompt will return the location of the cloned project on your computer.
 