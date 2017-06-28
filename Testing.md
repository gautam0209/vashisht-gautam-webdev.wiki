18-June-2017
------------
As of now,  I am done with basic model structure for movie home page. In which user can login and write a review for movie which will get stored at Mongo DB. User can search for any movie by name and see its details. It's still in progress and I will update the Testing details as it will be done.

26-June-2017
------------

There are two data objects -
1. Movie
2. Review

-> Movie will have multiple reviews, from the api and from the users stored in mongo database
-> User can post the multiple reviews on multiple movies.


There are two roles for User--

1. Fan
2. Expert

 1. Fan role have the following functionalities -
 -> Fan can search the movie and find its details.
 -> Fan can read and post the reviews. 
 -> Fan can follow the expert.
 -> Fan can like the movie
 -> Fan can add the movie to watchlist
 -> Fan can unlike and remove the movie from watchlist
 -> Fan can see its all reviews and can edit and delete the reviews.
 -> Fan can see all the posted reviews of the expert whom it will be following.

 2. Expert have following functionalities-
 -> Expert has to raise the request for expert role to admin.
 -> Expert have all the functionalities of user except that it can't follow any one.
 -> Expert reviews will come at the top.
 -> Expert reviews will be marked with *.
 -> Expert can be followed by fans.
 
 3. Use cases of Admin -
 -> Admin will be there to do all the CRUD operation on user details.
 -> Admin will be able to delete the review of all the users.
 
 
 Testing
 
 Use cases of Fan - 
 
 1. To post the review
 
 Steps -
 
 1. Go to Home Page
 2. Click the login page
 3. Enter your username or password, or you can sign up.
 4. Now search any movie, and click on the movie name from the result displayed.
 5. Now click on 'read and post reviews'.
 6. Click on post review, it will open the text area.
 7. Write the review and submit it.
 8. It will be displayed with other reviews.
 
 2. To update or delete the review
 
 Steps -

 1. Go to Home Page
 2. Click the login page
 3. Enter your username or password, or you can sign up.
 4. Now click on My review section from header.
 5. Now you can update or delete your review from the page displayed.
 6. You can update by clicking on pencil or delete by clicking on 'x'.
 
 
 3. To follow the expert - 
 
 Steps -
 
 1. First expert will need to be created and post the review as mentioned in expert use case section.
 2. Now fan will login and click on the same movie on which expert has posted the review.
 3. Expert review will have empty golden star, fan will click on it and will display fill golden star. 
 4. Fan will go the following tab from header and can see the list of reviews of the expert whom it has followed.
 
 4. To like the movie

	Steps -
 1. Fan will login and will click on movie.
 2. On movie detail page, fan can click on heart to like the movie.
 3. Fan can click on eye to add the movie to it watch list.
 4. Now click on the MyMovies tab from header and movie list will get displayed on it.
	
5. To search the movie or to view the most popular or currently running or upcoming movies.

Steps -
 1. On home page user can see the list of  most popular and currently running and upcoming movies.
 2. USer can also search the movie from search bar.
 3. By clicking on movie name, user can see the details of movie.



Use cases of Expert -

 1. In sign up page, user has to raise the request for expert and will continue as fan till the admin will approve its request.
 2. Expert can post the reviews and it will get displayed with start on the top of fan reviews.
 3. Expert can do all the fan roles except that it can't follow any one.


28th June 2017
--------------

--> Project and home page are running on heroku.

Users created - 
1. alice/alice -> Alice is expert. He has posted review on The Mummy movie. bob is following alice.
2. bob/bob -> Bob is fan. He has also posted one review on movie Interstallar movie. He is following alice.
3. charlie/charlie -> Charlie is also expert. He has posted review on The Mummy movie. No one is following him.
4. gautam.vash0209/default -> this user is fan and created using Goggle Auth login. Default password for user is 'default'.

There are few movies in their MyMovies section as watchList and Favorites.
There is no movie in charlie and gautam.vash0209 favorites and watch list. You can add that.