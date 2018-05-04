# 概要  
shiorichanstorageのmessaging-api-push-queueにRequest BodyのJson文字列を追加するとプッシュ通知される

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
    
	log.Info( "Start" );

	string accessToken = "y4JLOYuiL2LHi2ruLwpdexW/4YFLMucYJfZ9RZa0UloOjh8wJT8vgisfypNPa1KDiilFEPbYFGA+W0QMH2jJg/3UeOPThUr64G+sQA4HOjw2OusXrSSyfmyFdMjU4zPH5uKr/GtyR1XRroiCPJ9/tQdB04t89/1O/w1cDnyilFU=";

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
				"https://api.line.me/v2/bot/message/push" , 
				content 
			).ConfigureAwait( false );
		
		string result = await response?.Content.ReadAsStringAsync();
		log.Info( "Result is : " + result );
		response.Dispose();
		client.Dispose();

	}
	catch( ArgumentNullException ex ) {
		log.Error( "Argument Null Exception : " + ex.Message );
		client.Dispose();
	}
	catch( HttpRequestException ex ) {
		log.Error( "Http Request Exception : " + ex.Message );
		client.Dispose();
	}
	catch( Exception ex ) {
		log.Error( "Unexpected Exception : " + ex.Message );
		client.Dispose();
	}

	log.Info( "End" );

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
      "queueName": "messaging-api-push-queue",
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