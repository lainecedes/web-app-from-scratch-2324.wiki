# Files

## Static

### HTML 
First I made my HTML file. These are plain sections, which contains my avatar image that acts as a button, because I want to open my bio as a popup like in Stardew Valley. I've also made an unordered list item that will act as a favorite games interface, as seen in this example in Stardew Valley:

![afbeelding](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/48602a15-3180-46d4-8084-09e766e39c47)
Source: [r/StardewValley on Reddit](https://www.reddit.com/r/StardewValley/comments/17ptqfd/the_forge_interface_looks_bugged/)

Then I made a section that will showcase my personal information such as age, number and username, and one that contains bio dialog that's triggered by the avatar button. 
***



### CSS
Then I started with my CSS styling. I made some custom properties since i'm reusing the same color on different parts. I have a design where items are placed specifically, so I figured I should try and use grid instead of flex. Here's how I styled my personal information using grid columns and rows:

![gridexample2](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/be338627-ccf8-4fb4-90c9-626647e48f8a)


### Javascript
And last, my script file in Javascript. I made a script.js file, where I put functions for opening and closing the bio dialog using a classlist toggle.

#### Data
For the first version of loading my data, I used a JSON format directly in my client side script. I stored my data in a profiles variable and loaded this data in my HTML using a innerHTML tag:

![jsoninscript](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/7416d877-3fe8-45d0-8baf-d3385ba141dc)

![jsonuserselect](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/5b5474d7-bdf4-438c-b35a-1cdfdf5f8ba8)

![jsonhtml](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/0091e6b4-80f0-43ef-b360-d98079fdae85)
***


### From Static to Dynamic
While working on my app, I found out that the API I wanted to use is external and required a private key, so that meant I had to convert my static web app to a dynamic Node.js web server.



