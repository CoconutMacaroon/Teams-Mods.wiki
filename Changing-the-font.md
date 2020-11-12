Let's change the font to Comic Sans!

> Tip: Remember, if you have the New Meeting Experience, and you try this, you will need to find the right DevTools for the meetings you join. Note that you will have to do this for each meeting. Also, if you want to change the font of notifications, just run this in the DevTools for notifications (I describe the different DevTools pages in another wiki page

As a proof-of-concept, lets change the font of Teams to Comic Sans. In the JavaScript console run: `for(let i = 0; i < document.getElementsByTagName("*").length; i++) {document.getElementsByTagName("*")[i].style.fontFamily="Comic Sans MS"}`. This will change the font to Comic Sans.