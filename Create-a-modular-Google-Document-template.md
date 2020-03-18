This tutorial will teach you how to create an automated Google Docs template that can populate itself with user input as well as other Google Docs. You can complete this tutorial without _any_ prior coding experience!

In this tutorial, you will:
1. Create a Google document that will act as the master template.
2. Use clasp to link the template code with your code editor.
3. Set up version control by creating a GitHub repository.
4. Add the user interface (UI), which in this tutorial is a sidebar.
5. Append a specific document to the end of the master template.  
6. Pass data from the UI to a specific location in the master template.

## Prerequisites
To create your own modular Google Document template, make sure you have:
* [Node.js](https://nodejs.org/en/)
* a code editor, like [Visual Studio Code](https://code.visualstudio.com/download)
* [GitHub Desktop](https://desktop.github.com/)
* a [GitHub](https://github.com/) account

## 1. Create a Google document that will act as the master template
1. Create a new Google document.
2. Get the script ID of the document by clicking Tools > Script Editor. Once the Script Editor opens, click File > Project properties. Copy and paste the script ID to Notepad or somewhere else; we'll use it in the next section.
3. Click File > New > HTML file. Name the file and click **Ok**.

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

## 4. Add the user interface
To add a basic user interface to your template, add this code to your HTML file: