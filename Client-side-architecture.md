Specifically for Polymer

boardgame/server contains the vast majority of logic for rendering the entire app--every view within the app, including home page, admin pages, etc. (Really? That seems crazy!)

No information is "burned in"--the top-level app figures out what views to render and how to configure it and get information based on the URL and client-side cookies.

The vast majority of views and elements are just in the normal place in boardgame/server/webapp. They are served statically out of /static/*, with the root being either boardgame/server/webapp/build/bundled or boardgame/server/webapp/src depending on if it's a debug build or not.

static/game/* punches through to the other folder, hosted in nameofgame/webapp/* . The components in this folder all have a double-upward import path for other imports that are not elements in that folder. So instead of "../../other-component/other-component.html", they import "../../../other-component/other-component.html". If they want to import other views specific to this game, they only need the normal import. 

_Where is the polymer.json held?_


