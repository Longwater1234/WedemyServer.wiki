---
title: WedemyServer API v1.0.0
language_tabs:
  - http: HTTP
  - javascript: JavaScript
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="wedemyserver-api">WedemyServer API v1.0.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

WedemyServer API

Base URLs:

* <a href="https://WedemyServer">https://WedemyServer</a>

<h1 id="wedemyserver-api-default">Default</h1>

## addNewObjectives

<a id="opIdaddNewObjectives"></a>

> Code samples

```http
POST https://WedemyServer/objectives/ HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "courseId": 0,
  "objectives": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/objectives/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /objectives/`

*POST objectives/*

> Body parameter

```json
{
  "courseId": 0,
  "objectives": "string"
}
```

<h3 id="addnewobjectives-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ObjectivesDTO](#schemaobjectivesdto)|true|none|

> Example responses

> 200 Response

<h3 id="addnewobjectives-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## getCourseObjectives

<a id="opIdgetCourseObjectives"></a>

> Code samples

```http
GET https://WedemyServer/objectives/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/objectives/course/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /objectives/course/{courseId}`

*GET objectives/course/{courseId}*

<h3 id="getcourseobjectives-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="getcourseobjectives-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getcourseobjectives-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[CourseObjective](#schemacourseobjective)]|false|none|none|
|» id|integer(int32)|false|none|none|
|» course|[Course](#schemacourse)|false|none|none|
|»» id|integer(int32)|false|none|none|
|»» title|string|false|none|none|
|»» subtitle|string|false|none|none|
|»» author|string|false|none|none|
|»» category|string|false|none|none|
|»» rating|[BigDecimal](#schemabigdecimal)|false|none|none|
|»» thumbUrl|string|false|none|none|
|»» price|[BigDecimal](#schemabigdecimal)|false|none|none|
|»» isFeatured|boolean|false|none|none|
|» objective|string|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## getLessonVideoLink

<a id="opIdgetLessonVideoLink"></a>

> Code samples

```http
POST https://WedemyServer/enroll/videolink/builder HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "courseId": 0,
  "lessonId": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/videolink/builder',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /enroll/videolink/builder`

*POST enroll/videolink/builder*

> Body parameter

```json
{
  "courseId": 0,
  "lessonId": "string"
}
```

<h3 id="getlessonvideolink-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[VideoRequest](#schemavideorequest)|true|none|

> Example responses

> 200 Response

<h3 id="getlessonvideolink-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[VideoResponse](#schemavideoresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## updateWatchStatus

<a id="opIdupdateWatchStatus"></a>

> Code samples

```http
POST https://WedemyServer/enroll/watched HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "enrollId": 0,
  "currentLessonId": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/watched',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /enroll/watched`

*POST enroll/watched*

> Body parameter

```json
{
  "enrollId": 0,
  "currentLessonId": "string",
  "courseId": 0
}
```

<h3 id="updatewatchstatus-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[WatchStatus](#schemawatchstatus)|true|none|

> Example responses

> 200 Response

<h3 id="updatewatchstatus-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## checkEnrollStatus

<a id="opIdcheckEnrollStatus"></a>

> Code samples

```http
GET https://WedemyServer/enroll/status/c/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/status/c/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /enroll/status/c/{courseId}`

*GET enroll/status/c/{courseId}*

<h3 id="checkenrollstatus-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="checkenrollstatus-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## getCourseProgress

<a id="opIdgetCourseProgress"></a>

> Code samples

```http
GET https://WedemyServer/enroll/progress/summary HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/progress/summary',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /enroll/progress/summary`

*GET enroll/progress/summary*

> Example responses

> 200 Response

<h3 id="getcourseprogress-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getcourseprogress-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[EnrollmentDTO](#schemaenrollmentdto)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» progress|[BigDecimal](#schemabigdecimal)|false|none|none|
|» title|string|false|none|none|
|» thumbUrl|string|false|none|none|
|» courseId|integer(int32)|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## getAllCourseProgress

<a id="opIdgetAllCourseProgress"></a>

> Code samples

```http
GET https://WedemyServer/enroll/mine HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/mine',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /enroll/mine`

*GET enroll/mine*

<h3 id="getallcourseprogress-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getallcourseprogress-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getallcourseprogress-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[EnrollmentDTO](#schemaenrollmentdto)]|false|none|none|
|» id|integer(int64)|false|none|none|
|» progress|[BigDecimal](#schemabigdecimal)|false|none|none|
|» title|string|false|none|none|
|» thumbUrl|string|false|none|none|
|» courseId|integer(int32)|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## resumeMyCourse

<a id="opIdresumeMyCourse"></a>

> Code samples

```http
GET https://WedemyServer/enroll/resume/c/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/enroll/resume/c/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /enroll/resume/c/{courseId}`

*GET enroll/resume/c/{courseId}*

<h3 id="resumemycourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="resumemycourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## getLessonsByCourseId

<a id="opIdgetLessonsByCourseId"></a>

> Code samples

```http
GET https://WedemyServer/lessons/course/{id} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/lessons/course/{id}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /lessons/course/{id}`

*GET lessons/course/{id}*

<h3 id="getlessonsbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int32)|true|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getlessonsbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Lesson](#schemalesson)|

<aside class="success">
This operation does not require authentication
</aside>

## getAllMyLessonsInEnrollment

<a id="opIdgetAllMyLessonsInEnrollment"></a>

> Code samples

```http
GET https://WedemyServer/lessons/c/{courseId}/e/{enrollId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/lessons/c/{courseId}/e/{enrollId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /lessons/c/{courseId}/e/{enrollId}`

*GET lessons/c/{courseId}/e/{enrollId}*

<h3 id="getallmylessonsinenrollment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|
|enrollId|path|integer(int64)|true|none|

> Example responses

> 200 Response

<h3 id="getallmylessonsinenrollment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getallmylessonsinenrollment-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Map](#schemamap)]|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## getAllMyOwnedItems

<a id="opIdgetAllMyOwnedItems"></a>

> Code samples

```http
GET https://WedemyServer/sales/mine HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/sales/mine',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /sales/mine`

*GET sales/mine*

<h3 id="getallmyowneditems-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getallmyowneditems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SalesDTO](#schemasalesdto)|

<aside class="success">
This operation does not require authentication
</aside>

## getItemsbyTransactionId

<a id="opIdgetItemsbyTransactionId"></a>

> Code samples

```http
GET https://WedemyServer/sales/mine/{transactionId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/sales/mine/{transactionId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /sales/mine/{transactionId}`

*GET sales/mine/{transactionId}*

<h3 id="getitemsbytransactionid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|transactionId|path|string|true|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getitemsbytransactionid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[OrderItemDTO](#schemaorderitemdto)|

<aside class="success">
This operation does not require authentication
</aside>

## addNewUser

<a id="opIdaddNewUser"></a>

> Code samples

```http
POST https://WedemyServer/auth/register HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "confirmPass": "string",
  "createdAt": {}
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/auth/register',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /auth/register`

*POST auth/register*

> Body parameter

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "confirmPass": "string",
  "createdAt": {}
}
```

<h3 id="addnewuser-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[User](#schemauser)|true|none|

> Example responses

> 200 Response

<h3 id="addnewuser-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## getStatusLogin

<a id="opIdgetStatusLogin"></a>

> Code samples

```http
GET https://WedemyServer/auth/status HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/auth/status',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /auth/status`

*GET auth/status*

> Example responses

> 200 Response

<h3 id="getstatuslogin-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## addSingleItem

<a id="opIdaddSingleItem"></a>

> Code samples

```http
POST https://WedemyServer/cart/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/course/{courseId}',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /cart/course/{courseId}`

*POST cart/course/{courseId}*

<h3 id="addsingleitem-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 201 Response

<h3 id="addsingleitem-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## removeCartByCourseId

<a id="opIdremoveCartByCourseId"></a>

> Code samples

```http
DELETE https://WedemyServer/cart/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/course/{courseId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`DELETE /cart/course/{courseId}`

*DELETE cart/course/{courseId}*

<h3 id="removecartbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="removecartbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## checkUserCartItem

<a id="opIdcheckUserCartItem"></a>

> Code samples

```http
GET https://WedemyServer/cart/status/c/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/status/c/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /cart/status/c/{courseId}`

*GET cart/status/c/{courseId}*

<h3 id="checkusercartitem-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="checkusercartitem-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## getAllMyCartItems

<a id="opIdgetAllMyCartItems"></a>

> Code samples

```http
GET https://WedemyServer/cart/mine HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/mine',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /cart/mine`

*GET cart/mine*

<h3 id="getallmycartitems-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getallmycartitems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Course](#schemacourse)|

<aside class="success">
This operation does not require authentication
</aside>

## getMyCartBill

<a id="opIdgetMyCartBill"></a>

> Code samples

```http
GET https://WedemyServer/cart/mine/bill HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/mine/bill',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /cart/mine/bill`

*GET cart/mine/bill*

> Example responses

> 200 Response

<h3 id="getmycartbill-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## countMyCartItems

<a id="opIdcountMyCartItems"></a>

> Code samples

```http
GET https://WedemyServer/cart/mine/count HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/cart/mine/count',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /cart/mine/count`

*GET cart/mine/count*

> Example responses

> 200 Response

<h3 id="countmycartitems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## editMyProfile

<a id="opIdeditMyProfile"></a>

> Code samples

```http
PUT https://WedemyServer/profile/mine HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": {}
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/profile/mine',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`PUT /profile/mine`

*PUT profile/mine*

> Body parameter

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": {}
}
```

<h3 id="editmyprofile-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UserDTO](#schemauserdto)|true|none|

> Example responses

> 200 Response

<h3 id="editmyprofile-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[UserDTO](#schemauserdto)|

<aside class="success">
This operation does not require authentication
</aside>

## getUserById

<a id="opIdgetUserById"></a>

> Code samples

```http
GET https://WedemyServer/profile/mine HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/profile/mine',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /profile/mine`

*GET profile/mine*

> Example responses

> 200 Response

<h3 id="getuserbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[UserDTO](#schemauserdto)|

<aside class="success">
This operation does not require authentication
</aside>

## getUserSummary

<a id="opIdgetUserSummary"></a>

> Code samples

```http
GET https://WedemyServer/profile/summary HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/profile/summary',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /profile/summary`

*GET profile/summary*

> Example responses

> 200 Response

<h3 id="getusersummary-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getusersummary-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[StudentSummary](#schemastudentsummary)]|false|none|none|
|» title|string|false|none|none|
|» value|integer(int64)|false|none|none|
|» subtitle|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|title|JOINED|
|title|COMPLETED|
|title|OWNING|

<aside class="success">
This operation does not require authentication
</aside>

## completePurchase

<a id="opIdcompletePurchase"></a>

> Code samples

```http
POST https://WedemyServer/checkout/complete HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "nonce": "string",
  "totalAmount": {},
  "paymentMethod": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/checkout/complete',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /checkout/complete`

*POST checkout/complete*

> Body parameter

```json
{
  "nonce": "string",
  "totalAmount": {},
  "paymentMethod": "string"
}
```

<h3 id="completepurchase-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CheckoutRequest](#schemacheckoutrequest)|true|none|

> Example responses

> 200 Response

<h3 id="completepurchase-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## getClientToken

<a id="opIdgetClientToken"></a>

> Code samples

```http
GET https://WedemyServer/checkout/token HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/checkout/token',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /checkout/token`

*GET checkout/token*

> Example responses

> 200 Response

<h3 id="getclienttoken-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## editCourseReview

<a id="opIdeditCourseReview"></a>

> Code samples

```http
PUT https://WedemyServer/reviews/id/{id} HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "rating": 0,
  "content": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/reviews/id/{id}',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`PUT /reviews/id/{id}`

*PUT reviews/id/{id}*

> Body parameter

```json
{
  "rating": 0,
  "content": "string",
  "courseId": 0
}
```

<h3 id="editcoursereview-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int32)|true|none|
|body|body|[ReviewRequest](#schemareviewrequest)|true|none|

> Example responses

> 200 Response

<h3 id="editcoursereview-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## addCourseReview

<a id="opIdaddCourseReview"></a>

> Code samples

```http
POST https://WedemyServer/reviews/ HTTP/1.1
Host: wedemyserver
Content-Type: application/json
Accept: */*

```

```javascript
const inputBody = '{
  "rating": 0,
  "content": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'*/*'
};

fetch('https://WedemyServer/reviews/',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /reviews/`

*POST reviews/*

> Body parameter

```json
{
  "rating": 0,
  "content": "string",
  "courseId": 0
}
```

<h3 id="addcoursereview-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ReviewRequest](#schemareviewrequest)|true|none|

> Example responses

> 200 Response

<h3 id="addcoursereview-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## getMyReviewOnCourse

<a id="opIdgetMyReviewOnCourse"></a>

> Code samples

```http
GET https://WedemyServer/reviews/mine/c/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/reviews/mine/c/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /reviews/mine/c/{courseId}`

*GET reviews/mine/c/{courseId}*

<h3 id="getmyreviewoncourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="getmyreviewoncourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Review](#schemareview)|

<aside class="success">
This operation does not require authentication
</aside>

## getCourseReviews

<a id="opIdgetCourseReviews"></a>

> Code samples

```http
GET https://WedemyServer/reviews/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/reviews/course/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /reviews/course/{courseId}`

*GET reviews/course/{courseId}*

<h3 id="getcoursereviews-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|
|page|query|integer(int32)|false|none|
|sortBy|query|string|false|none|

> Example responses

> 200 Response

<h3 id="getcoursereviews-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[ReviewDTO](#schemareviewdto)|

<aside class="success">
This operation does not require authentication
</aside>

## getCourseById

<a id="opIdgetCourseById"></a>

> Code samples

```http
GET https://WedemyServer/courses/id/{id} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/courses/id/{id}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /courses/id/{id}`

*GET courses/id/{id}*

<h3 id="getcoursebyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="getcoursebyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Course](#schemacourse)|

<aside class="success">
This operation does not require authentication
</aside>

## getCoursesByCategory

<a id="opIdgetCoursesByCategory"></a>

> Code samples

```http
GET https://WedemyServer/courses/cat/{category} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/courses/cat/{category}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /courses/cat/{category}`

*GET courses/cat/{category}*

<h3 id="getcoursesbycategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|category|path|string|true|none|

> Example responses

> 200 Response

<h3 id="getcoursesbycategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getcoursesbycategory-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Course](#schemacourse)]|false|none|none|
|» id|integer(int32)|false|none|none|
|» title|string|false|none|none|
|» subtitle|string|false|none|none|
|» author|string|false|none|none|
|» category|string|false|none|none|
|» rating|[BigDecimal](#schemabigdecimal)|false|none|none|
|» thumbUrl|string|false|none|none|
|» price|[BigDecimal](#schemabigdecimal)|false|none|none|
|» isFeatured|boolean|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## getAllTopCourses

<a id="opIdgetAllTopCourses"></a>

> Code samples

```http
GET https://WedemyServer/courses/top HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/courses/top',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /courses/top`

*GET courses/top*

> Example responses

> 200 Response

<h3 id="getalltopcourses-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getalltopcourses-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[Course](#schemacourse)]|false|none|none|
|» id|integer(int32)|false|none|none|
|» title|string|false|none|none|
|» subtitle|string|false|none|none|
|» author|string|false|none|none|
|» category|string|false|none|none|
|» rating|[BigDecimal](#schemabigdecimal)|false|none|none|
|» thumbUrl|string|false|none|none|
|» price|[BigDecimal](#schemabigdecimal)|false|none|none|
|» isFeatured|boolean|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## getCategoryListDistinct

<a id="opIdgetCategoryListDistinct"></a>

> Code samples

```http
GET https://WedemyServer/courses/categories HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/courses/categories',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /courses/categories`

*GET courses/categories*

> Example responses

> 200 Response

<h3 id="getcategorylistdistinct-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getcategorylistdistinct-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[CategoryDTO](#schemacategorydto)]|false|none|none|
|» id|integer(int32)|false|none|none|
|» category|string|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## searchForCourseByTitle

<a id="opIdsearchForCourseByTitle"></a>

> Code samples

```http
GET https://WedemyServer/courses/search HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/courses/search',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /courses/search`

*GET courses/search*

<h3 id="searchforcoursebytitle-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|title|query|string|false|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="searchforcoursebytitle-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Course](#schemacourse)|

<aside class="success">
This operation does not require authentication
</aside>

## addNewWishlist

<a id="opIdaddNewWishlist"></a>

> Code samples

```http
POST https://WedemyServer/wishlist/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/wishlist/course/{courseId}',
{
  method: 'POST',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /wishlist/course/{courseId}`

*POST wishlist/course/{courseId}*

<h3 id="addnewwishlist-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 201 Response

<h3 id="addnewwishlist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## removeWishlistByCourseId

<a id="opIdremoveWishlistByCourseId"></a>

> Code samples

```http
DELETE https://WedemyServer/wishlist/course/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/wishlist/course/{courseId}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`DELETE /wishlist/course/{courseId}`

*DELETE wishlist/course/{courseId}*

<h3 id="removewishlistbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="removewishlistbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="success">
This operation does not require authentication
</aside>

## checkUserLikedCourse

<a id="opIdcheckUserLikedCourse"></a>

> Code samples

```http
GET https://WedemyServer/wishlist/status/c/{courseId} HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/wishlist/status/c/{courseId}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /wishlist/status/c/{courseId}`

*GET wishlist/status/c/{courseId}*

<h3 id="checkuserlikedcourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

<h3 id="checkuserlikedcourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|string|

<aside class="success">
This operation does not require authentication
</aside>

## getMyWishlistPaged

<a id="opIdgetMyWishlistPaged"></a>

> Code samples

```http
GET https://WedemyServer/wishlist/mine HTTP/1.1
Host: wedemyserver
Accept: */*

```

```javascript

const headers = {
  'Accept':'*/*'
};

fetch('https://WedemyServer/wishlist/mine',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`GET /wishlist/mine`

*GET wishlist/mine*

<h3 id="getmywishlistpaged-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

<h3 id="getmywishlistpaged-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Course](#schemacourse)|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_ObjectivesDTO">ObjectivesDTO</h2>
<!-- backwards compatibility -->
<a id="schemaobjectivesdto"></a>
<a id="schema_ObjectivesDTO"></a>
<a id="tocSobjectivesdto"></a>
<a id="tocsobjectivesdto"></a>

```json
{
  "courseId": 0,
  "objectives": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|courseId|integer(int32)|false|none|none|
|objectives|string|false|none|none|

<h2 id="tocS_MyCustomResponse">MyCustomResponse</h2>
<!-- backwards compatibility -->
<a id="schemamycustomresponse"></a>
<a id="schema_MyCustomResponse"></a>
<a id="tocSmycustomresponse"></a>
<a id="tocsmycustomresponse"></a>

```json
{
  "message": "string",
  "success": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|message|string|false|none|none|
|success|boolean|false|none|none|

<h2 id="tocS_BigDecimal">BigDecimal</h2>
<!-- backwards compatibility -->
<a id="schemabigdecimal"></a>
<a id="schema_BigDecimal"></a>
<a id="tocSbigdecimal"></a>
<a id="tocsbigdecimal"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_Course">Course</h2>
<!-- backwards compatibility -->
<a id="schemacourse"></a>
<a id="schema_Course"></a>
<a id="tocScourse"></a>
<a id="tocscourse"></a>

```json
{
  "id": 0,
  "title": "string",
  "subtitle": "string",
  "author": "string",
  "category": "string",
  "rating": {},
  "thumbUrl": "string",
  "price": {},
  "isFeatured": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|title|string|false|none|none|
|subtitle|string|false|none|none|
|author|string|false|none|none|
|category|string|false|none|none|
|rating|[BigDecimal](#schemabigdecimal)|false|none|none|
|thumbUrl|string|false|none|none|
|price|[BigDecimal](#schemabigdecimal)|false|none|none|
|isFeatured|boolean|false|none|none|

<h2 id="tocS_CourseObjective">CourseObjective</h2>
<!-- backwards compatibility -->
<a id="schemacourseobjective"></a>
<a id="schema_CourseObjective"></a>
<a id="tocScourseobjective"></a>
<a id="tocscourseobjective"></a>

```json
{
  "id": 0,
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": {},
    "thumbUrl": "string",
    "price": {},
    "isFeatured": true
  },
  "objective": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|course|[Course](#schemacourse)|false|none|none|
|objective|string|false|none|none|

<h2 id="tocS_VideoRequest">VideoRequest</h2>
<!-- backwards compatibility -->
<a id="schemavideorequest"></a>
<a id="schema_VideoRequest"></a>
<a id="tocSvideorequest"></a>
<a id="tocsvideorequest"></a>

```json
{
  "courseId": 0,
  "lessonId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|courseId|integer(int32)|false|none|none|
|lessonId|string|false|none|none|

<h2 id="tocS_Lesson">Lesson</h2>
<!-- backwards compatibility -->
<a id="schemalesson"></a>
<a id="schema_Lesson"></a>
<a id="tocSlesson"></a>
<a id="tocslesson"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "lessonName": "string",
  "videokey": "string",
  "lengthSeconds": 0,
  "position": 0,
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": {},
    "thumbUrl": "string",
    "price": {},
    "isFeatured": true
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|false|none|none|
|lessonName|string|false|none|none|
|videokey|string|false|none|none|
|lengthSeconds|integer(int32)|false|none|none|
|position|integer(int32)|false|none|none|
|course|[Course](#schemacourse)|false|none|none|

<h2 id="tocS_VideoResponse">VideoResponse</h2>
<!-- backwards compatibility -->
<a id="schemavideoresponse"></a>
<a id="schema_VideoResponse"></a>
<a id="tocSvideoresponse"></a>
<a id="tocsvideoresponse"></a>

```json
{
  "enrollId": 0,
  "lesson": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "lessonName": "string",
    "videokey": "string",
    "lengthSeconds": 0,
    "position": 0,
    "course": {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": {},
      "thumbUrl": "string",
      "price": {},
      "isFeatured": true
    }
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|enrollId|integer(int64)|false|none|none|
|lesson|[Lesson](#schemalesson)|false|none|none|

<h2 id="tocS_WatchStatus">WatchStatus</h2>
<!-- backwards compatibility -->
<a id="schemawatchstatus"></a>
<a id="schema_WatchStatus"></a>
<a id="tocSwatchstatus"></a>
<a id="tocswatchstatus"></a>

```json
{
  "enrollId": 0,
  "currentLessonId": "string",
  "courseId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|enrollId|integer(int64)|false|none|none|
|currentLessonId|string|false|none|none|
|courseId|integer(int32)|false|none|none|

<h2 id="tocS_EnrollmentDTO">EnrollmentDTO</h2>
<!-- backwards compatibility -->
<a id="schemaenrollmentdto"></a>
<a id="schema_EnrollmentDTO"></a>
<a id="tocSenrollmentdto"></a>
<a id="tocsenrollmentdto"></a>

```json
{
  "id": 0,
  "progress": {},
  "title": "string",
  "thumbUrl": "string",
  "courseId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|progress|[BigDecimal](#schemabigdecimal)|false|none|none|
|title|string|false|none|none|
|thumbUrl|string|false|none|none|
|courseId|integer(int32)|false|none|none|

<h2 id="tocS_Map">Map</h2>
<!-- backwards compatibility -->
<a id="schemamap"></a>
<a id="schema_Map"></a>
<a id="tocSmap"></a>
<a id="tocsmap"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_Instant">Instant</h2>
<!-- backwards compatibility -->
<a id="schemainstant"></a>
<a id="schema_Instant"></a>
<a id="tocSinstant"></a>
<a id="tocsinstant"></a>

```json
{}

```

### Properties

*None*

<h2 id="tocS_SalesDTO">SalesDTO</h2>
<!-- backwards compatibility -->
<a id="schemasalesdto"></a>
<a id="schema_SalesDTO"></a>
<a id="tocSsalesdto"></a>
<a id="tocssalesdto"></a>

```json
{
  "transactionId": "string",
  "createdAt": {},
  "paymentMethod": "string",
  "totalPaid": {},
  "numOfItems": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|transactionId|string|false|none|none|
|createdAt|[Instant](#schemainstant)|false|none|none|
|paymentMethod|string|false|none|none|
|totalPaid|[BigDecimal](#schemabigdecimal)|false|none|none|
|numOfItems|integer(int64)|false|none|none|

<h2 id="tocS_OrderItemDTO">OrderItemDTO</h2>
<!-- backwards compatibility -->
<a id="schemaorderitemdto"></a>
<a id="schema_OrderItemDTO"></a>
<a id="tocSorderitemdto"></a>
<a id="tocsorderitemdto"></a>

```json
{
  "id": 0,
  "title": "string",
  "price": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|title|string|false|none|none|
|price|[BigDecimal](#schemabigdecimal)|false|none|none|

<h2 id="tocS_User">User</h2>
<!-- backwards compatibility -->
<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "confirmPass": "string",
  "createdAt": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|fullname|string|false|none|none|
|email|string|false|none|none|
|confirmPass|string|false|none|none|
|createdAt|[Instant](#schemainstant)|false|none|none|

<h2 id="tocS_UserDTO">UserDTO</h2>
<!-- backwards compatibility -->
<a id="schemauserdto"></a>
<a id="schema_UserDTO"></a>
<a id="tocSuserdto"></a>
<a id="tocsuserdto"></a>

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|fullname|string|false|none|none|
|email|string|false|none|none|
|createdAt|[Instant](#schemainstant)|false|none|none|

<h2 id="tocS_StudentSummary">StudentSummary</h2>
<!-- backwards compatibility -->
<a id="schemastudentsummary"></a>
<a id="schema_StudentSummary"></a>
<a id="tocSstudentsummary"></a>
<a id="tocsstudentsummary"></a>

```json
{
  "title": "JOINED",
  "value": 0,
  "subtitle": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|false|none|none|
|value|integer(int64)|false|none|none|
|subtitle|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|title|JOINED|
|title|COMPLETED|
|title|OWNING|

<h2 id="tocS_CheckoutRequest">CheckoutRequest</h2>
<!-- backwards compatibility -->
<a id="schemacheckoutrequest"></a>
<a id="schema_CheckoutRequest"></a>
<a id="tocScheckoutrequest"></a>
<a id="tocscheckoutrequest"></a>

```json
{
  "nonce": "string",
  "totalAmount": {},
  "paymentMethod": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nonce|string|false|none|none|
|totalAmount|[BigDecimal](#schemabigdecimal)|false|none|none|
|paymentMethod|string|false|none|none|

<h2 id="tocS_ReviewRequest">ReviewRequest</h2>
<!-- backwards compatibility -->
<a id="schemareviewrequest"></a>
<a id="schema_ReviewRequest"></a>
<a id="tocSreviewrequest"></a>
<a id="tocsreviewrequest"></a>

```json
{
  "rating": 0,
  "content": "string",
  "courseId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rating|integer(int32)|false|none|none|
|content|string|false|none|none|
|courseId|integer(int32)|false|none|none|

<h2 id="tocS_Review">Review</h2>
<!-- backwards compatibility -->
<a id="schemareview"></a>
<a id="schema_Review"></a>
<a id="tocSreview"></a>
<a id="tocsreview"></a>

```json
{
  "id": 0,
  "rating": 0,
  "content": "string",
  "user": {
    "id": 0,
    "fullname": "string",
    "email": "string",
    "confirmPass": "string",
    "createdAt": {}
  },
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": {},
    "thumbUrl": "string",
    "price": {},
    "isFeatured": true
  },
  "createdAt": {},
  "updatedAt": {}
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|rating|integer(int32)|false|none|none|
|content|string|false|none|none|
|user|[User](#schemauser)|false|none|none|
|course|[Course](#schemacourse)|false|none|none|
|createdAt|[Instant](#schemainstant)|false|none|none|
|updatedAt|[Instant](#schemainstant)|false|none|none|

<h2 id="tocS_ReviewDTO">ReviewDTO</h2>
<!-- backwards compatibility -->
<a id="schemareviewdto"></a>
<a id="schema_ReviewDTO"></a>
<a id="tocSreviewdto"></a>
<a id="tocsreviewdto"></a>

```json
{
  "id": 0,
  "content": "string",
  "rating": 0,
  "updatedAt": {},
  "fullname": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|content|string|false|none|none|
|rating|integer(int32)|false|none|none|
|updatedAt|[Instant](#schemainstant)|false|none|none|
|fullname|string|false|none|none|

<h2 id="tocS_CategoryDTO">CategoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemacategorydto"></a>
<a id="schema_CategoryDTO"></a>
<a id="tocScategorydto"></a>
<a id="tocscategorydto"></a>

```json
{
  "id": 0,
  "category": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|category|string|false|none|none|

