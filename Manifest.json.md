1. Web App Manifest - just one file which makes your web app installable 
2. Icon on home screen will help to open the mobile web app just like the native web apps. 

### Why - icon on the home page?
* Because a PWA is a web app, users will have to type the URL in the browser, or have to manage the bookmark.
* Drive user engagement

### Adding Manifest json file - include manifes.json to every page in your multi-page application. In case of SPA we add it only in index.html page :)

1. Add it in the root folder where index.html is present
2. Inside manifest.json - it will start with curly braces { }
3. To include manifest.json - in index.html - in the head section - add a new link

`<link rel="manifest" href="/manifes.json">`

### What can we add inside manifest.json file . We can add properties like  - https://developer.mozilla.org/en-US/docs/Web/Manifest/display 
`{`

`"name": "Name to our PWA", - long name of app (eg on splashscreen)`

`"short_name" : "Short PWA",  - short name of the app (below icon)`

`"start_url" : "/index.html",  - Which page to load on startup`

`"scope":".",  - which pages are included in PWA experience. dot (.) means all pages`

`"display" : "standalone/fullscree/minmal-ui/browser",  - should it look like standalone app (hide browser url)`

`"background_color":"#fff", - background whilst loading and on Splashscreen`

`"theme_color":"", - on top bar in task switcher`

`"description":"Keep running ",  - Description about your app`

`"dir":"ltr",  - read direction of your app - left to right`

`"lang":"en-US",  - main language of app`

`"orientation":"portrait-primary", - set and enforce default`

`"icons:"[_]",  - configure icons on homepage and other place`

`"related_applications":"[]",  if there is native app that are installable`

`}`

