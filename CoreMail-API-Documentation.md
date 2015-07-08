<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [用户管理](#%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86)
    - [登录验证](#%E7%99%BB%E5%BD%95%E9%AA%8C%E8%AF%81)
    - [登出](#%E7%99%BB%E5%87%BA)
    - [获取邮件处理人员列表](#%E8%8E%B7%E5%8F%96%E9%82%AE%E4%BB%B6%E5%A4%84%E7%90%86%E4%BA%BA%E5%91%98%E5%88%97%E8%A1%A8)
    - [获取审核专员列表](#%E8%8E%B7%E5%8F%96%E5%AE%A1%E6%A0%B8%E4%B8%93%E5%91%98%E5%88%97%E8%A1%A8)
    - [添加用户](#%E6%B7%BB%E5%8A%A0%E7%94%A8%E6%88%B7)
    - [删除用户](#%E5%88%A0%E9%99%A4%E7%94%A8%E6%88%B7)
    - [修改用户个人信息](#%E4%BF%AE%E6%94%B9%E7%94%A8%E6%88%B7%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF)
    - [拉取用户个人信息](#%E6%8B%89%E5%8F%96%E7%94%A8%E6%88%B7%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF)
    - [常量定义](#%E5%B8%B8%E9%87%8F%E5%AE%9A%E4%B9%89)
      - [user role](#user-role)
      - [user gender](#user-gender)
- [信息提取](#%E4%BF%A1%E6%81%AF%E6%8F%90%E5%8F%96)
    - [获取会话列表](#%E8%8E%B7%E5%8F%96%E4%BC%9A%E8%AF%9D%E5%88%97%E8%A1%A8)
    - [获取会话详情](#%E8%8E%B7%E5%8F%96%E4%BC%9A%E8%AF%9D%E8%AF%A6%E6%83%85)
    - [常量定义](#%E5%B8%B8%E9%87%8F%E5%AE%9A%E4%B9%89-1)
      - [status](#status)
      - [operation type](#operation-type)
- [动作](#%E5%8A%A8%E4%BD%9C)
  - [dispatcher](#dispatcher)
    - [分派邮件](#%E5%88%86%E6%B4%BE%E9%82%AE%E4%BB%B6)
    - [催促邮件](#%E5%82%AC%E4%BF%83%E9%82%AE%E4%BB%B6)
    - [设置标签](#%E8%AE%BE%E7%BD%AE%E6%A0%87%E7%AD%BE)
  - [worker](#worker)
    - [重定向邮件 退回或转发](#%E9%87%8D%E5%AE%9A%E5%90%91%E9%82%AE%E4%BB%B6-%E9%80%80%E5%9B%9E%E6%88%96%E8%BD%AC%E5%8F%91)
    - [标记为已处理](#%E6%A0%87%E8%AE%B0%E4%B8%BA%E5%B7%B2%E5%A4%84%E7%90%86)
    - [提交邮件或撰写新邮件](#%E6%8F%90%E4%BA%A4%E9%82%AE%E4%BB%B6%E6%88%96%E6%92%B0%E5%86%99%E6%96%B0%E9%82%AE%E4%BB%B6)
  - [reviewer](#reviewer)
    - [审核不通过](#%E5%AE%A1%E6%A0%B8%E4%B8%8D%E9%80%9A%E8%BF%87)
    - [审核通过](#%E5%AE%A1%E6%A0%B8%E9%80%9A%E8%BF%87)
  - [系统设置](#%E7%B3%BB%E7%BB%9F%E8%AE%BE%E7%BD%AE)
    - [更新系统设置](#%E6%9B%B4%E6%96%B0%E7%B3%BB%E7%BB%9F%E8%AE%BE%E7%BD%AE)
    - [拉取当前系统设置](#%E6%8B%89%E5%8F%96%E5%BD%93%E5%89%8D%E7%B3%BB%E7%BB%9F%E8%AE%BE%E7%BD%AE)
  - [其他](#%E5%85%B6%E4%BB%96)
    - [上传附件](#%E4%B8%8A%E4%BC%A0%E9%99%84%E4%BB%B6)
    - [下载附件](#%E4%B8%8B%E8%BD%BD%E9%99%84%E4%BB%B6)
- [通用错误消息](#%E9%80%9A%E7%94%A8%E9%94%99%E8%AF%AF%E6%B6%88%E6%81%AF)
    - [成功](#%E6%88%90%E5%8A%9F)
    - [失败](#%E5%A4%B1%E8%B4%A5)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 用户管理

### 登录验证

方法：`POST`
地址：`/api/user/login`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名
password | 密码

##### 返回

`code`为`0`表示登录成功，包含个人信息；否则登录失败

```json
{
  "code": 0,
  "message": "success",
  "name": "Yanghe Liu",
  "gender": 1,
  "role": 1,
  "defaultReviewer": "reviewer1"
}
```

### 登出

方法：`POST`
地址：`/api/user/logout`

##### 参数

不接受任何参数

##### 返回

通用错误返回

### 修改密码

方法：`POST`
地址：`/api/user/password`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名
oldPassword | 旧密码
newPassword | 新密码

##### 返回

通用错误返回

### 获取邮件处理人员列表

方法：`GET`
地址：`/api/user/list_workers`

##### 参数

不接受任何参数

##### 返回

```json
{
  "workers": [
    "user3",
    "user4"
  ]
}
```

### 获取审核专员列表

方法：`GET`
地址：`/api/user/list_reviewers`

##### 参数

不接受任何参数

##### 返回

```json
{
  "reviewers": [
    "user1",
    "user2"
  ]
}
```

### 添加用户

方法：`POST`
地址：`/api/system/user/add`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名
password | 密码
name | 真实姓名
gender | 性别（代码）
role | 角色（代码）
defaultReviewer | 默认审核人用户名，只在 role 为 2 (worker) 时有效

##### 返回（JSON）

通用错误消息返回

### 删除用户

方法：`POST`
地址：`/api/system/user/remove`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名

##### 返回（JSON）

通用错误消息返回

### 修改用户个人信息

方法：`POST`
地址：`/api/system/user/modify`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名
password | 密码
name | 真实姓名
gender | 性别（代码）
role | 角色（代码）
defaultReviewer | 默认审核人用户名，只在 role 为 2 (worker) 时有效

### 拉取用户个人信息

方法：`GET`
地址：`/api/system/user/detail`

##### 参数

参数名称 | 解释
--- | --- 
user | 用户名

##### 返回

```json
{
  "user": "worker1",
  "name": "Yanghe Liu",
  "gender": 1,
  "role": 1,
  "defaultReviewer": "reviewer1"
}
```

##### 返回（JSON）

通用错误消息返回

### 常量定义

#### user role

    System: 0,
    Dispatcher: 1,
    Worker: 2,
    Reviewer: 3

#### user gender

    Unspecified: 0,
    Male: 1,
    Female: 2

# 信息提取

### 获取会话列表

方法：`GET`
地址：`/api/session/get_list`

##### 参数

调用者可以使用以下参数的任意组合来限定筛选结果。

参数名称 | 解释
--- | --- 
status | 会话状态，数值含义见下文
readonly | 是否对处理者只读（如果已被分拣）
isRejected | 是否被拒绝
isRedirected | 是否被转发/退回
last | 本次返回列表的第一个会话的上一个会话的 index 属性（按照 index 降序排序）。可选（省略则从整个列表第1个开始返回）。
limit | 返回会话数量，可选

##### 返回（JSON）

```json
{
  "done": false, //本次返回列表的后面是否还有数据
  "count": 1,
  "sessions": [
    {
      "id": "24468177-C97D-4D87-88F7-CA465B96CE39",
      "index": 10, //新增
      "readonly": false,
      "dispatcher": "d_username",
      "worker": "w_username",
      "reviewer": "reviewer",
      "status": 1,
      "isRejected": false,
      "isRedirected": false,
      "isUrged": false,
      "lastOperation": {
        "type": 2,
        "operator": "o_username",
        "receiver": "r_username",
        "message": "please correct all the errors :)",
        "time": "2015-06-29T10:43:18.897Z",
        "mail": {
          "to": "appleseed@apple.com",
          "subject": "Email Subject Goes Here",
          "html": "<p>...</p>",
          "attachments": [
            {
              "title": "photo.jpeg",
              "id": "93C69219-9E0E-42AC-BE62-612F0EEDFA2F"
            }
          ]
        }
      },
      "income": {
        "subject": "Bugs and Missing Features",
        "from": [
          {
            "address": "ushanbb@gmail.com",
            "name": "Ushan Boyd"
          }
        ],
        "labels": [
        {
          "names:" "Important"
          "color:" "#FF0000"
        },
        {
          "names:" "Invitation"
          "color:" "#FFFF00"
        }
        ],
        "deadline": "2015-06-29T10:43:18.897Z",
        "time": "2015-06-29T10:43:18.897Z"
      }
    }
  ]
}
```

### 获取会话详情

方法：`GET`
地址：`/api/session/get_detail`

##### 参数

参数名称 | 解释
--- | --- 
id |  会话ID

##### 返回（JSON）

```json
{
  "id": "24468177-C97D-4D87-88F7-CA465B96CE39",
  "readonly": false,
  "dispatcher": "d_username",
  "worker": "w_username",
  "reviewer": "reviewer",
  "status": 1,
  "isRejected": false,
  "isRedirected": false,
  "isUrged": false,
  "operations": [
    {
      "type": 2,
      "operator": "o_username",
      "receiver": "r_username",
      "message": "please correct all the errors :)",
      "time": "2015-06-29T10:43:18.897Z",
      "mail": {
        "to": "appleseed@apple.com",
        "subject": "Email Subject Goes Here",
        "html": "<p>...</p>",
        "attachments": [
          {
            "title": "photo.jpeg",
            "id": "93C69219-9E0E-42AC-BE62-612F0EEDFA2F"
          }
        ]
      }
    }
  ],
  "income": {
    "subject": "Bugs and Missing Features",
    "from": [{
      "address": "ushanbb@gmail.com",
      "name": "Ushan Boyd"
    }],
    "labels": [
    {
      "names:" "Important"
      "color:" "#FF0000"
    },
    {
      "names:" "Invitation"
      "color:" "#FFFF00"
    }
  ],
    "deadline": "2015-06-29T10:43:18.897Z",
    "time": "2015-06-29T10:43:18.897Z",
    "subject": "Email Subject Goes Here",
    "html": "<p>...</p>",
    "attachments": [
      {
        "title": "photo.jpeg",
        "id": "93C69219-9E0E-42AC-BE62-612F0EEDFA2F"
      }
    ]
  },
  "reply": {
    "subject": "Email Subject Goes Here",
    "html": "<p>...</p>",
    "time": "2015-06-29T10:43:18.897Z",
    "attachments": [
      {
        "title": "photo.jpeg",
        "id": "93C69219-9E0E-42AC-BE62-612F0EEDFA2F"
      }
    ]
    "from": [{
      "address": "ushanbb@gmail.com",
      "name": "Ushan Boyd"
    }],
    "to": [{
      "address": "ushanbb@gmail.com",
      "name": "Ushan Boyd"
    }]
  }
}
```

### 常量定义

#### status

    New: 0,
    Dispatched: 1,
    WaitingForReview: 2,
    WaitingForSend: 3,
    Success: 4,
    PermError: 5,
    TempError: 6

#### operation type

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

# 动作

## dispatcher

### 分派邮件

方法：`POST`
地址：`/api/action/dispatcher/dispatch`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID
readonly | 只读处理者用户名列表，JSON数组，必须
readreply | 可回复处理者用户列表，JSON数组，必须
deadline | 时限字符串，符合 ISO 8601 规范，如 `2015-07-05T06:43:16.907Z`，没有时限可省略

##### 返回（JSON）

通用错误消息返回

### 催促邮件

方法：`POST`
地址：`/api/action/dispatcher/urge`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID

##### 返回（JSON）

通用错误消息返回

### 更新系统标签类型

方法：`POST`
地址：`/api/action/dispatcher/set_all_labels`

##### 参数

参数名称 | 解释
--- | --- 
labels | labels的数组
name | labels数组中每个元素的key，该标签的名字，字符串
color | labels数组中每个元素的key，标签的颜色，字符串（如#FFFFFF）。可不填，默认为灰色

##### 返回

根据错误信息返回

### 获取标签列表

方法：`GET`
地址：`/api/action/dispatcher/list_labels`

##### 参数

不接受任何参数

##### 返回

```json
{
  "labels": [
    {
      "names:" "Important"
      "color:" "#FF0000"
    },
    {
      "names:" "Invitation"
      "color:" "#FFFF00"
    }
  ]
}
```
### 设置标签

方法：`POST`
地址：`/api/action/dispatcher/set_label`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID
labels | 所有标签，字符串，JSON 数组。如`["label1", "label2"]`

##### 返回（JSON）

通用错误消息返回

## worker

### 重定向邮件 退回或转发

方法：`POST`
地址：`/api/action/worker/redirect`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID
user | 接收对象，省略此参数表示退回到 dispatcher

##### 返回（JSON）

通用错误消息返回

### 标记为已处理

方法：`POST`
地址：`/api/action/worker/pass`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID

##### 返回（JSON）

通用错误消息返回

### 提交邮件或撰写新邮件

方法：`POST`
地址：`/api/action/worker/submit`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID，如为撰写新邮件则省略此参数
recipients | 收件人，字符串，JSON 数组，如 `["a@example.com"]`，如为回复邮件则省略此参数 
subject | 邮件标题
html | 邮件内容，HTML代码
attachments | 附件 ID和文件名，字符串，JSON 数组，如 `["123", "234", "345"]`。附件 ID 通过调用上传附件接口得到
needReview | 是否需要审核，字符串，`true`或`false`
reviewer | 指定审核用户的用户名，字符串

##### 返回（JSON）

通用错误消息返回

## reviewer

### 审核不通过

方法：`POST`
地址：`/api/action/reviewer/reject`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID
message | 审核意见，纯文本

##### 返回（JSON）

通用错误消息返回

### 审核通过

方法：`POST`
地址：`/api/action/reviewer/pass`

##### 参数

参数名称 | 解释
--- | --- 
id | 会话 ID
subject | 邮件标题，如不修改邮件内容则省略
html | 邮件内容，HTML 代码，如不修改邮件内容则省略
attachments | 附件 ID，字符串，JSON 数组，如 `["123", "234", "345"]`。附件 ID 通过调用上传附件接口得到，如不修改邮件内容则省略

##### 返回（JSON）

通用错误消息返回

## 系统设置

### 更新系统设置

方法：`POST`
地址：`/api/system/settings`

##### 参数`jsonencoded`

```json
{
    "mail": {
        "username": "asdf@123.com",
        "password": "asdfasdf",
        "imap": {
            "host": "imap.123.com",
            "port": 993
        },
        "smtp": {
            "host": "smtp.123.com",
            "port": 465
        }
    },
    "sender": {
        "name": "asdf",
        "address": "asdf@123.com"
    }
}
```

##### 返回（JSON）

通用错误消息返回

### 拉取当前系统设置

方法：`GET`
地址：`/api/system/settings`

##### 参数

不接受任何参数

##### 返回（JSON）

```json
{
    "code": 0,
    "message": "success",
    "mail": {
        "username": "asdf@123.com",
        "password": "asdfasdf",
        "imap": {
            "host": "imap.123.com",
            "port": 993
        },
        "smtp": {
            "host": "smtp.123.com",
            "port": 465
        }
    },
    "sender": {
        "name": "asdf",
        "address": "asdf@123.com"
    }
}
```

## 其他

### 上传附件

方法：`POST/multipart`
地址：`/api/attachment/upload`

##### 参数

参数名称 | 解释
--- | --- 
file | 单个或多个文件

##### 返回 (json)
`code`表明是否成功，如果成功`id`为所上传名称为`name`的附件 ID。
 
```json
{
  "code": 0,
  "message": "success",
  "file": {
    "name1": "id1",
    "name2": "id2"
  }
}
```

### 下载附件

方法：`GET`
地址：`/api/attachment/download`

##### 参数

参数名称 | 解释
--- | --- 
id | 附件id

##### 返回（application/octet-stream）

# 通用错误消息

### 成功

```json
{
  "code": 0,
  "message": "Success"
}
```

### 失败

```json
{
  "code": 1,
  "message": "Unauthorized"
}
```