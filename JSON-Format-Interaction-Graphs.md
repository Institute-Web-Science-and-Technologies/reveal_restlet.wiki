## Schema result object
	{
	  "result" : INTERACTIONMAP
	  "start" : String (start timestamp),
	  "end" : String (end timestamp)
	}

### Schema INTERACTIONMAP
	{
	  String (authorId) :    {
	      			   "retweeted" : [ String (authorIds) ],
	      			   "mentioned" : [ String (authorIds) ],
	      			   "replied_to" : [ String (authorIds) ]
			          } 
	}