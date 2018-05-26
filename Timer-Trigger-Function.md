# 概要  
DBより取得したリクエストボディをpush通知用Queueに追加する

# run.csx  
``` csharp
#r "System.Configuration"
#r "System.Data"

using System;
using System.Net;
using System.Configuration;
using System.Data.SqlClient;
using System.Threading.Tasks;

public static void Run(
    TimerInfo myTimer , 
    ICollector<string> messagingApiPushQueue , 
    TraceWriter log
){

    log.Info("Start Timer Trigger");

    string connectionString = 
        ConfigurationManager
        .ConnectionStrings[ "SQL_CONNECTION_STR" ]
        .ConnectionString;

    // シーケンス番号と通知リクエストボディを取得
    int pushSeq = -1;
    string notifyBody = null;
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                SELECT TOP 1
                    PUSH_SEQ,
                    NOTIFY_BODY
                FROM PUSH_TABLE
                WHERE NOTIFY_TIME <= DATEADD( hour , 9 , GETDATE() )
                AND IS_NOTIFIED <> 1
                ORDER BY PUSH_SEQ ASC
            ";

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {

                SqlDataReader reader = sqlCommand.ExecuteReader();
                while( reader.Read() ){
                    pushSeq = int.Parse( reader[0].ToString() );
                    notifyBody = reader[1].ToString();
                }

            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Select Sql Execute is Exception : " + ex );
        return;
    }

    log.Info( "Push Seq is : " + pushSeq );
    log.Info( "Notify Body is : " + notifyBody );

    if( pushSeq == -1 ){
        log.Info( "Notification Target Does Not Exist" );
        return;
    }

    // プッシュ通知
    messagingApiPushQueue.Add( notifyBody );

    // DBを更新
    try {

        using( SqlConnection sqlConnection = new SqlConnection( connectionString ) ) {

            sqlConnection.Open();

            string query = @"
                UPDATE PUSH_TABLE 
                SET IS_NOTIFIED = 1
                WHERE PUSH_SEQ = " + pushSeq.ToString();

            using( SqlCommand sqlCommand = new SqlCommand( query , sqlConnection ) ) {
                    sqlCommand.ExecuteNonQuery();
            }

        }

    }
    catch( Exception ex ) {
        log.Error( "Update Sql Execute is Exception : " + ex );
    }

    log.Info("End Timer Trigger");

}

```

# function.json
``` json
{
  "bindings": [
    {
      "name": "myTimer",
      "type": "timerTrigger",
      "direction": "in",
      "schedule": "0 */1 * * * *"
    },
    {
      "type": "queue",
      "name": "messagingApiPushQueue",
      "queueName": "messaging-api-push-queue",
      "connection": "shiorichanstorage_STORAGE",
      "direction": "out"
    }
  ],
  "disabled": false
}
```
