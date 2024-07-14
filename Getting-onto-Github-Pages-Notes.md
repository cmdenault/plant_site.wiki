_**How I got from local to launched on Github pages!**_

1. Create repository with same name as local folder

2. <code>npm install gh-pages --save-dev</code> in terminal in your project folder

3. Add the following lines to package.json as the first lines in the script section <br> <code>"predeploy": "npm run build",<br>
"deploy": "gh-pages -d dist",</code>

4. add the line as the new first line in the package.json file: <br> <code>"homepage": "https://cmdenault.github.io/plant_site",</code><br> where plant_site is the name of the project and repo

5. In the vite.config.js file add this line before plugins: <code>[react()]</code>,
<code>base: "/plant_site",</code>

6. stage, commit, and push to GitHub. 

7. <code>npm run deploy</code>

Troubleshooting:
* maybe run <code>npm run build</code>
