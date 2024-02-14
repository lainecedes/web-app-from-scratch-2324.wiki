# App deployment

Due to Github Pages not supporting dynamic pages, I had to find another deployment service elsewhere, I found a bunch of deployment services online and during the advanced workshop in class:

1. Vercel
2. Render
3. Glitch
4. Heroku

I went to try Vercel, and had run into issues that I couldn't fix, so I tried Render instead.

## Vercel
Vercel is a cloud platform for static sites and serverless functions. They are the company behind the development of Next.js. This allows for easy deployment of web projects with ease, or so I've heard...

### Attempt to deploy on Vercel failed
I tried to deploy my site to test to see if it was working, and had to follow steps. A few of these were that I had to install the npm module vercel and make a configuration file named vercel.json. This configuration basically tells Vercel how to build and serve the Node.js app.

The file looks like this: 

![carbon](https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/728a2d51-9668-45f8-87bf-8ee1e0323bc7)

My API wasn't retrieving any data, and I didn't know that you had to store your environmental variables on Vercel itself for it to work. In the settings at the project page, you can add your environment variables so that Vercel can read that from a secure location. However, I had some 500 Internal Server Errors that I struggled a lot with, and due to the short amount of developing time, I decided to go with another deployment server instead. 


# Render
I decided to go with Render instead. Surprisingly, Render doesn't require any module packages and configurations to install, you just had to connect your repository, specify the branch and root directory, build and start command and it deployed for you online. I did it in a few seconds without any issues!

What I also liked about Render is how the logs are similar to your terminal logs in VS Code, so if a error occurred I could understand it better and fix it quickly, such as this example where I forgot to specify a module in my server file:

<img width="942" alt="Screenshot 2024-02-14 at 21 28 42" src="https://github.com/lainecedes/web-app-from-scratch-2324/assets/65594330/ceada195-14dc-4d1d-8381-fb10d292acbd">


