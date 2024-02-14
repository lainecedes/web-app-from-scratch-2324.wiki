# Working with Node.js and Express

## From Static to Dynamic using Node.js and Express
While working on my app, I found out that the API I wanted to use is external and required a private key, so that meant I had to convert my static web app and files to a dynamic Node.js web server.

So I did this by:
1. Installing node and npm doing `npm install` and `node install`
2. Installing express `node install express`
3. use `npm init` to make a package.json
4. Making a environment variable env. 
  - This is important not to push this because I will store my private key here
5. Making a .gitignore
  - This to prevent pushing the environment variable and node_modules file
6. Creating my server file index.js and setting up the modules, port and routes

For rendering my data, I used EJS (Embedded Javascript) and converted my index.html file to a index.ejs file. I made a partials folder and set my head.ejs with links to styling etc for easy loading.

The reason why I used EJS is because I worked with Handlebars before and wanted to try out something new.

Et voila, my new server set up.

<img width="160" alt="Screenshot 2024-02-14 at 20 45 06" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/3022a853-5a70-4b46-9fd8-c784abf85ca8">

## Packages

I installed the following packages for use:
1. express
2. dotenv for storing environment variables
3. node-fetch to use fetch api in server side
4. nodemon for easier code executing
5. ejs for the view template
6. https

