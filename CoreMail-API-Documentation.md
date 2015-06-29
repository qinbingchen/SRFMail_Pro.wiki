## 信息提取

#### 获取会话列表

方法：`GET`
地址：`/api/session/get_list`

##### 参数

调用者可以使用以下参数的任意组合来限定筛选结果。

参数名称 | 解释
--- | --- 
status |  会话状态，数值含义见下文
dispatcherUserName | 分拣者用户名（如果已被分拣）
workerUserName | 处理者用户名（如果已被分拣）
readonly | 是否对处理者只读（如果已被分拣）
reviewer | 审核者用户名（如果已提交审核）
isRejected | 是否被拒绝
isRedirected | 是否被转发/退回

##### 返回（JSON）

```
{
  "count": 1,
  "sessions": [
    {
      "id": "24468177-C97D-4D87-88F7-CA465B96CE39",
      "readonly": false,
      "dispatcher": "d_username",
      "worker": "w_username",
      "reviewer": "reviewer",
      "status": 1,
      "isRejected": false,
      "isRedirected": false,
      "operations": [
        {
          "type": 2,
          "operator": "o_username",
          "receiver": "r_username",
          "message": "couldn't proceed with your request",
          "time": "2015.6.30 23:59:60"
        }
      ]
    }
  ]
}
```

#### 获取会话详情

方法：`GET`
地址：`/api/session/get_detail`

##### 参数
参数名称 | 解释
--- | --- 
id |  会话ID

##### 返回（JSON）

```
{
  "id": "24468177-C97D-4D87-88F7-CA465B96CE39",
  "readonly": false,
  "dispatcher": "d_username",
  "worker": "w_username",
  "reviewer": "reviewer",
  "status": 1,
  "isRejected": false,
  "isRedirected": false,
  "operations": [
    {
      "type": 2,
      "operator": "o_username",
      "receiver": "r_username",
      "message": "please correct all the errors :)",
      "time": {
        "year": 2015,
        "month": 6,
        "day": 30,
        "hour": 23,
        "minute": 59,
        "second": 60
      },
      "mail": {
        "to": "appleseed@apple.com",
        "subject": "Email Subject Goes Here",
        "html": "<p>...</p>",
        "label": [
          "label1",
          "label2"
        ],
        "deadline": {
          "year": 2015,
          "month": 6,
          "day": 30,
          "hour": 23,
          "minute": 59,
          "second": 60
        },
        "attachments": [
          {
            "title": "photo.jpeg",
            "content_type": "image/jpeg",
            "url": "http://storage.renfei.org/att/mailpro/1/photo.jpeg"
          }
        ]
      }
    }
  ],
  "income": {
    "to": "appleseed@apple.com",
    "subject": "Email Subject Goes Here",
    "html": "<p>...</p>",
    "label": [
      "label1",
      "label2"
    ],
    "deadline": {
      "year": 2015,
      "month": 6,
      "day": 30,
      "hour": 23,
      "minute": 59,
      "second": 60
    },
    "attachments": [
      {
        "title": "photo.jpeg",
        "content_type": "image/jpeg",
        "url": "http://storage.renfei.org/att/mailpro/1/photo.jpeg"
      }
    ]
  },
  "reply": {
    "to": "appleseed@apple.com",
    "subject": "Email Subject Goes Here",
    "html": "<p>...</p>",
    "label": [
      "label1",
      "label2"
    ],
    "deadline": {
      "year": 2015,
      "month": 6,
      "day": 30,
      "hour": 23,
      "minute": 59,
      "second": 60
    },
    "attachments": [
      {
        "title": "photo.jpeg",
        "content_type": "image/jpeg",
        "url": "http://storage.renfei.org/att/mailpro/1/photo.jpeg"
      }
    ]
  }
}
```

#### status 代码

    New: 0,
    Dispatched: 1,
    WaitingForReview: 2,
    WaitingForSend: 3,
    Success: 4,
    PermError: 5,
    TempError: 6

#### operation type 代码

    NotAnOperation: 0,
    Dispatch: 1,
    Redirect: 2,
    SubmitForReview: 3,
    Reject: 4,
    Pass: 5,
    SubmitForSend: 6,
    Retry: 7,
    Abort: 8,
    Send: 9,
    MarkFailed: 10,
    MarkSuccess: 11