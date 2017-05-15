Forumactif Messenger allows you to configure it the way you want. There's a handful of configuration options and this page will go over each one. Use the list below to quickly jump to an option.

**Quick Navigation**
- [chat_page](#chat_page)
- [main_title](#main_title)
- [embed](#embed)

### chat_page
The `chat_page` config option determines the initial page that's loaded into FAM. By default this option is an empty string `''` which loads the forums and categories on the main index. You can change this option to load a category, forum, or topic. See the examples below.

**category :** `chat_page : '/c1-my-first-category'`

**forum :** `chat_page : '/f1-my-first-forum'`

**topic :** `chat_page : '/t1-my-first-topic'`

Generally speaking, all you need to do is copy the URL of that page you want to load and paste it here. Note that the URL must link to either a category, forum, or topic. Anything else may cause an error.


### main_title
The `main_title` config option changes the initial title of FAM. By default it's set as "Select a Group" and changes when you navigate to a forum or topic. If there's nowhere to navigate this title remains the same. Change the main_title to "My awesome chatbox" to get a feel for how it works.


### embed
`embed` is a slightly advanced option that allows you to embed FAM into a container on your forum. It takes any type of CSS selector, so paste the CSS selector of the element that you want FAM to be inside.. `body` or `#page-body` for example. If you want to embed the chat on your homepage, place the following HTML in the homepage message.
```html
<div id="FAM-embed-box"></div>
```

Then set the value of embed like so..
```javascript
embed : '#FAM-embed-box'
```
You'll want to change the placement of the script to **in the homepage** if you're using this method.