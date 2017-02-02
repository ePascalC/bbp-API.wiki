# Overview
The following routes will be created:
* /bbp-api/forums
* /bbp-api/forums/_id_
* /bbp-api/topics
* /bbp-api/topics/_id_
* /bbp-api/replies
* /bbp-api/replies/_id_
* /bbp-api/topic-tags
* /bbp-api/topic-tags/_topic-tag-name_
* /bbp-api/users
* /bbp-api/users/_user_/topics
* /bbp-api/stats

# Details:

## /bbp-api/forums/999
For now:
{  
"id":999,  
"title":"Beer",  
"parent":888,  
"topic_count":"6",  
"reply_count":"14",  
"permalink":"http:\/\/example.com\/forums\/forum\/drinks\/beer\/",  
"content":"",  
"type":"forum",  
"topics":[{"id":6045,"title":"Test mention 1","reply_count":"7","permalink":"http:\/\/example.com\/forums\/topic\/bbpress-help\/"},{"id":5408,"title":"test post 1","reply_count":"1","permalink":"http:\/\/example.com\/forums\/topic\/test-post-1-6\/"}]  
}

Standard from post would be:
{  
"id":999,  
"date":"2015-10-20T18:21:16",  
"date_gmt":"2015-10-20T16:21:16",  
"guid":{"rendered":"http:\/\/example.com\/?post_type=forum&#038;p=999"},  
"modified":"2015-10-20T18:21:16",  
"modified_gmt":"2015-10-20T16:21:16",  
"slug":"beer",  
"link":"http:\/\/example.com\/forums\/forum\/drinks\/beer\/",  
"title":{"rendered":"Beer"},  
"content":{"rendered":"","protected":false},  
"featured_media":0,  
"parent":888,  
"_links":{"self":[{"href":"http:\/\/example.com\/bbp-api\/v1\/forum\/999"}]}  
}  
