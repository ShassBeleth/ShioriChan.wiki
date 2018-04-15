```
using System.Net;
using Newtonsoft.Json.Linq;

public static async Task<HttpResponseMessage> Run(
    HttpRequestMessage request ,
    ICollector<string> messagingApiReplyQueue ,
    ICollector<string> messagingApiPushQueue ,
    ICollector<string> messagingApiRichMenuQueue ,
    TraceWriter log
){

    log.Info( "Messaging Api Http Trigger Start" );

    // Request Body取得
    JObject requestBody = null;
    {
        string content = await request.Content.ReadAsStringAsync();
        requestBody = JObject.Parse( content );
    }
	log.Info( "Messaging Api Http Trigger Request Body is " + requestBody.ToString() );

    // events取得
    JObject firstEvent = null;
    {
        JArray events = (JArray)requestBody[ "events" ];
        firstEvent = (JObject)events[ 0 ];
    }

    // type別に分岐
    switch( firstEvent[ "type" ].ToString() ){

        // ユーザ追加
        case "follow": {
            JObject queueItem = new JObject();
            queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
            queueItem[ "menuName" ] = "Map Menu";
            messagingApiRichMenuQueue.Add( queueItem.ToString() );
            break;
        }

        // postback
        case "postback":
            switch( firstEvent[ "postback" ][ "data" ].ToString() ){

                // メイン-連絡
                case "main-contact": {

                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                    JArray messages = new JArray();

                    JObject message = new JObject();
                    message[ "type" ] = "text";
                    message[ "text" ] = 
                        "幹事の人や旅館の連絡先はこちら♪\n" +
                        "＝幹事＝\n"+
                        "080-0000-0000\n"+
                        "080-0000-0000\n"+
                        "＝旅館＝\n"+
                        "080-0000-0000"; 

                    messages.Add( message );

					replyRequestBody[ "messages" ] = messages;
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;

                }

                // メイン-地図
                case "main-map": {
                    JObject queueItem = new JObject();
                    queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                    queueItem[ "menuName" ] = "Map Menu";
                    messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    break;
                }

                // メイン-部屋
                case "main-room": {

                    // 部屋番号
                    string roomNumber = "202号室";

                    // 自分と同じ部屋のメンバーを取得
                    List<string> members = new List<string>(){
                        "user1" ,
                        "user2" ,
                        "user3" ,
                        "user4" ,
                        "user5" ,
                        "user6" ,
                    };
                    members.Add( "フロント" );

                    // 鍵を持ってる人 nullならフロント
                    string memberHasKey = "user1";

                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                    JArray messages = new JArray();

                    // firstMessage作成
                    {
                        JObject firstMessage = new JObject();
                        firstMessage[ "type" ] = "text";
                        firstMessage[ "text" ] = 
                            roomNumber + "の情報です。\n" +
                            "今鍵を持っているのは" + ( memberHasKey == null ? "フロント" : ( memberHasKey + "さん" ) ) + "です！\n" +
                            "下のボタンでいつでも鍵を持っている人を切り替えれます！" ; 

                        messages.Add( firstMessage );
                    }

                    // secondMessage作成
                    {
                        JObject secondMessage = new JObject();
                        secondMessage[ "type" ] = "template";
                        secondMessage[ "altText" ] = roomNumber + "について";
                        
                        JObject template = new JObject();
                        template[ "type" ] = "carousel";

						// カラムにつくアクションの数は統一しなければならない
						int actionNumber;
						if( members.Count % 3 == 0 )
							actionNumber = 3;
						else if( members.Count % 2 == 0 )
							actionNumber = 2;
						else
							actionNumber = 1;

                        JArray columns = new JArray();
                        // 1カラムにアクション数分ボタンを表示
                        for( int i = 0 ; i < members.Count / actionNumber + ( members.Count % actionNumber == 0 ? 0 : 1 ) ; i++ ){
                            JObject column = new JObject();
                            column[ "text" ] = "鍵を持っている人を変更できます";
                            JArray actions = new JArray();

                            for( int j = i * actionNumber , count = 0 ; j < members.Count && count < actionNumber ; j++ , count++ ){
                                JObject action = new JObject();
                                action[ "type" ] = "postback";
                                action[ "label" ] = members[ j ];
                                action[ "data" ] = "changeHasKey=" + members[j];
                                actions.Add( action );
                            }
                            column[ "actions" ] = actions;
                            columns.Add( column );

                        }
                        template[ "columns" ] = columns;

                        secondMessage[ "template" ] = template;

                        messages.Add( secondMessage );

                    }
					replyRequestBody[ "messages" ] = messages;
                    log.Info( messages.ToString() );
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;
                }

                // メイン-管理
                case "main-admin":
                    break;

                // メイン-スケジュール
                case "main-schedule":{
                    JObject queueItem = new JObject();
                    queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                    queueItem[ "menuName" ] = "Schedule Menu";
                    messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    break;
                }

                // マップ-出発について
                case "map-departure":
                    break;

                // マップ-観光地について
                case "map-touristSpot":
                    break;

                // マップ-旅館について
                case "map-hotel":
                    break;

                // マップ-館内について
                case "map-inHotel":
                    break;

                // マップ-戻る
                case "map-back": {
                    JObject queueItem = new JObject();
                    queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                    queueItem[ "menuName" ] = "Main Menu";
                    messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    break;
                }

                // スケジュール-全体について
                case "schedule-overall":
                    break;

                // スケジュール-集合について
                case "schedule-gather":
                    break;

                // スケジュール-参加者について
                case "schedule-participant":
                    break;

                // スケジュール-戻る
                case "schedule-back":{
                    JObject queueItem = new JObject();
                    queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                    queueItem[ "menuName" ] = "Main Menu";
                    messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    break;
                }

                default:
                    log.Info( "Postback Data is " + firstEvent[ "postback" ][ "data" ].ToString() );
                    break;
            }

        break;

    }

    

    // リプライ通知サンプル
    /*
    JObject replyRequestBody = new JObject();
    {
        JArray events = (JArray)requestBody[ "events" ];
        JObject firstEvent = (JObject)events[0];
        replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

        JArray messages = new JArray();

        JObject firstMessage = new JObject();
        firstMessage[ "type" ] = "text";
        firstMessage[ "text" ] = "reply Test";
        messages.Add( firstMessage );

        replyRequestBody[ "messages" ] = messages;

    }
    messagingApiReplyQueue.Add( replyRequestBody.ToString() );
    */
    
    // Push通知サンプル
    //messagingApiPushQueue.Add( "{\"to\":\"\",\"messages\":[{\"type\":\"text\",\"text\":\"push test!\"}]}" );

    log.Info( "Messaging Api Http Trigger End" );
    return request.CreateResponse( HttpStatusCode.OK , "" );

}

```