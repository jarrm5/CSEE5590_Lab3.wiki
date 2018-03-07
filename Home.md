# Youtube App

The Youtube App is a small application using JQuery/Javascript and the Youtube API.  A user can simply search for a video and the results will be displayed beneath.  This application initializes the Youtube client then uses JQuery to submit the request using the loaded client.  The response results are loaded into a custom HTML block and you are able to watch the video from this application.

You will need to run the app on a local webserver like Apache or Tomcat in order the youtube API to work.  Once localhost is fired up you can enter the path to the project from your computer.

# Twitter App

The Twitter App uses the Twitter API and node.js to display a tree of Twitter friends for a single Twitter Handle.  Twitter users are obtained by node.js's Twit package and using the friends/list endpoint.  The tree display is written in d3.js, which reads a JSON file of all of the collected twitter users.  The JSON file of all the Twitter users is generated using node.js's fs package.

To the run the app you first need to run an 'npm start' from the cmd line to get the latest data from Twitter.  This needs to be done in order to generate the JSON file that the tree display will read from.  Then, just as with the youtube App, run it on a local web server.
