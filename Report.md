
### The Reddit Project
##### Eli Anderson, Jerry Ye, Stacey Hongsyvilay-Thayer

---

Our group decided to venture into a realm that none of us had been before. We have worked at creating a ‘clone’ of the popular social media / forum site Reddit. Reddit is a place for people to create and join communities, called subreddits, and form an ecosystem based off of voting and commenting. Reddit gives its power to the people – where they can create their own subreddits and determine their privacy, and they can share and discover interests.

Reddit has been developed over more than a decade, fine-tuned by a large team of full-time professionals. We did not expect to create an app with a feature-set as large as Reddit, but rather we wanted to create the basic functionality of the app which could be added on to in the future. Specifically, we sought to include the following features:

* User-generated subreddits
* User-generated posts to any subreddit
* User-generated comments on any post
* Dynamic feed-style interface based on which subreddits the user has subscribed to
* App is usable without an account, but some features are locked

Our backend is hosted through Google Firebase, with a Firestore database. We have two main collections that make up our data: users and subreddits. The users collection includes a document for each registered account. Inside these documents is an array of subscriptions, and a collection of votes. The subreddits collection includes a document for each created subreddit. These documents have some general data about the subreddit and a collection of posts. Due to the nature of this data, we did not need to pre-load anything. However, for testing purposes we have created a couple subreddits and several posts to display the functionality of the app.
	
We ran into challenges with time management and too large of a scope. We were not able to implement comments like we had planned and wished. However, we decided to cut this feature from the requirements once we realized that we would not have enough time to implement it – this gave us enough time to finish the rest of the requirements list.
	
If the project were to be continued, we would like to add the following features:
* Comments
* Track number of times each post is viewed
* Customizable subreddits
* Image uploads
* Private subreddits
* Subreddit moderators
* Deletable posts