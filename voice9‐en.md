

# API Documentation V1.0

## 1. General Specifications

### 1.1 Common Request Header
All requests must carry a signature (`Sign`) in the HTTP Header.

**Example:**
```http
Sign: 64a577a2fb346a54803c618bf57231c3
```

### 1.2 Common Response Body
All response JSON data shall follow the format below:

```json
{
  "code": "Status Code",
  "msg": "Description",
  "data": { }
}
```

### 1.3 Signature (Sign) Generation Rules
The system uses a shared secret key, which is assigned by the business platform. The signature is generated as follows:

1. Sort all keys in the message body (JSON object) in alphabetical order.
2. Concatenate all sorted keys and their corresponding values into a string, in the format: `secret("key1":"value1","key2":"value2",...)`.
3. Encrypt the concatenated string using MD5 with UTF-8 encoding.
4. Generate a 32-character lowercase hexadecimal string as the final `Sign` value.

**Example:**
`076127d70949ad6ae65caf97f9ed8ab9`

### 1.4 Message Push
- The business system will push messages to the third-party platform **exactly once**.
- As long as the third-party platform responds with a normal HTTP status (2xx), the business system considers the push successful.
- The business system **does not** validate the content of the response.

### 1.5 Data Format
- All requests and responses use **JSON** format.
- Headers must specify `Content-Type: application/json` and `Accept: application/json`.

---

## 2. Business Interface Details

### 2.1 Initiate Call
- **Interface Name**: Initiate Call
- **Purpose**: Calls an agent via the API; after the agent answers, the system then calls the customer.
- **Method**: `GET`
- **Request URL**: `{url}/api/v1/call/exec`

**Input Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| appId | string | Yes | Identity number provided by the vendor to the client |
| extNumber | string | Yes | Agent number |
| callNumber | string | Yes | Customer number |
| disNumber | string | No | Caller ID number, assigned by the vendor |
| customId | string | No | Custom parameter |
| ts | int | Yes | Current timestamp, e.g., 1682302787 |

**Request Example:**
```json
{
  "appId": "SDQaHXHLBVRYAPUu",
  "extNumber": "100017012",
  "callNumber": "52871212108",
  "customId": "key01-key02-key03-key04-key05-key06",
  "ts": 1687926253
}
```

**Output Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| code | int | Yes | Status code |
| data | json | - | Return data |
| msg | string | Yes | Description message |

---

### 2.2 Voice Notification
- **Interface Name**: Voice Notification
- **Purpose**: Calls the customer and plays a voice message.
- **Method**: `GET`
- **Request URL**: `{url}/api/v1/call/play`

**Input Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| appId | string | Yes | Identity number provided by the vendor to the client |
| callNumber | string | Yes | Customer number |
| disNumber | string | No | Caller ID number, assigned by the vendor |
| customId | string | No | Custom parameter |
| method | string | Yes | Enum: `0` (offline voice) or `1` (online voice) |
| param | string | Yes | Voice file name or URL |
| ts | int | Yes | Current timestamp, e.g., 1682302787 |

**Request Example:**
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

**Success Response Example:**
```json
{
  "code": 200,
  "data": 0,
  "msg": ""
}
```

**Failure Response Example:**
```json
{
  "code": -1,
  "data": 0,
  "msg": ""
}
```

**Output Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| code | int | Yes | Status code |
| data | json | - | Return data |
| msg | string | Yes | Description message |

---

### 2.3 Monitor Call
- **Interface Name**: Monitor Call
- **Purpose**: Monitors an ongoing call on the specified agent.
- **Method**: `GET`
- **Request URL**: `{url}/api/v1/call/hangup` *(Note: as per the original document; possibly a typo for `/api/v1/call/monitor`)*

**Input Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| appId | string | Yes | Identity number provided by the vendor to the client |
| extNumber | string | Yes | Monitoring agent number |
| callNumber | string | Yes | Monitored agent number |
| ts | int | Yes | Current timestamp, e.g., 1682302787 |

**Output Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| code | int | Yes | Status code |
| data | json | - | Return data |
| msg | string | Yes | Description message |

---

### 2.4 Hang Up Call
- **Interface Name**: Hang Up Call
- **Purpose**: Terminates the current call.
- **Method**: `GET`
- **Request URL**: `{url}/api/v1/call/hangup`

**Input Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| appId | string | Yes | Identity number provided by the vendor to the client |
| extNumber | string | Yes | Agent number |
| ts | int | Yes | Current timestamp, e.g., 1682302787 |

**Request Example:**
```json
{
  "appId": "SDQaHXHLBVRYAPUU",
  "extNumber": "100017012",
  "ts": 1687926253
}
```

**Success Response Example:**
```json
{
  "code": 200,
  "data": 0,
  "msg": ""
}
```

**Failure Response Example:**
```json
{
  "code": -1,
  "data": 0,
  "msg": ""
}
```

**Output Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| code | int | Yes | Status code |
| data | json | - | Return data |
| msg | string | Yes | Description message |

---

### 2.5 Recording Download
- **Interface Name**: Recording Download
- **Purpose**: Downloads a call recording by its file name from the call log.
- **Method**: `GET`
- **Request URL**: `{url}/api/v1/call/record/download`

**Input Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| appId | string | Yes | Identity number provided by the vendor to the client |
| fileName | string | Yes | Recording file name |
| ts | int | Yes | Current timestamp, e.g., 1682302787 |

**Request Example:**
```json
{
  "appId": "SDQaHXHLBVRYAPUu",
  "fileName": "black.mp3",
  "ts": 1687926253
}
```

**Output Parameters:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| code | int | Yes | Status code |
| data | json | - | Return data |
| msg | string | Yes | Description message |

---

### 2.6 Call Record Callback
- **Interface Name**: Call Record Callback
- **Purpose**: The business system actively pushes call records to the client.
- **Method**: `POST`
- **Request URL**: Callback URL provided by the client

**Push Data Format Example:**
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

**Push Parameter Description:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| extnumber | string | - | Agent number |
| disnumber | string | - | Caller ID number |
| callnumber | string | - | Called number |
| starttime | datetime | - | Call start time |
| answertime | datetime | - | Answer time |
| endtime | datetime | - | Hang-up time |
| duration | int | - | Ringing duration (waiting time before answer) |
| billsec | int | - | Call duration (in seconds) |
| filename | string | - | Recording file name |
| serverip | string | - | System IP address |
| context | string | - | Call direction: `callin` (inbound) / `callout` (outbound) |
| callmethod | string | - | Dialing method: `2` (manual) / `3` (API) |
| uuid | string | - | Call UUID |
| customuuid | string | - | Custom parameter; default is `0` |
| fileurl | string | - | Recording file download URL |
| hangupcode | string | - | Hang-up code |
| hanguprealcase | string | - | Hang-up reason |
| client | string | - | Client IP address |