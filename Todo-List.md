Below is a list of features, fixes, and ideas that need reviewing, implementing, or fixing.

## Implement

#### Navigation
- [x] add drop down nav menu for various options such as...
  - [x] a Home button for going back to first history entry
  - [x] a Log in button for logging in
  - [x] a Profile button for viewing the user profile and logging out
  - [x] a Search button for opening up a search page
  - [x] a Settings button for configuring personal settings
    - [ ] add disable/enable tabs option
    - [x] add a full screen option
    - [x] add the ability to resize the chat window
    - [x] add theme picker so the user can switch between dark / light
    - [x] ~~add chat bubble color preference~~ This may interfere with readability. Instead we should offer an assortment of "Theme colors" that are only visible on the user-end, similar to Forumactif Edge.
    - [x] add an Admin Only button for configuring the internal options for FAM. We'll most likely want to make a new page for this.
      - [x] include a translation option in this page that loads a user-generated lang object from the Github repo.
  - [x] an About button for viewing info about FAM + Checking for updates on Github
- [x] add tab functionality, so the user can have multiple instances of FAM open.
  - [x] utilize localStorage to remember the user's opened tabs
  - [x] add a config option for opening multiple tabs on startup
  - [ ] add refresh button to tabs, so the user can refresh the focueed tab
  - [ ] add drag and drop functionality for tabs
- [x] add page numbers to forums to load older / newer pages


#### Messaging
- [x] add notification when new messages are posted. We should remove the auto-scroll and instead show an indicator at the top of the chat window, clicking the indicator jumps the user to the newest post.
  - [x] additionally we should consider adding an audio notification for all new messages, regardless of visibility.
- [x] add an online indicator to show which users are currently online in the chat. Perhaps a little circle near the avatar that shows red and green based on the online state.
- [x] make clicking a username in the topics add a mention handle to the textarea. (@"username")
- [x] add message submission in topics
  - [x] add message quoting
  - [x] add message editing
  - [x] add message deletion
  - [x] add ability to moderate messages (check permissions by query selecting the topic modtools)
  - [x] add auto-refresh for new messages
    - [x] add timeout for auto-refresh after period of inactivity
  - [x] add indicator for flood control timeout
  - [x] work on emoticons popup
  - [x] work on attachment popup for images and videos
    - [x] add number on attachment button to indicate the number of attached items
    - [x] add "attach an image"
      - [x] integrate servimg into this option for uploading
    - [x] add "attach a gif" (we can utilize the Giphy API)
    - [x] add "attach a video"
    - [x] add attachment manager so the user can remove attachments
  - [x] add height limit to images in messages
    - [x] we still want people to be able to view the full size, so we need to create a viewer that shows the full image on click.
- [x] add new topic button
  - [x] setup new topic form and sending functionality
  - [x] load the created topic once it's submitted
- [x] add button in chats to view older posts
  - [x] strip out the first post on these versions : phpbb2, invision
- [x] temporarily store the last sent message so it can be resent in the event an error occurs.


#### Customization
- [ ] add option to change position of toggle button and chat window.
- [ ] add "EXCLUDE" option to chat_page, so the user can disable it.
- [x] add functionality for the ignore config options, so the admin can choose to ignore first posts and announcements / stickies.
- [x] add config option for hiding chat to guests
  - [x] additionally adding an option for showing the chat only to staff might be a good idea as well


#### Misc
- [ ] add shortcuts for navigation and messaging. (e.g. bold = ctrl+b, switch tab = ctrl+shift+pg dn/up, etc..)
- [ ] consider finding a decent CDN to deliver Forumactif Messenger CSS. Free is preferred, since this project isn't funded.
- [x] tidy up the emoticons frame by removing the OK button and label.
- [x] hide the sync and update button for non-admins
- [x] add mark all messages read button. We should also add in the view posts since last visit and other search links.. delete cookies as well.
- [x] add tooltips to various icons so people know what they do.
- [x] add new styles for quotes, codeboxes, etc.. in messages.
- [x] add theme color to FAM toolbar on Forumactif Edge
- [x] add icons to topics and forums so it's easier to differentiate the two
  - [x] change icon colors when a new post is available AND the icon if the forum / topic is locked.
- [x] add custom html option to initial tabs for creating custom tabs with html, like a chatbox tab
- [x] add error message if the forums / topics could not be acquired


## Fix / Change
- [ ] check links in initial_tabs and add view=newest to topic links that don't include it.
- [x] fix tab still loading after closing the tab.
- [x] fix embed option so that it only embeds Forumactif Messenger if the specified selector is available.
- [x] fix new tab overlay overlapping the menu and tabs bar.
- [x] fix paste via context menu not enabling send button in chats.
- [x] make chat permission values translatable. We should probably shift the permissions over to an array, and make the config values indexes instead.
- [x] fix pagination border remaining when there are no pages.
- [x] fix actions element jumping out of FAM container when loading a topic.
- [x] fix Forumactif Messenger automatically going fullscreen when the chat is embedded. (the fullscreen setting should only persist on the popup version)
- [x] fix tabs still loading when quickly switching to another. We need to abort the previous request.
- [x] fix ad forums showing. Our main focus is forums, so these two "forum" types should be hidden.
- [x] Change how drop downs disappear. Instead of on mouseleave, let's use onclick of another element.
- [x] fix FAM not initializing when a null selector is passed to the embed config option.
- [x] fix actions bar visible when not in a topic
- [x] fix message listener still active while viewing about page
- [x] fix avatars and usernames so they link to the user profile
- [x] fix similar topics and other non-message elements displaying as anon message
- [x] fix button and input styles on modernbb
- [x] fix Forumactif Messenger not checking for new messages after removing inactivity overlay.
- [x] clean up timestamps to remove unnecessary data, or just make them look nicer.
- [x] fix emoticon drop down scroll bar disappearing (appears to only occur in Opera)
- [x] fix guests being able to post when there's no reply button
  - [x] also fix the message sending for guests so guests can leave messages ; it'll require extra data during submission.
- [x] fix servimg popup being blocked on some forums.
- [x] fix message submission ~~on Firefox.~~ After sending or receiving a message you will be unable to send anymore messages.
  - The problem wasn't related to Firefox, it was caused by a profile pref. : "Display a notification when new replies are written."
- [x] fix bug when posting the below value over AJAX
```
[table class="FAM-attachment"][tr][td][img]http://media3.giphy.com/media/UotLuplZSzKRa/giphy.gif[/img][/td][/tr][tr][td][img]http://media2.giphy.com/media/W8krmZSDxPIfm/giphy.gif[/img][/td][/tr][tr][td][img]http://media1.giphy.com/media/an161HTrtRIGs/giphy.gif[/img][/td][/tr][tr][td][img]http://media4.giphy.com/media/GxN4ics7OlvsA/giphy.gif[/img][/td][/tr][tr][td][img]http://media1.giphy.com/media/wRcVVdX7wzUbK/giphy.gif[/img][/td][/tr][tr][td][img]http://media1.giphy.com/media/5r5J4JD9miis/giphy.gif[/img][/td][/tr][tr][td][img]https://media0.giphy.com/media/aEXP6scfSSwQo/giphy.gif[/img][/td][/tr][tr][td][img]http://media3.giphy.com/media/OmK8lulOMQ9XO/giphy.gif[/img][/td][/tr][tr][td][img]http://media4.giphy.com/media/ExMGjbktr4phe/giphy.gif[/img][/td][/tr][tr][td][img]http://media1.giphy.com/media/W3QKEujo8vztC/giphy.gif[/img][/td][/tr][/table]
```


## Ideas for later development stages
- [ ] add pm support
- [ ] We should consider upgrading the video search to use the [youtube search API](https://developers.google.com/youtube/v3/docs/search/list)
- [ ] turn into app w/[electron](https://electron.atom.io/)
