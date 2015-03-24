A. What did I accomplish yesterday?

B. What will I do today?

C. What obstacles are impeding my progress?

--------------------------------------------------------------------------------------------------------------------
##Tue 24 March 2015:
###Julie Johnson:

A.yesterday I worked on getting the modal feature for adding a new bucket list item.

B. Today I plan on finishing the modal feature as well as doing all the styling. I am also going to finish the crud for the user/add new items function. We also have to fill out our form and get ready for friday's presentation.

C. TIME. 

###Malachi Gray:

A. Yesterday, I was able to come up with an interim solution for displaying user items completed.  In addition, I added some real data for the site.

B.  Today I plan to deploy to Heroku and do some code cleanup.  In addition, I plan to work with Julie to get AWS S3 uploads connected to the bucket list item upload.

C. working thru cleaning up the project will be a major hurdle but no real impediments noted.


##Mon 23 March 2015:

###Julie Johnson:

A. Yesterday I finished making the site responsive as well as some light styling using sass/css. 

B. Today I plan on getting the crud working for the user to add new bucket items.

C. time is my biggest obstacle at this point. 

###Malachi Gray:

A. Yesterday I finished working on the remove items from the users bucket list.  In addition, I spent a majority of the day trying to figure out how to display completed bucket list items.

B. Today I plan to figure out a solution to bucket list items completed.

C.  time is the biggest impediment.

--------------------------------------------------------------------------------------------------------------------

##Sun 22 March 2015:

###Julie Johnson:

A. yesterday I was able to get the google maps marker to show up on each page working with the backend data. I also spent most of the night trying to get the completed items to render and also the delete function.

B. Today I plan on making the site responsive and do some styling. 

C. my obstacles were figuring out how to get the delete function to work and also the completed items.

###Malachi Gray:

A. Yesterday I was able to finish the CRUD for the user comments against bucket list items.  I would like to figure out how to add the user name immediately when the add button is selected; however, the comment is immediately added.

B. Today I plan to work on items contained in the 'To Finish 21 March 2015' wiki.  I plan to focus on the method to remove items from the users bucket list and fixing the mark item complete which currently only looks in the first object of the array but should look through all objects.

C.  As of today, figuring out how to correctly iterate over the completed items is my main obstacle.  Otherwise, integration is starting to click and things are progressing at an accelerated pace.

--------------------------------------------------------------------------------------------------------------------

##Sat 21 March 2015:

###Julie Johnson:

A. yesterday I worked on getting the google maps to render on the page.

B. Today I plan on working on angular google maps and getting that to display a coordinate for the address of each bucket list item. 

C. integration, but Malachi has really stepped up and has found ways around our issues with that.

###Malachi Gray:

A. Yesterday I was able to clean up all the error messages in the JS console except one from AWS S3 (I will try to root cause after MVP).  In addition, I set up the relationships needed to set an item as completed as well as integrated the select complete on the angular side.  Still need to fix the issue where you click complete but have to refresh to see completed.

B. Today I plan to work on finishing the CRUD for the comments on the angular side.

C.  Integration continues to be a stumbling block; however, I am starting to see trends and am able to work my way through many of the issues.

--------------------------------------------------------------------------------------------------------------------

##Fri 20 March 2015:

###Julie Johnson:

A. 

B. 

C. 

###Malachi Gray:

A. Yesterday I completed the save function for a user to add a new item to their bucket list form the bucket list items index page.  I also fixed the params on the server side to correctly serve and receive json for comments.

B. Today I plan to finishing cleaning up the server error messages.  I also plan to build the relationships for the bucket list item completed.  I hope to work on the angular front end as well to save/show completed items when clicked.  

C. The main impediment continues to be integration.  

--------------------------------------------------------------------------------------------------------------------

##Thur 19 March 2015:

###Julie Johnson:

A. yesterday I finished up writing the angular code for comments. made a separate app for testing.

B. Today I plan on integrating in the comments. I also want to start working on setting up the crud for the comments.

C. integration is still an issue. 

###Malachi Gray:

A. Yesterday I finished the integration/server persist for user add bucket list item function from the bucket list items detail page.  I also worked on the save for users bucket list items from the bucket list items index page.

B. I plan to complete the save function for a users new bucket list item from the bucket list index page.  I also plan to do work on cleaning up the rails controllers.  I also plan on figuring out how to restrict image upload size from the rails server.

C. Integration continues to be the biggest impediment.  Understanding how the server expects data to be sent from the server continues to be a struggle.

--------------------------------------------------------------------------------------------------------------------

##Wed 18 March 2015:

###Julie Johnson:

A. yesterday I worked on getting the the angular set up for users to add list item to their bucket(basket).

B.  Today I plan on working on comments feature of the detail bucket list.

C.  integration still continues to be an issue. 

###Malachi Gray:

A. Yesterday I worked on having client side data correctly post to the server for users to add bucket list items to their bucket list.

B. Today I plan to work on finishing the users ability to add bucket list items to their bucket and have that data persist on the server.

C. Integration between rails and angular continues to be the main impediment.  After figuring out how to have the data persist, things should start working better.

-------------------------------------------------------------------------------------------------------------------

##Tue 17 March 2015:

###Julie Johnson:

A. 

B.  

C.  

###Malachi Gray:

A. Yesterday, I worked on verifying the json data was being correctly rendered to the server.

B. Today I plan to work on incorporating authorizations throughout the project.

C. Server and angular integration continue to cause impediments.

-------------------------------------------------------------------------------------------------------------------

##Mon 16 March 2015:

###Julie Johnson:

A. Yesterday I watch tutorials on api maps and tried to get that into our app. I also did research on Bourbon to see if thats something we could incorporate into our app. 

B. Today I plan on styling the app and helping Malachi integrate the rest of our app. 

C. Time. 

###Malachi Gray:

A. Yesterday I was able to successfully integrate pieces of Julie's angular app into the rails project.  I finally have data rendering on the interests page including interest titles and images.  In addition, I spent some time reviewing geocoding for Google maps API.

B. Today I plan to continue integrating the angular app into rails.  I am working on turning on the endpoints for all data to render.  If possible, I will attempt to tie in authorization tokens.

C. Again, working thru the integration has been the biggest impediment to progress.  Having data rendering on the page hopefully will be the catalyst needed to continue pushing towards full integration.

-------------------------------------------------------------------------------------------------------------------
##Sun 15 March 2015:

###Julie Johnson:

A. yesterday I finished the separate angular app I had been working on.  

B. Today I plan on putting more functionality into the app along with styling. I added keywords for the data to be pass through. I plan on doing research/tutorials on Bourbon and researching google maps api. 

C. Integration. 

###Malachi Gray:

A. Yesterday I accomplished the following: I added the street address to the bucket_list_item model. I deployed the project to Heroku and worked on an issue with the mysql dev/test database vs. postgresql development db.  PG does not like that mysql changes booleans to a 1 / 0.  I did some reading/practice on implementation of Google Maps JavaScript API v3.  I spent some time reviewing how to best incorporate the filter for user selection of interests and then showing items on the next page.  I also found Google Places API and believe that could be a great source of information for the project.  I will come back to Google Places API in the near future.

B. Today I will continue to review the Google Maps JS API.  I will work on integrating the client side module Julie created.

C. The integration of the 2 modules still continues to be the biggest impediment to our progress.  We lost a considerable amount of time due to beginning the project inside rails and not foreseeing the effort required to complete the integration.

-------------------------------------------------------------------------------------------------------------------
##Sat 14 March 2015:

###Julie Johnson:

A. Yesterday I worked on my separate angular app getting all the views/modules/routing working.

B. Today I plan on finishing up my separate angular app. Me and Malachi will hopefully be able to integrate the two this weekend. 

C. Integration. 

###Malachi Gray:

A. Yesterday I worked on the following: I added join tables for user_bucket_list_item and user_interest.  Verified they were set up correctly. I spent some time reviewing the google maps API.  I created rake tasks to seed random data for testing purposes.   

B. Today, I plan to work on implementation of filters for when a user selects an interest, the controller will return bucket list items that correspond to only those interests.  I plan to verify page loads correctly on heroku.  In addition I plan to do some more reading on google maps as well as make an update to the bucket list item table with adding the street address.

C. We continue to struggle with integration of rails with angular.  Our hope is there will be an angular module today to integrate within the rails structure.  From there, the CSS and other items should not be much of an issue.

-------------------------------------------------------------------------------------------------------------------
##Fri 13 March 2015:

###Julie Johnson:

A.Yesterday I worked on setting up angular views/routing. Worked with Malachi on figuring out rails asset pipeline. 

B.Today I plan on researching more on integrating angular with rails. Also look further into how partials work with angular. I made a separate App to work with angular. 

C.Main issues have been integration. 

###Malachi Gray:

A. Yesterday I set up models and controllers with testing for the bucket list items and interests.  In addition, I set up the paperclip image and AWS S3 uploads for image uploads.  In addition, I worked with Julie in figuring out rails pipeline issues in order to correctly display the angular files correctly.

B. Today I plan to create the join tables required for the application.  In addition, I plan to begin reading up on google maps api integration.  Hopefully this afternoon, I will be able to further integrate the angular module with the rails app.

C. Currently, the main obstacles I am running into are figuring out the integration of the rails application with angular.  Julie and I have decided to separate the two applications for the sake of working on design.  This weekend we plan to continue working on integration after a good piece of the design has been completed.

-------------------------------------------------------------------------------------------------------------------

##Thur 12 March 2015:

###Julie Johnson:
A. Yesterday I began setting up the Angular js files with the rails application. I also did research on how to get routes to render into the devise views.

B. Today I plan on finishing up features. Also getting some basic styles laid out. Hopefully we will also get data passed. 

C. Last night my challenge was getting the rails server up, but I will get help with that today.   

###Malachi Gray:

A. Yesterday I continued work on integration of Rails Devise authentication with Angular JS.  I worked thru the gem guide on: 'https://github.com/cloudspace/angular_devise'.  As of right now, I believe I have come up with a method to utilize the authentication by going to the static sign in/registration pages.  In addition, I began the rails application with Angular, Angular Route, Underscore and Foundation included.  

B. Today I will work through the planning of how the database tables will interact with each other.  I then plan to set up the models and controllers with testing for both.

C. I continue to be impeded by the inability to fully understand the interaction with Rails Devise and Angular JS.  I believe I have come up with an interim solution (see A).

-------------------------------------------------------------------------------------------------------------------

##Wed 11 March 2015:

###Malachi Gray:

A. Yesterday I worked on figuring out how to integrate Rails Devise authentication with Angular JS by reading through multiple tutorials.  I worked with Julie on creating the project requirements documents.

B. Today I plan on continuing my work on Rails Devise authentications with Angular JS.  I will work thru the: "https://github.com/cloudspace/angular_devise".  In addition, I intend on starting the Rails app with Angular dependencies.

C. Not fully understanding the interactions between Angular JS and Rails Devise is the biggest impedance to my progress.