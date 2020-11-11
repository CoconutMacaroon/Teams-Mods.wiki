Listing everyone in the meeting
> This requires you to have the _Participants_ tab open in the meeting. If you don't, this won't work. Also, remember to close the "Others invited" tab in participants. If you don't close it, those names will be included!

## Printing everyone in the meeting

In the JavaScript console, run this: `for(const item of Array.from(document.getElementsByTagName('li'))){console.log(item.children[1].innerText.split("\n")[0]);}`. It will print out each name.

## But I don't want to print it, I want an array

As an array, use this: `var a = []; for(const item of Array.from(document.getElementsByTagName('li'))){a.push(item.children[1].innerText.split("\n")[0]);}`. The names will be stored in the array `a`.