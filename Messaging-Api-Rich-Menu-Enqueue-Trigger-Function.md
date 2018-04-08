# 概要  
shiorichanstorageのmessaging-api-rich-menu-queueにuserIdとmenuIdのJson文字列を追加するとリプライが通知される

# run.csx  
``` csharp
using System.Net;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
using Newtonsoft.Json.Linq;

public static async Task Run(
    string item ,
    TraceWriter log
){
 
    log.Info( "Messaging Api Rich Menu Enqueue Trigger Function Start" );

    // userIdとmenuIdを取得
    string userId = null;
    string menuName = null;
    {
        log.Info( "item is " + item );
        JObject parameter = JObject.Parse( item );
        userId = (string)parameter[ "userId" ];
        menuName = (string)parameter[ "menuName" ];
        log.Info( "user id is " + userId );
        log.Info( "menu name is " + menuName );
    }

    // チャンネルアクセストークン
    string accessToken = "xxxxxxxxxxxxx";

    // 指定のユーザに紐づいているRichMenuIdを取得する
    string alreadyAssociatedId = null;
    {

        string url = "https://api.line.me/v2/bot/user/" + userId + "/richmenu";

        HttpClient client = new HttpClient();
        client.DefaultRequestHeaders.Add( 
            "Authorization" ,
            "Bearer " + accessToken
        );

        try {

            HttpResponseMessage response = 
                await client.GetAsync( url )
                    .ConfigureAwait( false );
            
            string resultAsString = await response?.Content.ReadAsStringAsync();
            JObject menu = JObject.Parse( resultAsString );
            log.Info( "Get Rich Menu Id Result is " + menu.ToString() );
            alreadyAssociatedId = (string)menu[ "richMenuId" ];
            response.Dispose();
            client.Dispose();

        }
        catch( ArgumentNullException ex ) {
            log.Error( "Get Rich Menu Id is Argument Null Exception : " + ex.Message );
            client.Dispose();
        }
        catch( HttpRequestException ex ) {
            log.Error( "Get Rich Menu Id is Http Request Exception : " + ex.Message );
            client.Dispose();
        }
        catch( Exception ex ) {
            log.Error( "Get Rich Menu Id is Unexpected Exception : " + ex.Message );
            client.Dispose();
        }

    }
    
    // アップロードされたリッチメニュー一覧を取得する
    JObject richMenus = new JObject();
    {

        string url = "https://api.line.me/v2/bot/richmenu/list";

        HttpClient client = new HttpClient();
        client.DefaultRequestHeaders.Add( 
            "Authorization" ,
            "Bearer " + accessToken
        );

        try {

            HttpResponseMessage response = 
                await client.GetAsync( url )
                    .ConfigureAwait( false );
            
            string resultAsString = await response?.Content.ReadAsStringAsync();
            richMenus = JObject.Parse( resultAsString );
            log.Info( "Get Rich Menus Result is " + richMenus.ToString() );
            response.Dispose();
            client.Dispose();

        }
        catch( ArgumentNullException ex ) {
            log.Error( "Get Rich Menus is Argument Null Exception : " + ex.Message );
            client.Dispose();
        }
        catch( HttpRequestException ex ) {
            log.Error( "Get Rich Menus is Http Request Exception : " + ex.Message );
            client.Dispose();
        }
        catch( Exception ex ) {
            log.Error( "Get Rich Menus is Unexpected Exception : " + ex.Message );
            client.Dispose();
        }

    }

    // リッチメニューの一覧からIDのみを抽出
    string richMenuId = null;
    {
        foreach( JObject richMenu in (JArray)richMenus[ "richmenus" ] ){
            if( menuName.Equals( (string)richMenu[ "name" ] ) )
                richMenuId = (string)richMenu[ "richMenuId" ];
        }
        log.Info( "rich menu id is " + richMenuId );
    }

    // 指定のメニューを指定のユーザに紐づけ直す
    {

        string url = "https://api.line.me/v2/bot/user/" + userId + "/richmenu/" + richMenuId;

        HttpClient client = new HttpClient();
        client.DefaultRequestHeaders.Add( 
            "Authorization" ,
            "Bearer " + accessToken
        );

        try {

            HttpResponseMessage response = 
                await client.PostAsync( url , null )
                    .ConfigureAwait( false );
            
            string resultAsString = await response?.Content.ReadAsStringAsync();
            JObject result = JObject.Parse( resultAsString );
            log.Info( "Link User And Rich Menus is " + result.ToString() );
            response.Dispose();
            client.Dispose();

        }
        catch( ArgumentNullException ex ) {
            log.Error( "Link User And Rich Menu is Argument Null Exception : " + ex.Message );
            client.Dispose();
        }
        catch( HttpRequestException ex ) {
            log.Error( "Link User And Rich Menu is Http Request Exception : " + ex.Message );
            client.Dispose();
        }
        catch( Exception ex ) {
            log.Error( "Link User And Rich Menu is Unexpected Exception : " + ex.Message );
            client.Dispose();
        }

    }

    log.Info( "Messaging Api Rich Menu Enqueue Trigger Function End" );

}
```

# function.json
```
{
  "bindings": [
    {
      "name": "item",
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "messaging-api-rich-menu-queue",
      "connection": "shiorichanstorage_STORAGE"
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
{
    "userId": "xxxxxx",
    "menuId": "xxxxxx"
}
```