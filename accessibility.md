# Using the dialog tag for more accessibility

During the Weekly Nerd lectures given by Polypane founder Kilian Valkhof and minor alumni Fenna de Wilde, they explained that the tag is a new HTML element that is used to let your user make choices in the form of a modal. It makes the content easier to read, because the dialog filled the entire screen. The background window is also completely covered, reducing movement. It ensures keyboard users can navigate within the modal without accidentally clicking away and the focus is simply sent straight to the close button making it easier to exit.

I found out that the dialog that I used for the bio was a bit difficult to use and focus with the keyboard, bacause I built it in as a custom hamburger menu instead, with simple HTML/CSS and classlist toggle in JavaScript. I didn't know that the dialog existed, and implemented that instead.

This was the before, where I had a section with a button that acted as a exit. I also had some unexplainable issues with by background that I couldn't fix:

![IMG_0546](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/ee270598-d1d1-4aa4-adf2-767a26402856)

And this is the new result with new styling:

<img width="300" alt="Screenshot 2024-02-14 at 21 02 32" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/5e6710d4-ef3e-4eaf-bd5c-214cd4f9f447">

I removed the background images because I found out that implementation of this is not currently supported on browsers, so I used my pixel box shadow design to match the theme and added a gradient background that reminds me of the rainbow Shard item in Stardew Valley. 
