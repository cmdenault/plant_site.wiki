_**How I got from local to launched on Github pages!**_

1. Create repository with same name as local folder

2. <code>npm install gh-pages --save-dev</code> in terminal in your project folder

3. Add the following lines to package.json as the first lines in the script section <br> <code>"predeploy": "npm run build",<br>
"deploy": "gh-pages -d dist",</code>

4. add the line as the new first line in the package.json file: <br> <code>"homepage": "https://cmdenault.github.io/plant_site",</code><br> where plant_site is the name of the project and repo

5. In the vite.config.js file add this line before plugins: <code>[react()]</code>,
<code>base: "/plant_site",</code>

6. stage, commit, and push to GitHub. Need to do in terminal (I've been doing it initially in vs code source control menu but it doesn't work without doing it in terminal.


***

Your local repository doesn't have a configured remote origin URL, which is required to deploy your React app to GitHub Pages. Here’s how you can fix this issue:

1. **Initialize a Git repository (if not already done):**

   If your project is not already a git repository, initialize it:

   ```sh
   git init
   ```

2. **Add your remote repository:**

   You need to add the remote repository URL to your local git repository. Replace `<USERNAME>` with your GitHub username and `<REPO>` with your repository name.

   ```sh
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   ```

3. **Verify the remote URL:**

   You can verify that the remote URL has been added correctly by running:

   ```sh
   git remote -v
   ```

   This should show something like:

   ```sh
   origin  https://github.com/<USERNAME>/<REPO>.git (fetch)
   origin  https://github.com/<USERNAME>/<REPO>.git (push)
   ```

4. **Add, commit, and push your changes:**

   Ensure that all your changes are committed and pushed to the repository:

   ```sh
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

   If you’re using a branch other than `main`, replace `main` with your branch name.


***


7. <code> npm run deploy </code>

Troubleshooting:
* maybe run <code>npm run build</code>
