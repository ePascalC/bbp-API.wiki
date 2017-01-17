# Overview
The following routes will be created:
* /bbp-api/forums
* /bbp-api/forums/_id_
* /bbp-api/topics
* /bbp-api/topics/_id_
* /bbp-api/topics/_id_/replies
* /bbp-api/replies
* /bbp-api/replies/_id_
* /bbp-api/tags
* /bbp-api/tags/_topic-tag_
* /bbp-api/users
* /bbp-api/users/_user_/topics

# Details:

## /bbp-api/forums
[{  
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
},{  
"id": 1111,  
...  
}]  

## /bbp-api/forums/999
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
