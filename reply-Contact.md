# 概要  
連絡先を表示する

# run.csx  
``` csharp
using System;
using Newtonsoft.Json.Linq;

public static void Run(
    string replyToken ,
    ICollector<string> replyQueue ,
    TraceWriter log
){

    log.Info( "Reply Contact Start" );

    JObject requestBody = new JObject();
    requestBody[ "replyToken" ] = replyToken;

    JArray messages = new JArray();

    JObject message = new JObject();
    message[ "type" ] = "text";
    message[ "text" ] = 
        "幹事の人や旅館の連絡先はこちら♪\n" +
        "＝幹事＝\n"+
        "080-1622-1323\n"+
        "080-1622-1323\n"+
        "＝旅館＝\n"+
        "080-1622-1323"; 

    messages.Add( message );

    requestBody[ "messages" ] = messages;

    log.Info( "Reply Queue Item is : " + requestBody.ToString() );
    replyQueue.Add( requestBody.ToString() );

    log.Info( "Reply Contact End" );

}

```

# function.json
``` json
{
  "bindings": [
    {
      "name": "replyToken",
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "reply-contact-queue",
      "connection": "shiorichanstorage_STORAGE"
    },
    {
      "type": "queue",
      "name": "replyQueue",
      "queueName": "messaging-api-reply-queue",
      "connection": "shiorichanstorage_STORAGE",
      "direction": "out"
    }
  ],
  "disabled": false
}
```

# project.json
``` json
{
 "frameworks": {
   "net46":{
     "dependencies": {
       "Newtonsoft.Json": "11.0.1"
     }
   }
 }
}
```
