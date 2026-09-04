
# 接口文档 V1.0

## 1. 通用规范

### 1.1 公共请求头 (Header)
所有请求均需在HTTP Header中携带签名（Sign）。

**示例:**
```http
Sign: 64a577a2fb346a54803c618bf57231c3
```

### 1.2 公共响应体
所有响应JSON数据格式如下：

```json
{
  "code": 状态码,
  "msg": "信息描述",
  "data": { }
}
```

### 1.3 签名 (Sign) 生成规则
系统采用共享密钥方式，密钥由业务平台分配。签名生成步骤如下：

1. 将消息体（JSON对象）的所有Key按字母顺序排序。
2. 将排序后的所有Key和Value拼接成字符串，格式如：`secret("key1":"value1","key2":"value2",...)`。
3. 使用UTF-8编码对拼接后的字符串进行MD5加密。
4. 生成32位小写的摘要字符串作为Sign值。

**示例：**
`076127d70949ad6ae65caf97f9ed8ab9`

### 1.4 消息推送
- 业务系统会推送消息给第三方平台，**总共推送1次**。
- 只要第三方平台正常响应（HTTP状态码2xx），业务系统即认为推送成功。
- 业务系统**不会**对响应信息的内容进行校验。

### 1.5 数据格式
- 所有请求和响应数据格式均为 **JSON**。
- 请求头需指定 `Content-Type: application/json` 和 `Accept: application/json`。

---

## 2. 业务接口详情

### 2.1 发起呼叫
- **接口名称**: 发起呼叫
- **接口用途**: 通过接口调用坐席，坐席接通后再呼叫客户。
- **Method**: `GET`
- **请求URL**: `{url}/api/v1/call/exec`

**输入参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| appId | string | 是 | 供应商提供给客户的身份识别号 |
| extNumber | string | 是 | 坐席号 |
| callNumber | string | 是 | 客户号码 |
| disNumber | string | 否 | 主叫号码，由供应商分配 |
| customId | string | 否 | 自定义参数 |
| ts | int | 是 | 当前时间戳，格式如 1682302787 |

**请求示例:**
```json
{
  "appId": "SDQaHXHLBVRYAPUu",
  "extNumber": "100017012",
  "callNumber": "52871212108",
  "customId": "key01-key02-key03-key04-key05-key06",
  "ts": 1687926253
}
```

**输出参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| code | int | 是 | 状态值 |
| data | json | - | 返回数据 |
| msg | string | 是 | 信息描述 |

---

### 2.2 语音通知
- **接口名称**: 语音通知
- **接口用途**: 呼叫客户并播放一段语音。
- **Method**: `GET`
- **请求URL**: `{url}/api/v1/call/play`

**输入参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| appId | string | 是 | 供应商提供给客户的身份识别号 |
| callNumber | string | 是 | 客户号码 |
| disNumber | string | 否 | 主叫号码，由供应商分配 |
| customId | string | 否 | 自定义参数 |
| method | string | 是 | 枚举值：`0` (离线语音) 或 `1` (在线语音) |
| param | string | 是 | 语音文件名称或URL |
| ts | int | 是 | 当前时间戳，格式如 1682302787 |

**请求示例:**
```json
{
  "appId": "SDQaHXHIBVRYAPUu",
  "callNumber": "52871212108",
  "method": "1",
  "param": "voice.wav",
  "customId": "key01-key02-key03-key04-key05-key06",
  "ts": 1687926253
}
```

**成功返回示例:**
```json
{
  "code": 200,
  "data": 0,
  "msg": ""
}
```

**失败返回示例:**
```json
{
  "code": -1,
  "data": 0,
  "msg": ""
}
```

**输出参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| code | int | 是 | 状态值 |
| data | json | - | 返回数据 |
| msg | string | 是 | 详情信息 |

---

### 2.3 监听通话
- **接口名称**: 监听通话
- **接口用途**: 监听当前坐席中的通话。
- **Method**: `GET`
- **请求URL**: `{url}/api/v1/call/hangup` *(注：原文如此，疑似笔误，可能应为 `/api/v1/call/monitor`)*

**输入参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| appId | string | 是 | 供应商提供给客户的身份识别号 |
| extNumber | string | 是 | 监听坐席号码 |
| callNumber | string | 是 | 被监听坐席号码 |
| ts | int | 是 | 当前时间戳，格式如 1682302787 |

**输出参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| code | int | 是 | 状态值 |
| data | json | - | 返回数据 |
| msg | string | 是 | 详情信息 |

---

### 2.4 通话挂断
- **接口名称**: 通话挂断
- **接口用途**: 中断当前通话。
- **Method**: `GET`
- **请求URL**: `{url}/api/v1/call/hangup`

**输入参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| appId | string | 是 | 供应商提供给客户的身份识别号 |
| extNumber | string | 是 | 坐席号码 |
| ts | int | 是 | 当前时间戳，格式如 1682302787 |

**请求示例:**
```json
{
  "appId": "SDQaHXHLBVRYAPUU",
  "extNumber": "100017012",
  "ts": 1687926253
}
```

**成功返回示例:**
```json
{
  "code": 200,
  "data": 0,
  "msg": ""
}
```

**失败返回示例:**
```json
{
  "code": -1,
  "data": 0,
  "msg": ""
}
```

**输出参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| code | int | 是 | 状态值 |
| data | json | - | 返回数据 |
| msg | string | 是 | 详情信息 |

---

### 2.5 录音下载
- **接口名称**: 录音下载
- **接口用途**: 根据通话记录中的文件名下载录音。
- **Method**: `GET`
- **请求URL**: `{url}/api/v1/call/record/download`

**输入参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| appId | string | 是 | 供应商提供给客户的身份识别号 |
| fileName | string | 是 | 录音文件名 |
| ts | int | 是 | 当前时间戳，格式如 1682302787 |

**请求示例:**
```json
{
  "appId": "SDQaHXHLBVRYAPUu",
  "fileName": "black.mp3",
  "ts": 1687926253
}
```

**输出参数:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| code | int | 是 | 状态值 |
| data | json | - | 返回数据 |
| msg | string | 是 | 详情信息 |

---

### 2.6 通话记录回调
- **接口名称**: 通话记录回调
- **接口用途**: 业务系统将通话记录主动推送给客户。
- **Method**: `POST`
- **请求URL**: 客户提供的回调接口URL

**推送数据格式示例:**
```json
{
  "context": "callout",
  "answertime": "",
  "uuid": "5be12d9f-2842-480f-93db-cd0f57272e6b",
  "callmethod": 3,
  "hanguprecalcase": "NO_USER_RESPONSE",
  "disnumber": "562024992348",
  "filename": "20241011180044_10013560005.mp3",
  "fileurl": "",
  "callnumber": "1831234567",
  "customuuid": "101:26",
  "client": "119.8.185.241",
  "hangupcode": "sip:480",
  "serverip": "119.8.185.241",
  "starttime": "2024-10-11 18:00:44",
  "duration": 0,
  "billsec": 0,
  "endtime": "2024-10-11 18:00:44",
  "extnumber": "10013560005"
}
```

**推送参数说明:**

| 参数 | 类型 | 必须 | 解释 |
| :--- | :--- | :--- | :--- |
| extnumber | string | - | 坐席号 |
| disnumber | string | - | 主叫号码 |
| callnumber | string | - | 被叫号码 |
| starttime | datetime | - | 呼叫时间 |
| answertime | datetime | - | 接通时间 |
| endtime | datetime | - | 挂机时间 |
| duration | int | - | 接通等待时长 |
| billsec | int | - | 通话时长 |
| filename | string | - | 录音文件名 |
| serverip | string | - | 系统IP |
| context | string | - | 呼叫方向：`callin`(呼入) / `callout`(呼出) |
| callmethod | string | - | 拨打方式：`2`(手拨) / `3`(接口拨打) |
| uuid | string | - | 通话UUID |
| customuuid | string | - | 客户自定义参数，默认值为 `0` |
| fileurl | string | - | 录音文件下载地址 |
| hangupcode | string | - | 挂机代码 |
| hanguprealcase | string | - | 挂机原因 |
| client | string | - | 客户端地址 |
