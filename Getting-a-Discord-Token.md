# Getting a Discord Token.

## Intro
To use the RankSync plugin, you'll need a Discord bot. In this tutorial you'll learn how to create a Discord bot and how to get its private token. 

## Let's begin!

At first, we're going to this page: [Discord Applications](https://discordapp.com/developers/applications/), please make sure you're account has a verified mail account. When you're on this screen, you'll have to click on the `Create an application` button.
![Create an application](https://i.gyazo.com/014969fc7d76b61c421071ebcab68c0f.png)

If you clicked the `Create an application` button, you should get a screen like this.
![Application created](https://i.gyazo.com/02e3e9c7f67e785820c9a0907b576ff8.png)

Right now, we'll change the name of the bot. To do this, we go to the name field and change the name from "My Application" to a name that you want to use. For this example, we'll call it "SwearDetector". This is the name that the bot will have when we're on our Discord server. Discord should give you an message "Careful - you have unsaved changes!". Hit the green `Save Changes` button and your name has changed!
![Change name](https://i.gyazo.com/0e87b4258c7b98031628fabd2495ee74.png)

Well, we've added the application to Discord and changed its name, but it isn't a bot yet. In order to do this, we'll add is as a bot by navigating from the `General Information` button, to the `Bot` screen on the left side of your screen. When you switch to the `Bot` screen, something like this should appear.
![Add bot](https://i.gyazo.com/902cbd5c820b13af6eb5b0300bbe220c.png)

On the right side of your screen, there is an `Add Bot` button. If you click this button, this screen should appear. Just click `Yes, do it!`.
![Add bot confim](https://i.gyazo.com/f7555858885ae31c93a24a5b39f805ef.png)

After doing that, this screen should appear. Right here, there is a part with a `Token`. This is the token we where looking for! You can copy this token and paste it in your config.
![Copy private token](https://i.gyazo.com/839900d2fe04f51398d455ca8bb511f7.png)

But we're not there yet. We haven't added the bot to your Discord server. To do this we'll have to switch back from the `Bot` menu to the `General Information` screen. Here you'll find the "CLIENT ID". We need to use this in order to add it to your server.
![Client ID](https://i.gyazo.com/ac93ea8e866e814f3fd8c5782ba190c0.png)

To add the bot to your Discord server, you'll have to replace the `CLIENT_ID` with this value in the following URL: `https://discordapp.com/oauth2/authorize?&client_id=CLIENT_ID&scope=bot&permissions=8`. After that you can enter the URL in your browser and go to that URL.

Something like this should appear. Just select your server and click `Authorize` (in my case Autoriseer because I'm Dutch, I'm sorry) and than you've added the RankSync Bot to your server! Congratulations! But we've just one thing to do in order to make sure everything will work as it's supposed to do.
![Authorize](https://i.gyazo.com/a44368694d3d1a5d2a7b60c1b9726de5.png)

Right now we need to get back to your Discord server and navigate to the "Roles" in your "Server Settings".
![Server Settings](https://i.gyazo.com/66115ee15d46fc5ee273707ee255f6f4.png)
![Roles](https://i.gyazo.com/e2236b3bece83c31e5b2a29791c1c38b.png)

Right here you can see that the "KipBot" role is at the bottom. In order to get the bot to issue the ranks, it should be moved to the top of all the roles, you can do this by dragging it at the top.
![Drag](https://i.gyazo.com/5d535a7ed1511d970a2781ee8892ad00.png)

After that hit the "Save Changes button at the bottom. After that your bot should be installed properly!
![Drag](https://i.gyazo.com/0ab4527d073bed70b4076d132d1661af.png)