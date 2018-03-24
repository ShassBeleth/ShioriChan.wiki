# 概要  
shiorichanstorageのmessaging-api-reply-queueにRequest BodyのJson文字列を追加するとリプライが通知される

# run.csx  
``` csharp
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;

public static async Task Run(
    string requestBody ,
    TraceWriter log
){
    
	log.Info( "Messaging Api Reply Enqueue Trigger Function Start" );

	string accessToken = "ここにチャンネルアクセストークン";

	StringContent content = new StringContent( requestBody );
	content.Headers.ContentType = new MediaTypeHeaderValue( "application/json" );

	HttpClient client = new HttpClient();
	client.DefaultRequestHeaders.Accept.Add( 
		new MediaTypeWithQualityHeaderValue( "application/json" ) 
	);
	client.DefaultRequestHeaders.Add( 
		"Authorization" ,
		"Bearer " + accessToken
	);

	try {

		HttpResponseMessage response = 
			await client.PostAsync( 
				"https://api.line.me/v2/bot/message/reply" , 
				content 
			).ConfigureAwait( false );
		
		string result = await response?.Content.ReadAsStringAsync();
		log.Info( "Messaging Api Reply Enqueue Trigger Function Result is : " + result );
		response.Dispose();
		client.Dispose();

	}
	catch( ArgumentNullException ex ) {
		log.Error( "Messaging Api Reply Enqueue Trigger Function is Argument Null Exception : " + ex.Message );
		client.Dispose();
	}
	catch( HttpRequestException ex ) {
		log.Error( "Messaging Api Reply Enqueue Trigger Function is Http Request Exception : " + ex.Message );
		client.Dispose();
	}
	catch( Exception ex ) {
		log.Error( "Messaging Api Reply Enqueue Trigger Function is Unexpected Exception : " + ex.Message );
		client.Dispose();
	}

	log.Info( "Messaging Api Reply Enqueue Trigger Function End" );

}
```

# function.json
``` json
{
  "bindings": [
    {
      "name": "requestBody",
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "messaging-api-reply-queue",
      "connection": "shiorichanstorage_STORAGE"
    }
  ],
  "disabled": false
}
```

# テストコード
```
{
    "to": "userIdまたはgroupIdまたはroomId",
    "messages":[
        {
            "type":"text",
            "text":"push test"
        }
    ]
}
```