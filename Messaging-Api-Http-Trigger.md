```csharp
using System.Net;
using Newtonsoft.Json.Linq;

public static async Task<HttpResponseMessage> Run(
    HttpRequestMessage request ,
    ICollector<string> messagingApiReplyQueue ,
    ICollector<string> messagingApiPushQueue ,
    ICollector<string> changeMenuQueue ,
    ICollector<string> replyContactQueue ,
    ICollector<string> showRoomMemberQueue ,
    ICollector<string> changeHavingKeyUserQueue ,
    TraceWriter log
){

    log.Info( "Messaging Api Http Trigger Start" );

    // RequestBodyより必要項目を取得
    string replyToken = null;
    string eventType = null;
    string userId = null;
    string postbackData = null;
    {    
        string content = await request.Content.ReadAsStringAsync();
        JObject requestBody = JObject.Parse( content );
    	log.Info( "Messaging Api Http Trigger Request Body is " + requestBody.ToString() );
    
        JArray events = (JArray)requestBody[ "events" ];
        JObject firstEvent = (JObject)events[ 0 ];
    
        replyToken = firstEvent[ "replyToken" ].ToString();
        eventType = firstEvent[ "type" ].ToString();
        userId = firstEvent[ "source" ][ "userId" ].ToString();
        postbackData = "postback".Equals( eventType ) ? firstEvent[ "postback" ][ "data" ].ToString() : null;
    }

    // type別に分岐
    switch( eventType ){

        // ユーザ追加
        case "follow": {
            
            // TODO ここ分離

            // 名前選択
            JObject replyRequestBody = new JObject();
            replyRequestBody[ "replyToken" ] = replyToken;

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
            switch( postbackData ){

                // メイン-連絡
                case "main-contact": {
                    log.Info( "Reply Contact Start" );
                    replyContactQueue.Add( replyToken );
                    break;
                }

                // メイン-地図
                case "main-map": {
                    log.Info( "Change Menu Map Start" );
                    JObject item = new JObject();
                    item[ "userId" ] = userId;
                    item[ "menuName" ] = "Map Menu";
                    changeMenuQueue.Add( item.ToString() );
                    break;
                }

                // メイン-部屋
                case "main-room": {
                    log.Info( "Show Room Member Start" );
                    JObject item = new JObject();
                    item[ "replyToken" ] = replyToken;
                    item[ "userId" ] = userId;
                    showRoomMemberQueue.Add( item.ToString() );
                    break;
                }

                // メイン-管理
                case "main-admin":{
                    
                    // TODO ここ分離

                    // TODO 管理者かどうか確認
                    bool isAdmin = false;

                    // 管理者の場合メニュー変更
                    if( isAdmin ){
                        // JObject queueItem = new JObject();
                        // queueItem[ "userId" ] = userId;
                        // queueItem[ "menuName" ] = "Schedule Menu";
                        // changeMenuQueue.Add( queueItem.ToString() );
                    }
                    // 管理者でない場合はエラーリプ
                    else {
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = replyToken;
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
                case "main-schedule": {
                    JObject item = new JObject();
                    item[ "userId" ] = userId;
                    item[ "menuName" ] = "Schedule Menu";
                    changeMenuQueue.Add( item.ToString() );                    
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
                    JObject item = new JObject();
                    item[ "userId" ] = userId;
                    item[ "menuName" ] = "Main Menu";
                    changeMenuQueue.Add( item.ToString() );
                    break;
                }

                // スケジュール-全体について
                case "schedule-overall": {

                    // TODO ここ分離

                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = replyToken;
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
                    
                    // TODO ここ分離

                    // 1日目スケジュール表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = replyToken;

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

                    // TODO ここ分離

                    // 2日目スケジュール表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = replyToken;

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

                    // TODO ここ分離

                    // 参加者一覧表示
                    JObject replyRequestBody = new JObject();
                    replyRequestBody[ "replyToken" ] = replyToken;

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
                case "schedule-back": {
                    JObject item = new JObject();
                    item[ "userId" ] = userId;
                    item[ "menuName" ] = "Main Menu";
                    changeMenuQueue.Add( item.ToString() );
                    break;
                }

                default: {

                    // 名前選択(行数決定時)
                    if( postbackData.StartsWith( "selectedHead" ) ){ 

                        // TODO ここ分離
                        
                        // 名前選択
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = replyToken;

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
                            string selectedHead = postbackData.Substring( "selectedHead=".Length );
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
                    else if( postbackData.StartsWith( "decideUserName" ) ){

                        // TODO ここ分離

                        // TODO ユーザ名よりわかるレコードにuserIDを登録する　すでに登録されている場合は登録しない
                        string userName = postbackData.Substring( "decideUserName=".Length );

                        // 名前選択
                        JObject replyRequestBody = new JObject();
                        replyRequestBody[ "replyToken" ] = replyToken;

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

                        // Menuを変更する
                        {
                            JObject item = new JObject();
                            item[ "userId" ] = userId;
                            item[ "menuName" ] = "Main Menu";
                            changeMenuQueue.Add( item.ToString() );
                        }

                    }

                    // 鍵を持っている人を変更時
                    else if( postbackData.StartsWith( "changeHasKey" ) ){
                        string[] keyValues = postbackData.Split( '&' );
                        string userSeq = keyValues[0].Substring( "changeHasKey=".Length );
                        string roomNumber = keyValues[1].Substring( "roomNumber=".Length );
                        JObject item = new JObject();
                        item[ "userSeq" ] = userSeq;
                        item[ "roomNumber" ] = roomNumber;
                        item[ "replyToken" ] = replyToken;

                        log.Info( "Start Change Having Key User" );
                        changeHavingKeyUserQueue.Add( item.ToString() );
                    }

                    else {
                        log.Info( "Postback Data is " + postbackData );
                    }

                    break;
                }

            }

        break;

    }
    
    // Push通知サンプル
    //messagingApiPushQueue.Add( "{\"to\":\"Ua91edcc36c10af6545f958ccb295cbe5\",\"messages\":[{\"type\":\"text\",\"text\":\"push test!\"}]}" );

    log.Info( "Messaging Api Http Trigger End" );
    return request.CreateResponse( HttpStatusCode.OK , "" );

}

```