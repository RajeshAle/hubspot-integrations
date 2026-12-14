
​​Objective: Create a Node application and make API calls.
Tips:

Commit to your repository often. Even if you make small tweaks to your code, it’s best to be committing to your repository frequently.
The subject of the custom object is up to you. Feel free to get creative!
Please create a test account, but DO NOT include your private app access token in your repo.
Ensure you re-merge any working branches into the main branch.
Pre-requisites:

Using Node and node packages
Using Express
Using Axios
Using Pug templating system
Using the command line
Using Git and GitHub
Directions:

Review all the requirements on this page.
Create a new developer test account and complete the following tasks:
Create a private app titled “<first name>’s Practicum Private App” with the following permissions:
crm.schemas.custom (read and write)
crm.objects.custom (read and write)
crm.objects.contacts (read and write)
Create a custom object* (can be done in either the UI or through an API call):
This custom object can be for anything you’d like i.e Pets, Video game characters, Plants, etc. Get creative!
You need at least three custom properties, such as name, bio, etc.
One of the three custom properties must be a string property called “Name”.
Add at least three records to the custom object.
Associate the new custom object with the contacts object type.
*If you don't have access to custom objects, you may use a standard object (contact, company, deal, etc.) to complete this practicum.

3. Fork this GitHub repository as a starting point. Don’t clone this repository.

Click the Fork button on the repository page.
Change the repository name to <first-name>-<last-name>-iwh-i-practicum.
Keep the Copy the main branch only checkbox checked and then click Create Fork.
Follow the instructions on GitHub to clone this repository to your local development environment.
4. Your folder and file structure should look like this:

public/css folder
style.css file
views folder
contacts.pug (for reference only)
.gitignore file
This may not be visible in the file system because of the leading dot. Ensure your file system shows hidden files and folders.
index.js file (includes sample code for your reference only)
package.json (includes all node packages you’ll need)
Dependencies:
axios
dotenv
express
pug
README.md
5. Add to your README a link to the list view of the custom object you made. Your link should look like this: https://app.hubspot.com/contacts/<test-account-id>/objects/<custom-object-id>/views/all/list

This link should be from the test account you created earlier.
6. Create a new branch off of the main branch using git branch working-branch. Then run git checkout working-branch to move to the new branch you just created. Finally, make your first commit to your forked repo with the following commit message: “First commit to my Integrating With HubSpot I: Foundations practicum repository.”

7. Install the Node modules to your local machine by running npm install. All of the Node modules you’ll need are included in the package.json file. This will add the node_modules folder to your local development environment.

8. In the index.js file, you’ll create three routes:

An app.get for the homepage ("/").
An app.get for rendering the HTML form in a pug template called updates. (“/update-cobj”)
The HTML form should have fields to create a new CRM record with the three custom properties you created.
An app.post for the route ("/update-cobj") that sends along the data captured by the HTML form.
Note: Inside of the practicum repository, you’re provided with sample code that calls contacts, not custom objects, to help you understand how your code should be structured.

9. First, create an app.get route for “/update-cobj”.

Create a new pug template called updates in the views folder.
Render the updates template and pass along a page title called Update Custom Object Form | Integrating With HubSpot I Practicum.
In the updates pug template, add a link “Return to the homepage” that links to the root route.
10. Next, let’s focus on the code you’ll write inside of the app.post route.

Make a POST request with the HTML form data to create a new CRM record.
After the CRM record is created, write a redirect back to the homepage.
11. Finally, let’s focus on the app.get homepage ("/") route.

Make a GET request to retrieve the CRM record data. Make sure to get all of the custom property fields data.
Create a pug template called homepage in the views folder to render an HTML table.
Pass the CRM record data as a variable to the template.
The template should display the list of custom objects in a table format, with columns for the custom object’s individual properties.
In the homepage pug template, add a link at the top that says “Add to this table” and links to the “/update-cobj” route. Your homepage should look similar to the screenshot below.

12. Test your app by running node index.js in your terminal and open up the link to the localhost to make sure it works as expected. You should be able to create a new CRM record on the “/update-cobj” route and then see those changes reflected in the homepage table.

13. Re-merge your working branch into your main branch in GitHub. Copy the shareable link to the forked repository and paste it into the input field in the “Submit Integrating With HubSpot I Practicum” form and click Submit.

Please do not use the upload option.
Please share a link to a public GitHub repository. You don’t need to deploy this to a hosting service.
Please do not submit a link to a page preview.
Please also do not submit a link to an in-app page, like the page editor, design manager, or theme settings areas.
We will not accept previously-created integrations or existing websites for this practicum.
Repositories without significant commit history will not be considered.
14. The HubSpot Academy Developer Team will send you an email if your practicum does not meet the requirements, which will include general feedback on why your practicum did not pass. Given the volume of submissions that we receive, it's not possible to provide specific feedback on every practicum, so please review these instructions carefully when completing this exercise. However, if you reach out to us, we’re happy to reply if you have any questions. You may email developerpracticums@hubspot.com with questions.

Requirements:

All work must be your own. During the grading process, we will check the revision history. Submissions that do not meet this requirement will not be considered.
You must have at least three new routes in your index.js file and two new pug templates, one for the homepage and one for the form.
You must create a developer test account and link to the custom object list page in your README.md file (please see step 5). Submissions that do not meet this requirement will not be considered.
