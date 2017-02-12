Specifically for Polymer

boardgame/server contains the vast majority of logic for rendering the entire app--every view within the app, including home page, admin pages, etc. (Really? That seems crazy!)

No information is "burned in"--the top-level app figures out what views to render and how to configure it and get information based on the URL and client-side cookies.

The vast majority of views and elements are just in the normal place in boardgame/server/webapp. They are served statically out of /static/*, with the root being either boardgame/server/webapp/build/bundled or boardgame/server/webapp/src depending on if it's a debug build or not.

static/game/* punches through to the other folder, hosted in nameofgame/webapp/* . The components in this folder all have a double-upward import path for other imports that are not elements in that folder. So instead of "../../other-component/other-component.html", they import "../../../other-component/other-component.html". If they want to import other views specific to this game, they only need the normal import. 


```
mygame
  | - moves.go
  | - webapp
        | - bower_components (all components anyone relies on)
        | - src
              | - main-game-view
              | - game-sub-view
              | - ...
        | - server-src (symlink to boardgame/server/webapp/src)
              | - boardgame-app
              | - boardgame-homepage
              | - boardgame-game-view
              | - ...
        | - build
              | - bundled
              | - unbundled
        | - polymer.json
        | - index.html


```

When you create a new boardgame, you:

1. Create mygame directory in the  proper place in $GOPATH
1. Create your moves.go, etc
1. Create mygame/server
1. Create mygame/server/main.go, which is just one line
1. Create mygame/server/webapp/
1. Create mygame/server/webapp/game-src, which is where you will create all of your game-views
1. Copy mygame/server/webapp/polymer.json from boardgame/server/webapp/polymer.json . All of the paths were relative, so it doesn't require any modification.
1. Copy mygame/server/webapp/bower.json from boardgame/server/webapp/bower.json . This file is, at that moment, fully sufficient. As you add more bower dependencies, you'll obviously modify the copy.
1. Copy mygame/server/webapp/index.html from boardgame/server/webapp/index.html. It shouldn't need any modification.
1. Create a symlink from mygame/server/webapp/src to boardgame/server/webapp/src
1. _Do whatever command you do to fetch the dependencies for bower given bower.json_

Now you can just do `polymer build` from here.

Server is given the path to the mygame/webapp directory. If it's in release mode, it will serve everything simply from bundled/. If it's not, it will serve things from /webapp.

In boardgame/server/webapp, we have a full app that works (just doesn't do very much, with a stub game-view).

