# 概要  
全リッチメニューを更新する  

# run.csx  
``` csharp
using System.Net;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
using Newtonsoft.Json.Linq;

public static async Task<HttpResponseMessage> Run(
    HttpRequestMessage request , 
    TraceWriter log
){

    log.Info( "Messaging Api Change Rich Menu Http Trigger Start" );

    // チャンネルアクセストークン
    string accessToken = "xxxxx";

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
    List<string> richMenuIds = new List<string>();
    {
        foreach( JObject richMenu in (JArray)richMenus[ "richmenus" ] ){
            richMenuIds.Add( (string)richMenu[ "richMenuId" ] );
        }
        foreach( string richMenuId in richMenuIds ){
            log.Info( "Rich Menu Id is " + richMenuId );
        }
    }

    // 作成されたリッチメニューを全て削除する
    {

        string url = "https://api.line.me/v2/bot/richmenu/";

        foreach( string richMenuId in richMenuIds ){

            HttpClient client = new HttpClient();
            client.DefaultRequestHeaders.Add( 
                "Authorization" ,
                "Bearer " + accessToken
            );

            try {

                HttpResponseMessage response = 
                    await client.DeleteAsync( url + richMenuId )
                        .ConfigureAwait( false );
                
                string resultAsString = await response?.Content.ReadAsStringAsync();
                JObject result = JObject.Parse( resultAsString );
                log.Info( "Delete Rich Menu Result is " + result.ToString() );
                response.Dispose();
                client.Dispose();

            }
            catch( ArgumentNullException ex ) {
                log.Error( "Delete Rich Menu is Argument Null Exception : " + ex.Message );
                client.Dispose();
            }
            catch( HttpRequestException ex ) {
                log.Error( "Delete Rich Menu is Http Request Exception : " + ex.Message );
                client.Dispose();
            }
            catch( Exception ex ) {
                log.Error( "Delete Rich Menu is Unexpected Exception : " + ex.Message );
                client.Dispose();
            }

        }
    }

    // Request Bodyの共通分のみ先に作っておく
    JObject requestBody = new JObject();
    {
        requestBody[ "selected" ] = false;
        requestBody[ "chatBarText" ] = "メニューを開きましょう！";

        JObject size = new JObject();
        size[ "width" ] = 2500;
        size[ "height" ] = 1686;
        requestBody[ "size" ] = size;

    }    

    // リッチメニュー作成URL
    string createRichMenuUrl = "https://api.line.me/v2/bot/richmenu";

    // メインメニューについて
    string mainMenuId = "";
    {

        // リッチメニュー作成
        {

            // Request Body作成
            {

                requestBody[ "name" ] = "Main Menu";

                JArray areas = new JArray();

                JObject firstArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 520;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    firstArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "main-room";
                    action[ "displayText" ] = "部屋について";
                    firstArea[ "action" ] = action;
                }
                areas.Add( firstArea );

                JObject secondArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1325;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    secondArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "main-contact";
                    action[ "displayText" ] = "連絡先について";
                    secondArea[ "action" ] = action;
                }
                areas.Add( secondArea );

                JObject thirdArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 205;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    thirdArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "main-admin";
                    action[ "displayText" ] = "管理について";
                    thirdArea[ "action" ] = action;
                }
                areas.Add( thirdArea );

                JObject fourthArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 950;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    fourthArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "main-schedule";
                    action[ "displayText" ] = "スケジュールについて";
                    fourthArea[ "action" ] = action;
                }
                areas.Add( fourthArea );

                JObject fifthArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1680;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    fifthArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "main-map";
                    action[ "displayText" ] = "地図について";
                    fifthArea[ "action" ] = action;
                }
                areas.Add( fifthArea );

                requestBody[ "areas" ] = areas;

            }

            StringContent content = new StringContent( requestBody.ToString() );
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
                        createRichMenuUrl , 
                        content 
                    ).ConfigureAwait( false );
                
                string resultAsString = await response?.Content.ReadAsStringAsync();
                JObject result = JObject.Parse( resultAsString );
                log.Info( "Create Main Menu Result is " + resultAsString );
                mainMenuId = (string)result[ "richMenuId" ];
                response.Dispose();
                client.Dispose();

            }
            catch( ArgumentNullException ex ) {
                log.Error( "Create Main Menu is Argument Null Exception : " + ex.Message );
                client.Dispose();
            }
            catch( HttpRequestException ex ) {
                log.Error( "Create Main Menu is Http Request Exception : " + ex.Message );
                client.Dispose();
            }
            catch( Exception ex ) {
                log.Error( "Create Main Menu is Unexpected Exception : " + ex.Message );
                client.Dispose();
            }

        }

    }

    // スケジュールメニューについて
    string scheduleMenuId = "";
    {

        // リッチメニュー作成
        {

            // Request Body作成
            {

                requestBody[ "name" ] = "Schedule Menu";

                JArray areas = new JArray();

                JObject firstArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 520;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    firstArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "schedule-overall";
                    action[ "displayText" ] = "全体について";
                    firstArea[ "action" ] = action;
                }
                areas.Add( firstArea );

                JObject secondArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1325;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    secondArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "schedule-gather";
                    action[ "displayText" ] = "集合について";
                    secondArea[ "action" ] = action;
                }
                areas.Add( secondArea );

                JObject thirdArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 205;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    thirdArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "schedule-participant";
                    action[ "displayText" ] = "参加者について";
                    thirdArea[ "action" ] = action;
                }
                areas.Add( thirdArea );

                JObject fourthArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1680;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    fourthArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "schedule-back";
                    action[ "displayText" ] = "戻る";
                    fourthArea[ "action" ] = action;
                }
                areas.Add( fourthArea );

                requestBody[ "areas" ] = areas;

            }

            StringContent content = new StringContent( requestBody.ToString() );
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
                        createRichMenuUrl , 
                        content 
                    ).ConfigureAwait( false );
                
                string resultAsString = await response?.Content.ReadAsStringAsync();
                JObject result = JObject.Parse( resultAsString );
                log.Info( "Create Schedule Menu Result is " + resultAsString );
                scheduleMenuId = (string)result[ "richMenuId" ];
                response.Dispose();
                client.Dispose();


            }
            catch( ArgumentNullException ex ) {
                log.Error( "Create Schedule Menu is Argument Null Exception : " + ex.Message );
                client.Dispose();
            }
            catch( HttpRequestException ex ) {
                log.Error( "Create Schedule Menu is Http Request Exception : " + ex.Message );
                client.Dispose();
            }
            catch( Exception ex ) {
                log.Error( "Create Schedule Menu is Unexpected Exception : " + ex.Message );
                client.Dispose();
            }

        }

    }

    // 地図メニューについて
    string mapMenuId = "";
    {

        // リッチメニュー作成
        {

            // Request Body作成
            {

                requestBody[ "name" ] = "Map Menu";

                JArray areas = new JArray();

                JObject firstArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 520;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    firstArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "map-departure";
                    action[ "displayText" ] = "出発について";
                    firstArea[ "action" ] = action;
                }
                areas.Add( firstArea );

                JObject secondArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1325;
                    bounds[ "y" ] = 100;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    secondArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "map-touristSpot";
                    action[ "displayText" ] = "観光地について";
                    secondArea[ "action" ] = action;
                }
                areas.Add( secondArea );

                JObject thirdArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 205;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    thirdArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "map-hotel";
                    action[ "displayText" ] = "旅館について";
                    thirdArea[ "action" ] = action;
                }
                areas.Add( thirdArea );

                JObject fourthArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 950;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    fourthArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "map-inHotel";
                    action[ "displayText" ] = "館内について";
                    fourthArea[ "action" ] = action;
                }
                areas.Add( fourthArea );

                JObject fifthArea = new JObject();
                {
                    JObject bounds = new JObject();
                    bounds[ "x" ] = 1680;
                    bounds[ "y" ] = 900;
                    bounds[ "width" ] = 610;
                    bounds[ "height" ] = 610;
                    fifthArea[ "bounds" ] = bounds;

                    JObject action = new JObject();
                    action[ "type" ] = "postback";
                    action[ "data" ] = "map-back";
                    action[ "displayText" ] = "戻る";
                    fifthArea[ "action" ] = action;
                }
                areas.Add( fifthArea );

                requestBody[ "areas" ] = areas;

            }

            StringContent content = new StringContent( requestBody.ToString() );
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
                        createRichMenuUrl , 
                        content 
                    ).ConfigureAwait( false );
                
                string resultAsString = await response?.Content.ReadAsStringAsync();
                JObject result = JObject.Parse( resultAsString );
                log.Info( "Create Map Menu Result is " + resultAsString );
                mapMenuId = (string)result[ "richMenuId" ];
                response.Dispose();
                client.Dispose();

            }
            catch( ArgumentNullException ex ) {
                log.Error( "Create Map Menu is Argument Null Exception : " + ex.Message );
                client.Dispose();
            }
            catch( HttpRequestException ex ) {
                log.Error( "Create Map Menu is Http Request Exception : " + ex.Message );
                client.Dispose();
            }
            catch( Exception ex ) {
                log.Error( "Create Map Menu is Unexpected Exception : " + ex.Message );
                client.Dispose();
            }

        }

    }

    string moveDirectory = "cd /home/shassbeleth/clouddrive";

    string uploadRichMenuUrlHead = " https://api.line.me/v2/bot/richmenu/";
    string uploadRichMenuUrlFoot = "/content ";

    string uploadMainMenuUrl = uploadRichMenuUrlHead + mainMenuId + uploadRichMenuUrlFoot;
    string uploadScheduleMenuUrl = uploadRichMenuUrlHead + scheduleMenuId + uploadRichMenuUrlFoot;
    string uploadMapMenuUrl = uploadRichMenuUrlHead + mapMenuId + uploadRichMenuUrlFoot;

    string uploadMainMenuFileName = " -T メインメニュー.png ";
    string uploadScheduleMenuFileName = " -T スケジュール.png ";
    string uploadMapMenuFileName = " -T 地図.png ";

    string curlCommandHead = 
        "curl -v -X POST -H \"Authorization:Bearer " + accessToken  + "\" -H \"Content-Type:image/png\" ";

    string curlCommandOfuploadMainMenu = 
        curlCommandHead + uploadMainMenuUrl + uploadMainMenuFileName;
    string curlCommandOfuploadScheduleMenu = 
        curlCommandHead + uploadScheduleMenuUrl + uploadScheduleMenuFileName;
    string curlCommandOfuploadMapMenu = 
        curlCommandHead + uploadMapMenuUrl + uploadMapMenuFileName;

    log.Info( "" );
    log.Info( "以下のコマンドをAzure上のBashに張り付けてください" );
    log.Info( moveDirectory );
    log.Info( curlCommandOfuploadMainMenu );
    log.Info( curlCommandOfuploadScheduleMenu );
    log.Info( curlCommandOfuploadMapMenu );
    log.Info( "" );
    log.Info( "メインメニューID : " + mainMenuId );
    log.Info( "スケジュールメニューID : " + scheduleMenuId );
    log.Info( "マップメニューID : " + mapMenuId );
    log.Info( "" );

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

# アップロード手順
1. Function実行後、ログに表示される以下のコマンドをAzure上の端末で実行する
```
2018-03-27T04:50:33.352 [Info] 以下のコマンドをAzure上のBashに張り付けてください
2018-03-27T04:50:33.352 [Info] cd /home/shassbeleth/clouddrive
2018-03-27T04:50:33.352 [Info] curl -v -X POST -H "Authorization:Bearer xxxxx" -H "Content-Type:image/png"  https://api.line.me/v2/bot/richmenu/richmenu-xxxxx/content  -T メインメニュー.png
2018-03-27T04:50:33.352 [Info] curl -v -X POST -H "Authorization:Bearer xxxxx" -H "Content-Type:image/png"  https://api.line.me/v2/bot/richmenu/richmenu-xxxxx/content  -T スケジュール.png
2018-03-27T04:50:33.352 [Info] curl -v -X POST -H "Authorization:Bearer xxxxx" -H "Content-Type:image/png"  https://api.line.me/v2/bot/richmenu/richmenu-xxxxx/content  -T 地図.png
```