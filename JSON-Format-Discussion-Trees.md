## Schema result object
	{
	  "result" : [ TWEET ],
	  "start" : String (start timestamp),
	  "end" : String (end timestamp)
	}
### Schema TWEET
	{
	    "author_id" : String,
	    "author_screen_name" : String,
	    "tweet_id" : String,
	    "text" : String,
	    "in_reply_to" : String,
	    "observed" : Boolean,
	    "retweet" : Boolean,
	    "replies" : [ TWEET ],
	    "timestamp" : String
  	}
