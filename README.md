# Integrating With HubSpot I: Foundations — Practicum

**Objective:** Create a Node application that makes HubSpot API calls to create and display custom object records.

---

## Custom Object List View

> Replace the placeholders below with the IDs from the **developer test account** you created.

[View the custom object list in HubSpot](https://app.hubspot.com/contacts/<test-account-id>/objects/<custom-object-id>/views/all/list)

Link format: `https://app.hubspot.com/contacts/<test-account-id>/objects/<custom-object-id>/views/all/list`

---

## Tips

- **Commit often.** Even small tweaks should be committed to your repository frequently.
- **Be creative.** The subject of the custom object is up to you.
- **Protect your token.** Create a test account, but **do not** include your private app access token in your repo.
- **Merge back to `main`.** Make sure any working branches are merged into the main branch before you submit.

## Prerequisites

You should be comfortable with:

- Node and Node packages
- Express
- Axios
- The Pug templating system
- The command line
- Git and GitHub

---

## Directions

### 1. Review the requirements

Read through all the requirements on this page before you begin.

### 2. Set up HubSpot

Create a new **developer test account**, then complete the following tasks.

**Create a private app** titled `<first name>'s Practicum Private App` with these scopes:

| Scope | Access |
| --- | --- |
| `crm.schemas.custom` | Read and write |
| `crm.objects.custom` | Read and write |
| `crm.objects.contacts` | Read and write |

**Create a custom object** (in the UI or through an API call):

- The object can be about anything: Pets, Video game characters, Plants, and so on.
- It needs **at least three custom properties**, such as name, bio, etc.
- One of those properties must be a **string property called `Name`**.
- Add **at least three records** to the custom object.
- **Associate** the new custom object with the **contacts** object type.

> **Note:** If you don't have access to custom objects, you may use a standard object (contact, company, deal, etc.) to complete this practicum.

### 3. Fork the starter repository

- Fork the GitHub repository provided as a starting point. **Don't clone it.**
- Click the **Fork** button on the repository page.
- Rename the repository to `<first-name>-<last-name>-iwh-i-practicum`.
- Keep **Copy the main branch only** checked, then click **Create Fork**.
- Follow the instructions on GitHub to clone your fork to your local development environment.

### 4. Check your folder structure

```text
.
├── public/
│   └── css/
│       └── style.css
├── views/
│   └── contacts.pug        # for reference only
├── .gitignore              # hidden file; make sure your file system shows hidden files
├── index.js                # includes sample code for reference only
├── package.json            # includes all the Node packages you'll need
└── README.md
```

**Dependencies:** `axios`, `dotenv`, `express`, `pug`

### 5. Add your list view link

Add a link to the list view of the custom object you made to this README (see the [Custom Object List View](#custom-object-list-view) section above). The link must come from the test account you created earlier.

### 6. Create a working branch and make your first commit

```bash
git branch working-branch
git checkout working-branch
```

Then make your first commit to your forked repo with this message:

```text
First commit to my Integrating With HubSpot I: Foundations practicum repository.
```

### 7. Install dependencies

```bash
npm install
```

This installs everything listed in `package.json` and adds the `node_modules` folder to your local environment.

### 8. Plan your routes

In `index.js`, create three routes:

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` | Homepage |
| `GET` | `/update-cobj` | Renders the HTML form in a Pug template called `updates` |
| `POST` | `/update-cobj` | Sends along the data captured by the HTML form |

The HTML form should have fields to create a new CRM record with the three custom properties you created.

> **Note:** The repository includes sample code that calls **contacts**, not custom objects, to help you understand how your code should be structured.

### 9. Build the `GET /update-cobj` route

- Create a new Pug template called `updates` in the `views` folder.
- Render the `updates` template and pass along a page title: `Update Custom Object Form | Integrating With HubSpot I Practicum`.
- In the template, add a **"Return to the homepage"** link that points to the root route.

### 10. Build the `POST /update-cobj` route

- Make a `POST` request with the HTML form data to create a new CRM record.
- After the record is created, redirect back to the homepage.

### 11. Build the `GET /` homepage route

- Make a `GET` request to retrieve the CRM record data. Make sure you get **all** of the custom property fields.
- Create a Pug template called `homepage` in the `views` folder that renders an HTML table.
- Pass the CRM record data to the template as a variable.
- The table should list the custom objects, with a column for each of the object's properties.
- At the top of the template, add an **"Add to this table"** link pointing to the `/update-cobj` route.

### 12. Test your app

```bash
node index.js
```

Open the localhost link in your browser. You should be able to create a new CRM record on the `/update-cobj` route and then see it appear in the homepage table.

### 13. Merge and submit

1. Merge your working branch into `main` in GitHub.
2. Copy the shareable link to your forked repository.
3. Paste it into the input field of the **Submit Integrating With HubSpot I Practicum** form and click **Submit**.

**Submission rules:**

- Don't use the upload option.
- Share a link to a **public** GitHub repository. You don't need to deploy to a hosting service.
- Don't submit a link to a page preview.
- Don't submit a link to an in-app page, such as the page editor, design manager, or theme settings.
- Previously created integrations or existing websites will not be accepted.
- Repositories without significant commit history will not be considered.

### 14. Feedback

The HubSpot Academy Developer Team will email you if your practicum doesn't meet the requirements, with general feedback on why it didn't pass. Because of the volume of submissions, specific feedback isn't possible for every practicum, so review these instructions carefully. If you have questions, email [developerpracticums@hubspot.com](mailto:developerpracticums@hubspot.com).

---

## Requirements Checklist

- [ ] All work is your own. Revision history is checked during grading.
- [ ] `index.js` has **at least three new routes**.
- [ ] There are **two new Pug templates**: one for the homepage and one for the form.
- [ ] You created a **developer test account**.
- [ ] This README links to the **custom object list page** (see step 5).

> Submissions that don't meet the developer test account and README link requirements will not be considered.