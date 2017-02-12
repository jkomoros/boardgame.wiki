Specifically for Polymer

boardgame/server contains the vast majority of logic for rendering the entire app--every view within the app, including home page, admin pages, etc. (Really? That seems crazy!)

No information is "burned in"--the top-level app figures out what views to render and how to configure it and get information based on the URL and client-side cookies.

