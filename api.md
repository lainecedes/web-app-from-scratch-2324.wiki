
# Loading personal data and the Nookipedia API

## JSON data in client-side Javascript
While making my JSON format, I didn't really get the memo on how I should write it, so I started with making a format directly into my client side script alongside my static files. There I stored the data in a profiles variable and loaded this data along with assigning the correct properties in my HTML dynamically using a innerHTML tag.

![jsoninscript](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/7416d877-3fe8-45d0-8baf-d3385ba141dc)

![jsonuserselect](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/5b5474d7-bdf4-438c-b35a-1cdfdf5f8ba8)

![jsonhtml](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/0091e6b4-80f0-43ef-b360-d98079fdae85)

After it was announced that the data should be stored into separate instead I then converted this format into a new data.json file instead.
I also added the additional data that is going to be used for the team app and the app that the minor is building to showcase our profiles and work.
 
![newjsonfile](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/07377820-4fea-4abd-8f32-a7f47495eef4)


## Nookipedia API
For the API, I will be using the Nookipedia API. The Nookipedia API is an external REST API that provides endpoints for retrieving Animal Crossing data pulled from the Nookipedia wiki. The key benefits to this API is that you can access data that spans the entire Animal Crossing Series, so not just from Animal Crossing: New Horizons, for example, and this data is constantly updated.

The API requires obtaining a key, so that means that this key must be kept private. For one of my favorite games Animal Crossing, I wanted to build a new NookPhone feature where you click on the icon, and a NookPhone appears with data of my favorite rabbit villagers.

For this, I used the fetch API on the server side to connect to the url, added my endpoint (in this case `?species=rabbits`)retrieved a response and converted this to JSON format. If something goes wrong, then an error is catched. I stored this data in the variable villagers and rendered this to my HTML (ejs) file.

![appjs](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/f46de6b5-f842-419f-8c27-a5dfffd624d4)

From there on, I inserted the data with the EJS syntax using a forEach loop to loop through all rabbit villagers and showcasing it in my phone:

![ejs](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/bf64e729-11e3-4ddf-8dcc-c5bc5f198a33)


The results:

<img width="400" alt="Screenshot 2024-02-14 at 12 55 54" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/85382f34-020b-4c0c-92c8-6c91e8fe4060">


### From Static to Dynamic using Node.js and Express
While working on my app, I found out that the API I wanted to use is external and required a private key, so that meant I had to convert my static web app to a dynamic Node.js web server.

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

Et voila, my new server set up.

<img width="160" alt="Screenshot 2024-02-14 at 20 45 06" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/3022a853-5a70-4b46-9fd8-c784abf85ca8">

