**GitHub User Guide**

---

**Introduction**

GitHub is a web-based platform that enables developers to host, manage, and share code repositories. It allows users to collaborate on projects, track changes, and manage versions of their code using Git. This user guide provides step-by-step instructions on how to get started with GitHub, create and manage repositories, collaborate with other users, and use key features for version control and project management.

---

### **Table of Contents**

1. **Getting Started**
   - Signing Up for GitHub
   - Logging In to GitHub
   - Navigating the GitHub Interface

2. **Creating a Repository**
   - Creating a New Repository
   - Initializing a Repository with a README
   - Cloning a Repository

3. **Managing Repositories**
   - Adding Files to a Repository
   - Creating and Managing Branches
   - Committing Changes
   - Pull Requests

4. **Collaborating on Projects**
   - Forking a Repository
   - Pull Requests and Code Reviews
   - Issues and Discussions
   - Merging Changes

5. **GitHub Actions and Automation**
   - Setting Up Continuous Integration
   - Creating Workflows
   - Running Actions on GitHub

6. **Managing GitHub Pages**
   - Creating a GitHub Pages Site
   - Configuring a Domain Name

7. **Security and Permissions**
   - Setting Repository Access Permissions
   - Managing Collaborators
   - Securing Sensitive Data

8. **Using GitHub with the Command Line**
   - Setting Up Git Locally
   - Git Commands for GitHub
   - Pushing and Pulling Changes

9. **GitHub Notifications and Activity Feed**
   - Customizing Notifications
   - Activity Feed Overview

10. **Frequently Asked Questions (FAQ)**
    - What is GitHub?
    - How do I undo a commit?
    - How do I recover a deleted branch?

---

### **1. Getting Started**

#### **Signing Up for GitHub**
To use GitHub, you first need to create an account. Follow these steps:

1. Visit [[GitHub.com](https://www.github.com/)](https://www.github.com).
2. Click on **Sign up** in the top-right corner.
3. Enter your username, email address, and password.
4. Follow the prompts to verify your email and complete your account setup.

#### **Logging In to GitHub**
Once your account is created, you can log in to GitHub by:

1. Going to [[GitHub.com](https://www.github.com/)](https://www.github.com).
2. Clicking **Sign in** at the top-right corner.
3. Entering your username and password.

#### **Navigating the GitHub Interface**
After logging in, you’ll land on the GitHub dashboard. Key sections of the interface include:

- **Repositories**: View and manage your repositories.
- **Pull Requests**: Track and review pull requests.
- **Issues**: Manage bugs, tasks, and features.
- **Marketplace**: Access GitHub Apps and integrations.

---

### **2. Creating a Repository**

#### **Creating a New Repository**
To create a new repository:

1. From the GitHub homepage, click on the **+** sign in the top-right corner.
2. Select **New repository**.
3. Provide a repository name, description, and select whether it will be public or private.
4. Click **Create repository**.

#### **Initializing a Repository with a README**
It’s a good practice to initialize a repository with a `README.md` file, which describes your project. To do so:

1. Check the box **Initialize this repository with a README** when creating the repository.
2. You can edit the README file directly from the web interface or by cloning the repository to your local machine.

#### **Cloning a Repository**
To clone a repository to your local machine:

1. Navigate to the repository page on GitHub.
2. Click **Code** and copy the repository URL.
3. In your terminal, use the following command:
   ```
   git clone <repository URL>
   ```

---

### **3. Managing Repositories**

#### **Adding Files to a Repository**
To add files to your repository:

1. Navigate to your repository on GitHub.
2. Click on **Add file** and select either **Create new file** or **Upload files**.
3. Follow the prompts to add your file(s) and commit them to the repository.

#### **Creating and Managing Branches**
To create a new branch:

1. Navigate to the repository’s main page.
2. Click on the **Branch** dropdown and type a new branch name.
3. Click **Create branch**.

To switch between branches, use the same dropdown to select the branch you want to work on.

#### **Committing Changes**
After making changes to your code, you need to commit them:

1. In your local repository, use the command:
   ```
   git commit -m "Your commit message"
   ```
2. Push the changes to GitHub:
   ```
   git push origin <branch name>
   ```

#### **Pull Requests**
A pull request is used to propose changes from one branch to another. To create a pull request:

1. Navigate to the repository and select the **Pull Requests** tab.
2. Click **New pull request**.
3. Select the base and compare branches.
4. Add a title and description, then click **Create pull request**.

---

### **4. Collaborating on Projects**

#### **Forking a Repository**
Forking allows you to create a personal copy of someone else’s repository:

1. Navigate to the repository you want to fork.
2. Click **Fork** in the top-right corner.
3. Select your personal account or an organization to fork the repository to.

#### **Merging Changes**
To merge a pull request, review the changes and click **Merge pull request**. GitHub will automatically merge changes if there are no conflicts.

---

### **5. GitHub Actions and Automation**

#### **Setting Up Continuous Integration**
GitHub Actions allows you to automate workflows. To set up a CI pipeline:

1. Navigate to the **Actions** tab of your repository.
2. Choose a template or create a custom workflow.
3. Configure the workflow file and commit it to the repository.

---

### **6. Managing GitHub Pages**

#### **Creating a GitHub Pages Site**
To create a GitHub Pages site:

1. Navigate to the repository’s **Settings** tab.
2. Scroll to the **GitHub Pages** section.
3. Select the branch to publish your site from and choose a theme if needed.

---

### **7. Security and Permissions**

#### **Setting Repository Access Permissions**
You can set access permissions for collaborators and teams. To do so:

1. Go to your repository and click on **Settings**.
2. Under **Collaborators & teams**, click **Invite a collaborator**.
3. Enter the collaborator’s username and select the appropriate permissions.

#### **Securing Sensitive Data**
For sensitive information, such as API keys or passwords, use `.gitignore` to exclude these files from being tracked by Git.

---

### **8. Frequently Asked Questions (FAQ)**

#### **What is GitHub?**
GitHub is a platform for hosting and managing Git repositories, enabling collaboration on software development projects.

#### **How do I undo a commit?**
To undo the last commit, use:
```
git reset --hard HEAD~1
```

---

**Conclusion**

GitHub is a powerful tool for developers to manage and collaborate on code. By following the instructions in this guide, you can effectively create repositories, manage projects, collaborate with teams, and leverage GitHub’s advanced features for an efficient development workflow. Happy coding!

---