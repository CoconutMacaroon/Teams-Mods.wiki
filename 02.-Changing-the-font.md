Let's change the font to Comic Sans!

> Tip: Remember, make sure you do this in the right DevTools window. I describe how to open DevTools [here](https://github.com/CoconutMacaroon/Teams-Mods/wiki/Getting-started#opening-devtools)

As a proof-of-concept, lets change the font of Teams to Comic Sans. In the JavaScript console run: `for(let i = 0; i < document.getElementsByTagName("*").length; i++) {document.getElementsByTagName("*")[i].style.fontFamily="Comic Sans MS"}`. This will change the font to Comic Sans.