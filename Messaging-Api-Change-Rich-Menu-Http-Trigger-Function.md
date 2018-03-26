# 概要  
全リッチメニューを更新する  

# run.csx  
``` csharp
using System.Net;
using Newtonsoft.Json.Linq;

public static async Task<HttpResponseMessage> Run(
    HttpRequestMessage request , 
    TraceWriter log
){

    log.Info( "Messaging Api Change Rich Menu Http Trigger Start" );




    log.Info( "Messaging Api Change Rich Menu Http Trigger End" );
    return request.CreateResponse( HttpStatusCode.OK , "" );


}
```

# function.json
``` json
{
  "bindings": [
    {
      "authLevel": "anonymous",
      "name": "request",
      "type": "httpTrigger",
      "direction": "in",
      "methods": [
        "get"
      ]
    },
    {
      "name": "$return",
      "type": "http",
      "direction": "out"
    }
  ],
  "disabled": false
}
```

# project.json
```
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

# テストコード
```
{}
```