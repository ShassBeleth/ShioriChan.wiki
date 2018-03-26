# 概要  
shiorichanstorageのmessaging-api-rich-menu-queueにuserIdとmenuIdのJson文字列を追加するとリプライが通知される

# run.csx  
``` csharp
using System;
using Newtonsoft.Json.Linq;

public static void Run(
    string item ,
    TraceWriter log
){
 
    log.Info( "Messaging Api Rich Menu Enqueue Trigger Function Start" );

    // 指定のユーザに紐づいているRichMenuIdを取得する
    string alreadyAssociatedId = null;
    {

    }

    // 既にリッチメニューを表示している状態であれば削除
    if( true ){

    }

    // 指定のメニューを指定のユーザに紐づけ直す
    {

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