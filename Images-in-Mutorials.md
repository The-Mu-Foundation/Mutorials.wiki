# Setup CyberDuck

So y'all might want to use images in your questions or answer explanations. We're using a CDN to reduce the load on our server. If you want an explanation of why, [here it is](#Why-were-using-a-CDN). The setup takes some time, but once you're set up, it's pretty quick 😄

## Get the things you'll need
First, you'll want to go to [CyberDuck](https://cyberduck.io/download/) and download the version for your OS. I assume you know how to install apps 😉

Also, you'll need to contact me (Ved `vulcan#0604`) to get a `key ID` and `app key`. Make sure I give you both of these things 😁 

## Click on some things
1. Once CyberDuck is installed, open it.
2. Next, hit the Open Connection button.
3. Click on the dropdown where it says `FTP (File Transfer Protocol)` and select Backblaze B2 Cloud Storage.
4. You'll see that it asks you for two things: a `key ID` and an `app key`. That's what you got from me when you [got the things you need](#Get-the-things-youll-need). Enter both of these (make sure you put them in the right spots!).
5. Click `Connect`.
6. You're in!

## Using CyberDuck
**When using CyberDuck, both when you open the app, and before and after you make changes, make sure to click the `Refresh` button.**
Here, you'll see `mutorials`. That's our `bucket`. You want to click on the small triangle to the left of that. You'll see folders inside. You'll also see our logo, the `physics` folder, and other stuff.
- To create a folder:
    1. You need to refresh.
    2. Then right-click and select `New Folder...`.
    3. Enter the name and select `Public` in the dropdown below that.
    4. Hit "Create".
    5. Remember to refresh!
- To upload, 
    1. You need to refresh. 
    2. Go to the folder you want to upload in.
    3. Then right-click and select `Upload`.
    4. Select your file, and hit `Upload`.
    5. Remember to refresh!
- To use an image in a problem
    1. You need to refresh.
    2. Find the image you want to use.
    3. Right-click, then click on Info.
    4. Copy the Web URL.
    5. [Use it in your problem!](#But-what-do-I-do-with-the-link-that-I-have-now)

## What do I do with the link that I have now...
Go to [Admin - Add Question](http://mutorials.org/admin/addquestion), then add the below to your question:
```html
<img src="YOUR URL HERE" alt="ALT TEXT HERE">
```
Why should you use alt text? People who can't see (clearly) should hopefully be able to use our website...

If you're looking to use the logo somewhere, use this instead:
```html
<object id="LOGO URL HERE" data="/static/image.svg" type="image/svg+xml"></object>
```
See the bottom of this page for a full-size render of what the above gives you 😁 

## Why We're Using a CDN
*pasted from discord so kinda messy* 🤷 

cdn stores image, and html code can access it as an image (through `<img src=url>`) and this reduces the *load* on the heroku server. this is because images are large files, and the larger the file, the higher the load on whichever server is serving the image. because we'll be using a cdn, the load of browser requests for images will go to the cdn. cdns are much better at serving out things called *static assets* (a picture of a pulley won't change based on the user that is signed in, hence it is a static asset, but `/homepage` does change, making homepage a *dynamic asset*). this is why we're using a cdn instead of using a heroku server.

why is load important: the heroku dyno will get slower based on how much load it has. cdns, on the other hand, have thousands of servers, so it's not exactly a problem for them. tangentially, this is why cdns are cheaper than using heroku for this stuff.

ALSO (its weird i know) *geographical proximity* matters when transferring large amounts of data (such as large files, in our case images) across the internet. Our heroku server is. uh, i don't know where. say Arizona. someone in New York is going to have slower load speeds for these images than someone in New Mexico. NYer is going to be a sad boi if we were to hold images server-side. OTOH, cdns have thousands of servers stretching across the country. an image hosted on a cdn will go to that NYer from upstate NY, rather than from Arizona. (*locations hypothetical*)

![Mutorials Logo](https://f000.backblazeb2.com/file/mutorials/Mu_Logo_v2.svg)