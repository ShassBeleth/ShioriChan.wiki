```csharp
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

            // 名前選択
            JObject replyRequestBody = new JObject();
            replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

            JArray messages = new JArray();

            // firstMessage作成
            {
                JObject firstMessage = new JObject();
                firstMessage[ "type" ] = "text";
                firstMessage[ "text" ] = 
                    "初めまして！\n" +
                    "まずはあなたの名前を教えてください\n" +
                    "下の一覧からあなたの下の名前の頭文字がどれに当たるか選んでください\n" +
                    "例) 田中さんの場合た行を選択";
                messages.Add( firstMessage );
            }

            // secondMessage作成
            {

                // TODO DBから苗字の頭文字一覧を取得
                List<string> lastNameHeads = new List<string>(){
                    "あ" ,
                    "か" ,
                    "さ" ,
                    "た" ,
                    "な" ,
                    "は" ,
                };

                JObject secondMessage = new JObject();
                secondMessage[ "type" ] = "template";
                secondMessage[ "altText" ] = "名前選択";
                
                JObject template = new JObject();
                template[ "type" ] = "carousel";

                // カラムにつくアクションの数は統一しなければならない
                int actionNumber;
                if( lastNameHeads.Count % 3 == 0 )
                    actionNumber = 3;
                else if( lastNameHeads.Count % 2 == 0 )
                    actionNumber = 2;
                else
                    actionNumber = 1;
                
                JArray columns = new JArray();
                // 1カラムにアクション数分ボタンを表示
                for( int i = 0 ; i < lastNameHeads.Count / actionNumber + ( lastNameHeads.Count % actionNumber == 0 ? 0 : 1 ) ; i++ ){
                    JObject column = new JObject();
                    column[ "text" ] = "選んでください！";
                    JArray actions = new JArray();

                    for( int j = i * actionNumber , count = 0 ; j < lastNameHeads.Count && count < actionNumber ; j++ , count++ ){
                        JObject action = new JObject();
                        action[ "type" ] = "postback";
                        action[ "label" ] = lastNameHeads[j] + "行"; 
                        action[ "displayText" ] = lastNameHeads[ j ] + "行です";
                        action[ "data" ] = "selectedHead=" + lastNameHeads[j];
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
                        "080-1622-1323\n"+
                        "080-1622-1323\n"+
                        "＝旅館＝\n"+
                        "080-1622-1323"; 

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

                    // TODO userIdからわかる自分の部屋番号(roomNumber)と同じ部屋のメンバー(members)を取得
                    string userId = firstEvent[ "source" ][ "userId" ].ToString();
                    string roomNumber = "202号室";
                    List<string> members = new List<string>(){
                        "user1" ,
                        "user2" ,
                        "user3" ,
                        "user4" ,
                        "user5" ,
                        "user6" ,
                    };
                    members.Add( "フロント" );

                    // TODO roomNumberよりわかるメンバーのうち鍵を持っている人の名前を取得 取得できなかった場合はnull(フロント)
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
                                action[ "displayText" ] = members[ j ] + "がカギを持ってます";
                                action[ "data" ] = "changeHasKey=" + members[j] + "&roomNumber=" + roomNumber;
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
                case "main-admin":{

                    // TODO 管理者かどうか確認
                    string userId = firstEvent[ "source" ][ "userId" ].ToString();
                    bool isAdmin = false;

                    // 管理者の場合メニュー変更
                    if( isAdmin ){
                        // JObject queueItem = new JObject();
                        // queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                        // queueItem[ "menuName" ] = "Schedule Menu";
                        // messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    }
                    // 管理者でない場合はエラーリプ
                    else {
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];
                        JArray messages = new JArray();
                        {
                            JObject firstMessage = new JObject();
                            firstMessage[ "type" ] = "text";
                            firstMessage[ "text" ] = "ごめんなさい！＞＜\n事前に管理者登録している人しか\nこのメニューは選択できません！";
                            messages.Add( firstMessage );

                        }
                        replyRequestBody[ "messages" ] = messages;
                        log.Info( messages.ToString() );
                        messagingApiReplyQueue.Add( replyRequestBody.ToString() );
                    }

                    break;
                }
                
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
                    // TODO ここ
                    break;

                // マップ-観光地について
                case "map-touristSpot":
                    // TODO ここ
                    break;

                // マップ-旅館について
                case "map-hotel":
                    // TODO ここ
                    break;

                // マップ-館内について
                case "map-inHotel":
                    // TODO ここ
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
                case "schedule-overall": {

                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];
                    JArray messages = new JArray();
                    {
                        JObject firstMessage = new JObject();
                        firstMessage[ "type" ] = "template";
                        firstMessage[ "altText" ] = "全体スケジュール";
                        
                        JObject template = new JObject();
                        template[ "type" ] = "confirm";
                        template[ "text" ] = "下から日付を選んでください\n一日のスケジュールを表示します";

                        JArray actions = new JArray();

                        JObject firstAction = new JObject();
                        firstAction[ "type" ] = "postback";
                        firstAction[ "label" ] = "1日目"; 
                        firstAction[ "displayText" ] = "1日目";
                        firstAction[ "data" ] = "firstSchedule";
                        actions.Add( firstAction );

                        JObject secondAction = new JObject();
                        secondAction[ "type" ] = "postback";
                        secondAction[ "label" ] = "2日目"; 
                        secondAction[ "displayText" ] = "2日目";
                        secondAction[ "data" ] = "secondSchedule";
                        actions.Add( secondAction );

                        template[ "actions" ] = actions;
                        firstMessage[ "template" ] = template;

                        messages.Add( firstMessage );

                    }
                    replyRequestBody[ "messages" ] = messages;
                    log.Info( messages.ToString() );
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;
                }

                // 1日目の全体スケジュール表示
                case "firstSchedule" : {
                    
                    // 1日目スケジュール表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                    JArray messages = new JArray();

                    // firstMessage作成
                    {

                        // TODO DBより時間とイベント名を取得
                        List<List<string>> events = new List<List<string>>(){
                            new List<string>(){ "10:30" , "名古屋出発" } ,
                            new List<string>(){ "11:00" , "SA到着" }
                        };

                        JObject firstMessage = new JObject();
                        firstMessage[ "type" ] = "text";
                        firstMessage[ "text" ] = "";
                        for( int i = 0 ; i < events.Count ; i++ ){
                            firstMessage[ "text" ] += events[i][0] + "～ " + events[i][1] + "\n";
                        }
                        messages.Add( firstMessage );
                    }

                    replyRequestBody[ "messages" ] = messages;
                    log.Info( messages.ToString() );
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;
                }

                // 2日目の全体スケジュール表示
                case "secondSchedule" : {
                    // 2日目スケジュール表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                    JArray messages = new JArray();

                    // firstMessage作成
                    {

                        // TODO DBより時間とイベント名を取得
                        List<List<string>> events = new List<List<string>>(){
                            new List<string>(){ "10:30" , "名古屋出発" } ,
                            new List<string>(){ "11:00" , "SA到着" }
                        };

                        JObject firstMessage作成 = new JObject();
                        firstMessage作成[ "type" ] = "text";
                        firstMessage作成[ "text" ] = "";
                        for( int i = 0 ; i < events.Count ; i++ ){
                            firstMessage作成[ "text" ] += events[i][0] + "～ " + events[i][1] + "\n";
                        }
                        messages.Add( firstMessage作成 );
                    }

                    replyRequestBody[ "messages" ] = messages;
                    log.Info( messages.ToString() );
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;
                }

                // スケジュール-集合について
                case "schedule-gather":
                    // TODO ここ
                    break;

                // スケジュール-参加者について
                case "schedule-participant":{

                    // 参加者一覧表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                    JArray messages = new JArray();

                    // firstMessage作成
                    {
                        JObject firstMessage = new JObject();
                        firstMessage[ "type" ] = "text";
                        firstMessage[ "text" ] = 
                            "参加者の一覧を表示します";
                        messages.Add( firstMessage );
                    }
                    // secondMessage作成
                    {

                        // TODO DBより参加者の名前とイベントを取得
                        List<List<string>> members = new List<List<string>>(){
                            new List<string>(){ "田中太郎" , "A" , "b" } ,
                            new List<string>(){ "佐藤次郎" , "B" , "c" } ,
                            new List<string>(){ "鈴木三郎" , "A" , "a" }
                        };

                        JObject secondMessage = new JObject();
                        secondMessage[ "type" ] = "text";
                        secondMessage[ "text" ] = "";
                        for( int i = 0 ; i < members.Count ; i++ ){
                            secondMessage[ "text" ] += members[i][0] + " 1日目:" + members[i][1] + " 2日目:" + members[i][2] + "\n";
                        }
                        messages.Add( secondMessage );
                    }

                    replyRequestBody[ "messages" ] = messages;
                    log.Info( messages.ToString() );
                    messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    break;
                }

                // スケジュール-戻る
                case "schedule-back":{
                    JObject queueItem = new JObject();
                    queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                    queueItem[ "menuName" ] = "Main Menu";
                    messagingApiRichMenuQueue.Add( queueItem.ToString() );
                    break;
                }

                default:

                    // 名前選択(行数決定時)
                    if( firstEvent[ "postback" ][ "data" ].ToString().StartsWith( "selectedHead" ) ){ 
                        
                        // 名前選択
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                        JArray messages = new JArray();

                        // firstMessage作成
                        {
                            JObject firstMessage = new JObject();
                            firstMessage[ "type" ] = "text";
                            firstMessage[ "text" ] = 
                                "次はお名前を教えてください！\n" +
                                "また下から名前を選んでください！";
                            messages.Add( firstMessage );
                        }
                        // secondMessage作成
                        {

                            // TODO selectedHeadからユーザ名一覧を取得する
                            string selectedHead = firstEvent[ "postback" ][ "data" ].ToString().Substring( "selectedHead=".Length );
                            List<string> userNames = new List<string>(){
                                "田中太郎" ,
                                "田中次郎" ,
                                "田中三郎" ,
                                "田中史郎" ,
                                "田中五郎" ,
                                "田中六郎" ,
                            };

                            JObject secondMessage = new JObject();
                            secondMessage[ "type" ] = "template";
                            secondMessage[ "altText" ] = "名前選択";
                            
                            JObject template = new JObject();
                            template[ "type" ] = "carousel";

                            // カラムにつくアクションの数は統一しなければならない
                            int actionNumber;
                            if( userNames.Count % 3 == 0 )
                                actionNumber = 3;
                            else if( userNames.Count % 2 == 0 )
                                actionNumber = 2;
                            else
                                actionNumber = 1;
                            
                            JArray columns = new JArray();
                            // 1カラムにアクション数分ボタンを表示
                            for( int i = 0 ; i < userNames.Count / actionNumber + ( userNames.Count % actionNumber == 0 ? 0 : 1 ) ; i++ ){
                                JObject column = new JObject();
                                column[ "text" ] = "選んでください！";
                                JArray actions = new JArray();

                                for( int j = i * actionNumber , count = 0 ; j < userNames.Count && count < actionNumber ; j++ , count++ ){
                                    JObject action = new JObject();
                                    action[ "type" ] = "postback";
                                    action[ "label" ] = userNames[j]; 
                                    action[ "displayText" ] = userNames[ j ] + "です";
                                    action[ "data" ] = "decideUserName=" + userNames[j];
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

                    }

                    // 名前決定
                    else if( firstEvent[ "postback" ][ "data" ].ToString().StartsWith( "decideUserName" ) ){

                        // TODO ユーザ名よりわかるレコードにuserIDを登録する　すでに登録されている場合は登録しない
                        string userId = firstEvent[ "source" ][ "userId" ].ToString();
                        string userName = firstEvent[ "postback" ][ "data" ].ToString().Substring( "decideUserName=".Length );

                        // 名前選択
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                        JArray messages = new JArray();

                        // firstMessage作成
                        {
                            JObject firstMessage = new JObject();
                            firstMessage[ "type" ] = "text";
                            firstMessage[ "text" ] = 
                                userName + "さんですね！\n" +
                                "よろしくお願いします！\n" +
                                "メニューが選べるようになりました！\n" +
                                "旅のしおりとして活用してください！";
                            messages.Add( firstMessage );
                        }

                        replyRequestBody[ "messages" ] = messages;
                        log.Info( messages.ToString() );
                        messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                        JObject queueItem = new JObject();
                        queueItem[ "userId" ] = firstEvent[ "source" ][ "userId" ].ToString();
                        queueItem[ "menuName" ] = "Main Menu";
                        messagingApiRichMenuQueue.Add( queueItem.ToString() );

                    }

                    // 鍵を持っている人を変更時
                    else if( firstEvent[ "postback" ][ "data" ].ToString().StartsWith( "changeHasKey" ) ){

                        string[] keyValues = firstEvent[ "postback" ][ "data" ].ToString().Split( '&' );
                        string userName = keyValues[0].Substring( "changeHasKey=".Length );
                        string roomNumber = keyValues[1].Substring( "roomNumber=".Length );

                        // TODO roomNumberが同じユーザの鍵を持っているフラグをすべて消す

                        if( !"フロント".Equals( userName ) ){
                            // TODO userNameからわかるユーザの鍵を持っているフラグを立てる
                        }

                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = firstEvent[ "replyToken" ];

                        JArray messages = new JArray();

                        // firstMessage作成
                        {
                            JObject firstMessage = new JObject();
                            firstMessage[ "type" ] = "text";
                            firstMessage[ "text" ] = 
                                userName + "さんがカギを持ってるんですね！\n" +
                                "承知しました！";
                            messages.Add( firstMessage );
                        }

                        replyRequestBody[ "messages" ] = messages;
                        log.Info( messages.ToString() );
                        messagingApiReplyQueue.Add( replyRequestBody.ToString() );

                    }

                    else {
                        log.Info( "Postback Data is " + firstEvent[ "postback" ][ "data" ].ToString() );
                    }

                    break;

            }

        break;

    }
    
    // Push通知サンプル
    //messagingApiPushQueue.Add( "{\"to\":\"Ua91edcc36c10af6545f958ccb295cbe5\",\"messages\":[{\"type\":\"text\",\"text\":\"push test!\"}]}" );

    log.Info( "Messaging Api Http Trigger End" );
    return request.CreateResponse( HttpStatusCode.OK , "" );

}
```