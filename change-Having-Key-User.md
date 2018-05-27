# 概要  
指定のユーザが部屋の鍵を持っていることをDBに記録する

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

public static void Run(
    string item ,
    ICollector<string> replyQueue ,
    TraceWriter log
){

    log.Info( "Start Change Having Key User" );

    log.Info( "Item is : " + item );

    // itemからuserSeqとroomNumberを取得
    int userSeq = -1;
    int roomNumber = -1;
    string replyToken = null;
    {
        JObject obj = JObject.Parse( item );
        userSeq = int.Parse( obj[ "userSeq" ].ToString() );
        roomNumber = int.Parse( obj[ "roomNumber" ].ToString() );
        replyToken = obj[ "replyToken" ].ToString();
    }

    string connectionString = 
        ConfigurationManager
        .ConnectionStrings[ "SQL_CONNECTION_STR" ]
        .ConnectionString;
    
    // userSeqに該当する同じ部屋のメンバーの鍵持ちフラグを立てる　ほかのメンバーはFalse
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                UPDATE
                    T_USER
                SET
                    IS_HAVING_KEY = (
                        CASE 
                            WHEN USER_SEQ = @userSeq 
                            THEN 1 
                            ELSE 0 
                        END 
                    )
                WHERE
                    ROOM_NUMBER = @roomNumber
            ";

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {
                sqlCommand.Parameters.Add( "@userSeq" , SqlDbType.Int ).Value = userSeq;
                sqlCommand.Parameters.Add( "@roomNumber" , SqlDbType.Int ).Value = roomNumber;
                sqlCommand.ExecuteNonQuery();
            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Update Having Key User Execute is Exception : " + ex );
        return;
    }

    // 鍵を持っているユーザ名を取得する
    string havingKeyUserName = "フロント";
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                SELECT
                    NAME
                FROM
                    T_USER
                WHERE
                    IS_HAVING_KEY = 1
                AND
                    ROOM_NUMBER = @roomNumber
            ";

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {
                sqlCommand.Parameters.Add( "@roomNumber" , SqlDbType.Int ).Value = roomNumber;
                SqlDataReader reader = sqlCommand.ExecuteReader();
                while( reader.Read() ){
                    havingKeyUserName = reader[0].ToString() + "さん";
                } 
            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Select Having Key User Execute is Exception : " + ex );
        return;
    }

    // リプライを送る
    {

        JObject replyRequestBody = new JObject();
        replyRequestBody[ "replyToken" ] = replyToken;

        JArray messages = new JArray();

        // firstMessage作成
        {
            JObject firstMessage = new JObject();
            firstMessage[ "type" ] = "text";
            firstMessage[ "text" ] = 
                havingKeyUserName + "がカギを持ってるんですね！\n" +
                "承知しました！";
            messages.Add( firstMessage );
        }

        replyRequestBody[ "messages" ] = messages;
        log.Info( messages.ToString() );
        replyQueue.Add( replyRequestBody.ToString() );

    }

    log.Info( "End Change Having Key User" );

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
      "queueName": "change-having-key-user-queue",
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
