# 概要  
自分の部屋の鍵を持っている人を表示する  
自分と同じ部屋のメンバーを表示する  
メンバーのボタンを押下すると鍵を持っている人を変更できる  

# run.csx  
``` csharp
#r "System.Configuration"
#r "System.Data"

using System;
using System.Net;
using System.Configuration;
using System.Data;
using System.Data.SqlClient;
using Newtonsoft.Json.Linq; 

public class Member {
    public int userSeq; 
    public string name;
    public bool isHavingKey;
}

public static void Run(
    string item ,
    ICollector<string> replyQueue ,
    TraceWriter log
){

    log.Info( "Show Room Member Start" );

    string connectionString = 
        ConfigurationManager
        .ConnectionStrings[ "SQL_CONNECTION_STR" ]
        .ConnectionString;

    // queueからUserIdとReplyTokenを取得
    string userId = null;
    string replyToken = null;
    {
        JObject parameter = JObject.Parse( item );
        userId = parameter[ "userId" ].ToString();
        replyToken = parameter[ "replyToken" ].ToString();
        log.Info( "User Id is : " + userId );
        log.Info( "Reply Token is : " + replyToken );
    }

    // 部屋番号を取得
    int myRoomNumber = -1;
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                SELECT
                    ROOM_NUMBER
                FROM
                    T_USER
                WHERE
                    CAST( USER_ID as NVARCHAR(200) ) = CAST( @userId as NVARCHAR(200) )";

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {
                sqlCommand.Parameters.Add( "@userId" , SqlDbType.Text ).Value = userId;
                SqlDataReader reader = sqlCommand.ExecuteReader();
                while( reader.Read() ){
                    myRoomNumber = int.Parse( reader[0].ToString() ); 
                } 
            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Select Room Number Execute is Exception : " + ex );
        return;
    }

    log.Info( "My Room Number is : " + myRoomNumber );

    if( myRoomNumber == -1 ){
        log.Info( "User Id Target Does Not Exist" );
        log.Info( "End Show Room Number" );
        return;
    }

    // 同じ部屋のメンバーを取得
    List<Member> members = new List<Member>();
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                SELECT
                    USER_SEQ ,
                    NAME ,
                    IS_HAVING_KEY
                FROM
                    T_USER
                WHERE
                    ROOM_NUMBER = @myRoomNumber
            ";

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {
                sqlCommand.Parameters.Add( "@myRoomNumber" , SqlDbType.Int ).Value = myRoomNumber;
                SqlDataReader reader = sqlCommand.ExecuteReader();
                while( reader.Read() ){
                    members.Add( 
                        new Member(){
                            userSeq = int.Parse( reader[0].ToString() ) ,
                            name = reader[1].ToString() ,
                            isHavingKey = "True".Equals( reader[2].ToString() )
                        } 
                    );
                } 
            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Select Room Member Execute is Exception : " + ex );
        return;
    }

    // ログ
    for( int i = 0 ; i < members.Count ; i++ ){
        log.Info( "Member " + i );
        log.Info( "User Seq is : " + members[i].userSeq );
        log.Info( "Name is : " + members[i].name );
        log.Info( "Is Having Key : " + members[i].isHavingKey );
    }

    // フロント追加　鍵を持っているメンバーの名前を取得
    string havingKeyMember = "フロント";
    {
        bool isFlontHavingKey = true;
        foreach( Member member in members ){
            if( member.isHavingKey ){
                havingKeyMember = member.name + "さん";
                isFlontHavingKey = false;
                break;
            }
        }
        members.Add( 
            new Member(){ 
                userSeq = -1 , 
                name = "フロント" , 
                isHavingKey = isFlontHavingKey 
            } 
        );
    }


    JObject replyRequestBody = new JObject();
    replyRequestBody[ "replyToken" ] = replyToken;

    JArray messages = new JArray();

    // firstMessage作成
    {
        JObject firstMessage = new JObject();
        firstMessage[ "type" ] = "text";
        firstMessage[ "text" ] = 
            myRoomNumber + "号室の情報です。\n" +
            "今鍵を持っているのは" + havingKeyMember + "です！\n" +
            "下のボタンでいつでも鍵を持っている人を切り替えれます！" ; 

        messages.Add( firstMessage );
    }

    // secondMessage作成
    {
        JObject secondMessage = new JObject();
        secondMessage[ "type" ] = "template";
        secondMessage[ "altText" ] = myRoomNumber + "号室について\nスワイプで選択\nボタンで鍵を持っている人を変更\n鍵を持っている人を変えないならボタンは押さなくてもOKですよ！";
                        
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
                action[ "label" ] = members[j].name;
                action[ "displayText" ] = members[j].name + "がカギを持ってます";
                action[ "data" ] = "changeHasKey=" + members[j].userSeq + "&roomNumber=" + myRoomNumber;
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
    replyQueue.Add( replyRequestBody.ToString() );

    log.Info( "Show Room Member End" );
 
}

```

# function.json
``` json
{
  "bindings": [
    {
      "name": "item",
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "show-room-member-queue",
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
