# A7 XSS

Cross-site scripting, or XSS, is a type of client-side code injection attack, where an attacker executes a malicious script in a user's browser.
This attack can take two forms. Direct, persistent or Stored XSS (Stored XSS), which occurs when the script remains stored on the server. On the other hand, Reflected XSS (Reflected XSS) is the most common and is not stored on the server, usually by manipulating URLs. There is also DOM-based XSS, which is a more advanced and complex XSS attack that alters the object model of the document. The damage this attack can cause includes session hijacking, redirection to phishing sites, redirection to fake pages and downloading of malicious software.

The stored XSS vulnerability has been introduced twice in the application. One in the message screen, whereby an attack can be made from the contact screen. That is, an attacker could enter a statement with an XSS attack such as one of the following:


```Javascript
<img src="#" onclick=alert(document.cookie)>
<a onmouseenter=alert(document.cookie)>click me!</a>
<a onclick=alert(document.cookie)>click me!</a>
<img src="notValidUrl" onerror=alert(document.cookie)>
```

This sentence in the message body would then be stored on the server, and when an administrator reads the messages it can be attacked, as shown in the figure below.

<img src="https://imagizer.imageshack.com/img922/5352/mp0lbS.png" height="500">

Similarly, the other can be done from the post creation screen. This could be a more common attack, since being a blog, a website with the same functionality could let users write over native HTML to customise their posts, in the same way as it is done on our vulnerable website. The attack could be performed by being authenticated and creating a post with the XSS attack in the body of the message and being public. We could use any of the sentences we saw earlier, such as putting a link in the word "click me".

<img src="https://imagizer.imageshack.com/img923/1299/aIqqVc.png" height="400">

Once published, all users who see that post can be attacked.

<img src="https://imagizer.imageshack.com/img923/4851/2MShWT.png" height="450">

Similarly, another XSS vulnerability has been added but of the mirrored type on the main page. On this page there is a search engine that has the v-html component enabled, and although it does not make much sense, it is interesting to see this component add different types of XSS vulnerabilities. The attack could be done by simulating our page and our HTML could be loaded with the attack data. Still, it is quite difficult, as this kind of attacks usually have a concatenation of the loading of the attack in the URL, but with the chosen programming languages this cannot happen. Likewise, it could even be possible, through social engineering, for the user to load the malicious payload himself, resulting in what would be a Self-XSS attack.


This is all due to the v-html component, but even if we were to stop using it, VueJS has several libraries in which v-html is used, for example in the Vux library. This would cause an indirect use of this directive and could lead to an XSS attack.

Therefore, always keep in mind that we must sanitise all user input, as we have done in other posts, either by checking manually or by using libraries such as validator-js.
