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

I wanted to go for a pixel themed look, so I played with the box shadows to create this effect.

![carbon(1)](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/6e7fd2ef-715c-44ec-8850-004116040662)

***

### Javascript

I used the fetch api to retrieve data from my JSON file here: 

![fetchjs](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/db918353-2f52-4e40-84f8-89a9ddcb27b4)

This works the same as fetching data from my external API, only the main difference is that I retrieve it from my file instead of the API url.

I thought it was also fun to make a real time digital clock built in the NookPhone to make the phone more dynamic and for the people that like small details like me:

![nookphone](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/5351e795-4c2b-44c0-8ed4-506ea541af07)
<img width="388" alt="Screenshot 2024-02-14 at 23 03 40" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/024c4a97-97e4-4c8c-98a6-78f4ccb30512">



