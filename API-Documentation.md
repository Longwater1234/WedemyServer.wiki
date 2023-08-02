---
title: Wedemy Server v1.2.0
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

<h1 id="wedemy-server">Wedemy Server v1.2.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

Base URLs:

* <a href="http://localhost:9000">http://localhost:9000</a>

# Authentication

* API Key (sessionKey)
    - Parameter Name: **X-AUTH-TOKEN**, in: header. 

* API Key (cookieAuth)
    - Parameter Name: **WD_SESSION**, in: cookie. 

<h1 id="wedemy-server-review-controller">review-controller</h1>

## editCourseReview

<a id="opIdeditCourseReview"></a>

> Code samples

```http
PUT http://localhost:9000/reviews/id/{id} HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "rating": 1,
  "content": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/reviews/id/{id}',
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

> Body parameter

```json
{
  "rating": 1,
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

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="editcoursereview-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## addCourseReview

<a id="opIdaddCourseReview"></a>

> Code samples

```http
POST http://localhost:9000/reviews/ HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "rating": 1,
  "content": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/reviews/',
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

> Body parameter

```json
{
  "rating": 1,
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

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="addcoursereview-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getMyReviewOnCourse

<a id="opIdgetMyReviewOnCourse"></a>

> Code samples

```http
GET http://localhost:9000/reviews/mine/c/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/reviews/mine/c/{courseId}',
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

<h3 id="getmyreviewoncourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "rating": 5,
  "content": "string",
  "user": {
    "id": 0,
    "fullname": "string",
    "email": "string",
    "createdAt": "2019-08-24T14:15:22Z"
  },
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
    "isFeatured": true
  },
  "createdAt": "2019-08-24T14:15:22Z",
  "updatedAt": "2019-08-24T14:15:22Z"
}
```

<h3 id="getmyreviewoncourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Review](#schemareview)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getCourseReviews

<a id="opIdgetCourseReviews"></a>

> Code samples

```http
GET http://localhost:9000/reviews/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/reviews/course/{courseId}',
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

<h3 id="getcoursereviews-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|
|sortBy|query|string|false|none|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "content": "string",
      "rating": 0,
      "updatedAt": "2019-08-24T14:15:22Z",
      "fullname": "string"
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getcoursereviews-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SliceReviewDTO](#schemaslicereviewdto)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="wedemy-server-profile-controller">profile-controller</h1>

## getUserById

<a id="opIdgetUserById"></a>

> Code samples

```http
GET http://localhost:9000/profile/mine HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/profile/mine',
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

> Example responses

> 200 Response

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": "2019-08-24T14:15:22Z"
}
```

<h3 id="getuserbyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[UserDTO](#schemauserdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## editMyProfile

<a id="opIdeditMyProfile"></a>

> Code samples

```http
PUT http://localhost:9000/profile/mine HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": "2019-08-24T14:15:22Z"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/profile/mine',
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

> Body parameter

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": "2019-08-24T14:15:22Z"
}
```

<h3 id="editmyprofile-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UserDTO](#schemauserdto)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "fullname": "string",
  "email": "string",
  "createdAt": "2019-08-24T14:15:22Z"
}
```

<h3 id="editmyprofile-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[UserDTO](#schemauserdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getUserSummary

<a id="opIdgetUserSummary"></a>

> Code samples

```http
GET http://localhost:9000/profile/summary HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/profile/summary',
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

> Example responses

> 200 Response

```json
[
  {
    "title": "JOINED",
    "value": 0,
    "subtitle": "string"
  }
]
```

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

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-wishlist-controller">wishlist-controller</h1>

## addNewWishlist

<a id="opIdaddNewWishlist"></a>

> Code samples

```http
POST http://localhost:9000/wishlist/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/wishlist/course/{courseId}',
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

<h3 id="addnewwishlist-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 201 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="addnewwishlist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## removeWishlistByCourseId

<a id="opIdremoveWishlistByCourseId"></a>

> Code samples

```http
DELETE http://localhost:9000/wishlist/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/wishlist/course/{courseId}',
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

<h3 id="removewishlistbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="removewishlistbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## checkUserLikedCourse

<a id="opIdcheckUserLikedCourse"></a>

> Code samples

```http
GET http://localhost:9000/wishlist/status/c/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/wishlist/status/c/{courseId}',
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

<h3 id="checkuserlikedcourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "property1": true,
  "property2": true
}
```

<h3 id="checkuserlikedcourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="checkuserlikedcourse-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|boolean|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getMyWishlistPaged

<a id="opIdgetMyWishlistPaged"></a>

> Code samples

```http
GET http://localhost:9000/wishlist/mine HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/wishlist/mine',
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

<h3 id="getmywishlistpaged-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "totalElements": 0,
  "totalPages": 0,
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getmywishlistpaged-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[PageCourse](#schemapagecourse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-objectives-controller">objectives-controller</h1>

## addNewObjectives

<a id="opIdaddNewObjectives"></a>

> Code samples

```http
POST http://localhost:9000/objectives/ HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "courseId": 0,
  "objectives": [
    "string"
  ]
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/objectives/',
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

> Body parameter

```json
{
  "courseId": 0,
  "objectives": [
    "string"
  ]
}
```

<h3 id="addnewobjectives-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ObjectivesDTO](#schemaobjectivesdto)|true|none|

> Example responses

> 200 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="addnewobjectives-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getCourseObjectives

<a id="opIdgetCourseObjectives"></a>

> Code samples

```http
GET http://localhost:9000/objectives/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/objectives/course/{courseId}',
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

<h3 id="getcourseobjectives-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "course": {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    },
    "objective": "string"
  }
]
```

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
|»» title|string|true|none|none|
|»» subtitle|string|false|none|none|
|»» author|string|true|none|none|
|»» category|string|true|none|none|
|»» rating|number|false|read-only|none|
|»» thumbUrl|string|true|none|none|
|»» price|number|true|none|none|
|»» isFeatured|boolean|false|none|none|
|» objective|string|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="wedemy-server-logout-controller">logout-controller</h1>

## logout

<a id="opIdlogout"></a>

> Code samples

```http
POST http://localhost:9000/logout HTTP/1.1
Host: localhost:9000

```

```javascript

const headers = {
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/logout',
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

`POST /logout`

<h3 id="logout-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-enrollment-controller">enrollment-controller</h1>

## updateWatchStatus

<a id="opIdupdateWatchStatus"></a>

> Code samples

```http
POST http://localhost:9000/enroll/watched HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "enrollId": 0,
  "currentLessonId": "string",
  "courseId": 0
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/watched',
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

```json
{
  "property1": "string",
  "property2": "string"
}
```

<h3 id="updatewatchstatus-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="updatewatchstatus-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|string|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getLessonVideoLink

<a id="opIdgetLessonVideoLink"></a>

> Code samples

```http
POST http://localhost:9000/enroll/videolink/builder HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "courseId": 0,
  "lessonId": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/videolink/builder',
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

```json
{
  "enrollId": 0,
  "lesson": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "lessonName": "string",
    "videokey": "string",
    "lengthSeconds": "string",
    "position": 0,
    "course": {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  }
}
```

<h3 id="getlessonvideolink-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[VideoResponse](#schemavideoresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## checkEnrollStatus

<a id="opIdcheckEnrollStatus"></a>

> Code samples

```http
GET http://localhost:9000/enroll/status/c/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/status/c/{courseId}',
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

<h3 id="checkenrollstatus-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "property1": true,
  "property2": true
}
```

<h3 id="checkenrollstatus-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="checkenrollstatus-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|boolean|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## resumeMyCourse

<a id="opIdresumeMyCourse"></a>

> Code samples

```http
GET http://localhost:9000/enroll/resume/c/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/resume/c/{courseId}',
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

<h3 id="resumemycourse-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "property1": "string",
  "property2": "string"
}
```

<h3 id="resumemycourse-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="resumemycourse-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|string|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getCourseProgress

<a id="opIdgetCourseProgress"></a>

> Code samples

```http
GET http://localhost:9000/enroll/progress/summary HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/progress/summary',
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

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "progress": 0,
    "title": "string",
    "thumbUrl": "string",
    "courseId": 0
  }
]
```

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
|» progress|number|false|none|none|
|» title|string|false|none|none|
|» thumbUrl|string|false|none|none|
|» courseId|integer(int32)|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getAllCourseProgress

<a id="opIdgetAllCourseProgress"></a>

> Code samples

```http
GET http://localhost:9000/enroll/mine HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/enroll/mine',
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

<h3 id="getallcourseprogress-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "progress": 0,
    "title": "string",
    "thumbUrl": "string",
    "courseId": 0
  }
]
```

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
|» progress|number|false|none|none|
|» title|string|false|none|none|
|» thumbUrl|string|false|none|none|
|» courseId|integer(int32)|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-checkout-controller">checkout-controller</h1>

## completePurchase

<a id="opIdcompletePurchase"></a>

> Code samples

```http
POST http://localhost:9000/checkout/complete HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "nonce": "string",
  "totalAmount": 1,
  "paymentMethod": "string"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/checkout/complete',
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

> Body parameter

```json
{
  "nonce": "string",
  "totalAmount": 1,
  "paymentMethod": "string"
}
```

<h3 id="completepurchase-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CheckoutRequest](#schemacheckoutrequest)|true|none|

> Example responses

> 200 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="completepurchase-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getClientToken

<a id="opIdgetClientToken"></a>

> Code samples

```http
GET http://localhost:9000/checkout/token HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/checkout/token',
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

> Example responses

> 200 Response

```json
{
  "property1": "string",
  "property2": "string"
}
```

<h3 id="getclienttoken-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getclienttoken-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|string|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-cart-controller">cart-controller</h1>

## addSingleItem

<a id="opIdaddSingleItem"></a>

> Code samples

```http
POST http://localhost:9000/cart/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/course/{courseId}',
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

<h3 id="addsingleitem-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 201 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="addsingleitem-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|Created|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## removeCartByCourseId

<a id="opIdremoveCartByCourseId"></a>

> Code samples

```http
DELETE http://localhost:9000/cart/course/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/course/{courseId}',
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

<h3 id="removecartbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "message": "string",
  "success": true
}
```

<h3 id="removecartbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[MyCustomResponse](#schemamycustomresponse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## checkUserCartItem

<a id="opIdcheckUserCartItem"></a>

> Code samples

```http
GET http://localhost:9000/cart/status/c/{courseId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/status/c/{courseId}',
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

<h3 id="checkusercartitem-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "property1": true,
  "property2": true
}
```

<h3 id="checkusercartitem-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="checkusercartitem-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|boolean|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getAllMyCartItems

<a id="opIdgetAllMyCartItems"></a>

> Code samples

```http
GET http://localhost:9000/cart/mine HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/mine',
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

<h3 id="getallmycartitems-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "totalElements": 0,
  "totalPages": 0,
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getallmycartitems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[PageCourse](#schemapagecourse)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## countMyCartItems

<a id="opIdcountMyCartItems"></a>

> Code samples

```http
GET http://localhost:9000/cart/mine/count HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/mine/count',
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

> Example responses

> 200 Response

```json
{
  "property1": 0,
  "property2": 0
}
```

<h3 id="countmycartitems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="countmycartitems-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|integer(int64)|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getMyCartBill

<a id="opIdgetMyCartBill"></a>

> Code samples

```http
GET http://localhost:9000/cart/mine/bill HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/cart/mine/bill',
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

> Example responses

> 200 Response

```json
{
  "property1": 0,
  "property2": 0
}
```

<h3 id="getmycartbill-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getmycartbill-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|number|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-auth-controller">auth-controller</h1>

## addNewUser

<a id="opIdaddNewUser"></a>

> Code samples

```http
POST http://localhost:9000/auth/register HTTP/1.1
Host: localhost:9000
Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "fullname": "string",
  "email": "string",
  "password": "string",
  "confirmPass": "stringst"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('http://localhost:9000/auth/register',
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

> Body parameter

```json
{
  "fullname": "string",
  "email": "string",
  "password": "string",
  "confirmPass": "stringst"
}
```

<h3 id="addnewuser-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[User](#schemauser)|true|none|

> Example responses

> 200 Response

```json
{
  "message": "string",
  "success": true
}
```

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
GET http://localhost:9000/auth/status HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/auth/status',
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

> Example responses

> 200 Response

```json
{
  "property1": {},
  "property2": {}
}
```

<h3 id="getstatuslogin-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getstatuslogin-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» **additionalProperties**|object|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="wedemy-server-sales-controller">sales-controller</h1>

## getAllMyOwnedItems

<a id="opIdgetAllMyOwnedItems"></a>

> Code samples

```http
GET http://localhost:9000/sales/mine HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/sales/mine',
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

<h3 id="getallmyowneditems-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "size": 0,
  "content": [
    {
      "transactionId": "string",
      "createdAt": "2019-08-24T14:15:22Z",
      "paymentMethod": "string",
      "totalPaid": 0,
      "numOfItems": 0
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getallmyowneditems-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SliceSalesDTO](#schemaslicesalesdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

## getItemsbyTransactionId

<a id="opIdgetItemsbyTransactionId"></a>

> Code samples

```http
GET http://localhost:9000/sales/mine/{transactionId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/sales/mine/{transactionId}',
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

<h3 id="getitemsbytransactionid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|transactionId|path|string|true|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "price": 0
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getitemsbytransactionid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SliceOrderItemDTO](#schemasliceorderitemdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-lesson-controller">lesson-controller</h1>

## getLessonsByCourseId

<a id="opIdgetLessonsByCourseId"></a>

> Code samples

```http
GET http://localhost:9000/lessons/course/{id} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/lessons/course/{id}',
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

<h3 id="getlessonsbycourseid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int32)|true|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "size": 0,
  "content": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "lessonName": "string",
      "videokey": "string",
      "lengthSeconds": "string",
      "position": 0,
      "course": {
        "id": 0,
        "title": "string",
        "subtitle": "string",
        "author": "string",
        "category": "string",
        "rating": 0,
        "thumbUrl": "string",
        "price": 1,
        "isFeatured": true
      }
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="getlessonsbycourseid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SliceLesson](#schemaslicelesson)|

<aside class="success">
This operation does not require authentication
</aside>

## getMyLessonsInEnrollment

<a id="opIdgetMyLessonsInEnrollment"></a>

> Code samples

```http
GET http://localhost:9000/lessons/c/{courseId}/e/{enrollId} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json',
  'X-AUTH-TOKEN':'API_KEY'
};

fetch('http://localhost:9000/lessons/c/{courseId}/e/{enrollId}',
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

<h3 id="getmylessonsinenrollment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|courseId|path|integer(int32)|true|none|
|enrollId|path|integer(int64)|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": "string",
    "lessonName": "string",
    "position": 0,
    "isWatched": true,
    "videoTime": 0
  }
]
```

<h3 id="getmylessonsinenrollment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="getmylessonsinenrollment-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[LessonDTO](#schemalessondto)]|false|none|none|
|» id|string|false|none|none|
|» lessonName|string|false|none|none|
|» position|integer(int32)|false|none|none|
|» isWatched|boolean|false|none|none|
|» videoTime|integer(int32)|false|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
sessionKey, cookieAuth
</aside>

<h1 id="wedemy-server-course-controller">course-controller</h1>

## getAllTopCourses

<a id="opIdgetAllTopCourses"></a>

> Code samples

```http
GET http://localhost:9000/courses/top HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/courses/top',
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

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
    "isFeatured": true
  }
]
```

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
|» title|string|true|none|none|
|» subtitle|string|false|none|none|
|» author|string|true|none|none|
|» category|string|true|none|none|
|» rating|number|false|read-only|none|
|» thumbUrl|string|true|none|none|
|» price|number|true|none|none|
|» isFeatured|boolean|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

## searchForCourseByTitle

<a id="opIdsearchForCourseByTitle"></a>

> Code samples

```http
GET http://localhost:9000/courses/search?title= HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/courses/search?title=',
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

<h3 id="searchforcoursebytitle-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|title|query|string|true|none|
|page|query|integer(int32)|false|none|

> Example responses

> 200 Response

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}
```

<h3 id="searchforcoursebytitle-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[SliceCourse](#schemaslicecourse)|

<aside class="success">
This operation does not require authentication
</aside>

## getCourseById

<a id="opIdgetCourseById"></a>

> Code samples

```http
GET http://localhost:9000/courses/id/{id} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/courses/id/{id}',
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

<h3 id="getcoursebyid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|integer(int32)|true|none|

> Example responses

> 200 Response

```json
{
  "id": 0,
  "title": "string",
  "subtitle": "string",
  "author": "string",
  "category": "string",
  "rating": 0,
  "thumbUrl": "string",
  "price": 1,
  "isFeatured": true
}
```

<h3 id="getcoursebyid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[Course](#schemacourse)|

<aside class="success">
This operation does not require authentication
</aside>

## getCategoryListDistinct

<a id="opIdgetCategoryListDistinct"></a>

> Code samples

```http
GET http://localhost:9000/courses/categories HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/courses/categories',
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

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "category": "string"
  }
]
```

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

## getCoursesByCategory

<a id="opIdgetCoursesByCategory"></a>

> Code samples

```http
GET http://localhost:9000/courses/cat/{category} HTTP/1.1
Host: localhost:9000
Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('http://localhost:9000/courses/cat/{category}',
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

<h3 id="getcoursesbycategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|category|path|string|true|none|

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
    "isFeatured": true
  }
]
```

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
|» title|string|true|none|none|
|» subtitle|string|false|none|none|
|» author|string|true|none|none|
|» category|string|true|none|none|
|» rating|number|false|read-only|none|
|» thumbUrl|string|true|none|none|
|» price|number|true|none|none|
|» isFeatured|boolean|false|none|none|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="wedemy-server-login-endpoint">login-endpoint</h1>

## post__auth_login

> Code samples

```http
POST http://localhost:9000/auth/login HTTP/1.1
Host: localhost:9000
Content-Type: application/json

```

```javascript
const inputBody = '{
  "username": "string",
  "password": "string"
}';
const headers = {
  'Content-Type':'application/json'
};

fetch('http://localhost:9000/auth/login',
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

`POST /auth/login`

> Body parameter

```json
{
  "username": "string",
  "password": "string"
}
```

<h3 id="post__auth_login-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» username|body|string|false|none|
|» password|body|string|false|none|

<h3 id="post__auth_login-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|Forbidden|None|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_ReviewRequest">ReviewRequest</h2>
<!-- backwards compatibility -->
<a id="schemareviewrequest"></a>
<a id="schema_ReviewRequest"></a>
<a id="tocSreviewrequest"></a>
<a id="tocsreviewrequest"></a>

```json
{
  "rating": 1,
  "content": "string",
  "courseId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rating|integer(int32)|true|none|none|
|content|string|true|none|none|
|courseId|integer(int32)|true|none|none|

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
  "createdAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|fullname|string|false|none|none|
|email|string|false|none|none|
|createdAt|string(date-time)|false|none|none|

<h2 id="tocS_ObjectivesDTO">ObjectivesDTO</h2>
<!-- backwards compatibility -->
<a id="schemaobjectivesdto"></a>
<a id="schema_ObjectivesDTO"></a>
<a id="tocSobjectivesdto"></a>
<a id="tocsobjectivesdto"></a>

```json
{
  "courseId": 0,
  "objectives": [
    "string"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|courseId|integer(int32)|true|none|none|
|objectives|[string]|true|none|none|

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
|enrollId|integer(int64)|true|none|none|
|currentLessonId|string|true|none|none|
|courseId|integer(int32)|true|none|none|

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
|courseId|integer(int32)|true|none|none|
|lessonId|string|true|none|none|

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
  "rating": 0,
  "thumbUrl": "string",
  "price": 1,
  "isFeatured": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|title|string|true|none|none|
|subtitle|string|false|none|none|
|author|string|true|none|none|
|category|string|true|none|none|
|rating|number|false|read-only|none|
|thumbUrl|string|true|none|none|
|price|number|true|none|none|
|isFeatured|boolean|false|none|none|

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
  "lengthSeconds": "string",
  "position": 0,
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
    "isFeatured": true
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|false|none|none|
|lessonName|string|true|none|none|
|videokey|string|true|none|none|
|lengthSeconds|string|true|none|none|
|position|integer(int32)|true|none|none|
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
    "lengthSeconds": "string",
    "position": 0,
    "course": {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|enrollId|integer(int64)|true|none|none|
|lesson|[Lesson](#schemalesson)|true|none|none|

<h2 id="tocS_CheckoutRequest">CheckoutRequest</h2>
<!-- backwards compatibility -->
<a id="schemacheckoutrequest"></a>
<a id="schema_CheckoutRequest"></a>
<a id="tocScheckoutrequest"></a>
<a id="tocscheckoutrequest"></a>

```json
{
  "nonce": "string",
  "totalAmount": 1,
  "paymentMethod": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nonce|string|true|none|none|
|totalAmount|number|true|none|none|
|paymentMethod|string|true|none|none|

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
  "password": "string",
  "confirmPass": "stringst",
  "createdAt": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|read-only|none|
|fullname|string|true|none|none|
|email|string|true|none|none|
|password|string|false|write-only|none|
|confirmPass|string|true|write-only|none|
|createdAt|string(date-time)|false|read-only|none|

<h2 id="tocS_PageCourse">PageCourse</h2>
<!-- backwards compatibility -->
<a id="schemapagecourse"></a>
<a id="schema_PageCourse"></a>
<a id="tocSpagecourse"></a>
<a id="tocspagecourse"></a>

```json
{
  "totalElements": 0,
  "totalPages": 0,
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|totalElements|integer(int64)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|size|integer(int32)|false|none|none|
|content|[[Course](#schemacourse)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

<h2 id="tocS_PageableObject">PageableObject</h2>
<!-- backwards compatibility -->
<a id="schemapageableobject"></a>
<a id="schema_PageableObject"></a>
<a id="tocSpageableobject"></a>
<a id="tocspageableobject"></a>

```json
{
  "offset": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "pageNumber": 0,
  "pageSize": 0,
  "unpaged": true,
  "paged": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|offset|integer(int64)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|pageNumber|integer(int32)|false|none|none|
|pageSize|integer(int32)|false|none|none|
|unpaged|boolean|false|none|none|
|paged|boolean|false|none|none|

<h2 id="tocS_SortObject">SortObject</h2>
<!-- backwards compatibility -->
<a id="schemasortobject"></a>
<a id="schema_SortObject"></a>
<a id="tocSsortobject"></a>
<a id="tocssortobject"></a>

```json
{
  "empty": true,
  "sorted": true,
  "unsorted": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|empty|boolean|false|none|none|
|sorted|boolean|false|none|none|
|unsorted|boolean|false|none|none|

<h2 id="tocS_SalesDTO">SalesDTO</h2>
<!-- backwards compatibility -->
<a id="schemasalesdto"></a>
<a id="schema_SalesDTO"></a>
<a id="tocSsalesdto"></a>
<a id="tocssalesdto"></a>

```json
{
  "transactionId": "string",
  "createdAt": "2019-08-24T14:15:22Z",
  "paymentMethod": "string",
  "totalPaid": 0,
  "numOfItems": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|transactionId|string|false|none|none|
|createdAt|string(date-time)|false|none|none|
|paymentMethod|string|false|none|none|
|totalPaid|number|false|none|none|
|numOfItems|integer(int64)|false|none|none|

<h2 id="tocS_SliceSalesDTO">SliceSalesDTO</h2>
<!-- backwards compatibility -->
<a id="schemaslicesalesdto"></a>
<a id="schema_SliceSalesDTO"></a>
<a id="tocSslicesalesdto"></a>
<a id="tocsslicesalesdto"></a>

```json
{
  "size": 0,
  "content": [
    {
      "transactionId": "string",
      "createdAt": "2019-08-24T14:15:22Z",
      "paymentMethod": "string",
      "totalPaid": 0,
      "numOfItems": 0
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|size|integer(int32)|false|none|none|
|content|[[SalesDTO](#schemasalesdto)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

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
  "price": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|title|string|false|none|none|
|price|number|false|none|none|

<h2 id="tocS_SliceOrderItemDTO">SliceOrderItemDTO</h2>
<!-- backwards compatibility -->
<a id="schemasliceorderitemdto"></a>
<a id="schema_SliceOrderItemDTO"></a>
<a id="tocSsliceorderitemdto"></a>
<a id="tocssliceorderitemdto"></a>

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "price": 0
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|size|integer(int32)|false|none|none|
|content|[[OrderItemDTO](#schemaorderitemdto)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

<h2 id="tocS_Review">Review</h2>
<!-- backwards compatibility -->
<a id="schemareview"></a>
<a id="schema_Review"></a>
<a id="tocSreview"></a>
<a id="tocsreview"></a>

```json
{
  "id": 0,
  "rating": 5,
  "content": "string",
  "user": {
    "id": 0,
    "fullname": "string",
    "email": "string",
    "password": "string",
    "confirmPass": "stringst",
    "createdAt": "2019-08-24T14:15:22Z"
  },
  "course": {
    "id": 0,
    "title": "string",
    "subtitle": "string",
    "author": "string",
    "category": "string",
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
    "isFeatured": true
  },
  "createdAt": "2019-08-24T14:15:22Z",
  "updatedAt": "2019-08-24T14:15:22Z"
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
|createdAt|string(date-time)|false|read-only|none|
|updatedAt|string(date-time)|false|read-only|none|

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
  "updatedAt": "2019-08-24T14:15:22Z",
  "fullname": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int32)|false|none|none|
|content|string|false|none|none|
|rating|integer(int32)|false|none|none|
|updatedAt|string(date-time)|false|none|none|
|fullname|string|false|none|none|

<h2 id="tocS_SliceReviewDTO">SliceReviewDTO</h2>
<!-- backwards compatibility -->
<a id="schemaslicereviewdto"></a>
<a id="schema_SliceReviewDTO"></a>
<a id="tocSslicereviewdto"></a>
<a id="tocsslicereviewdto"></a>

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "content": "string",
      "rating": 0,
      "updatedAt": "2019-08-24T14:15:22Z",
      "fullname": "string"
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|size|integer(int32)|false|none|none|
|content|[[ReviewDTO](#schemareviewdto)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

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
    "rating": 0,
    "thumbUrl": "string",
    "price": 1,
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

<h2 id="tocS_SliceLesson">SliceLesson</h2>
<!-- backwards compatibility -->
<a id="schemaslicelesson"></a>
<a id="schema_SliceLesson"></a>
<a id="tocSslicelesson"></a>
<a id="tocsslicelesson"></a>

```json
{
  "size": 0,
  "content": [
    {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "lessonName": "string",
      "videokey": "string",
      "lengthSeconds": "string",
      "position": 0,
      "course": {
        "id": 0,
        "title": "string",
        "subtitle": "string",
        "author": "string",
        "category": "string",
        "rating": 0,
        "thumbUrl": "string",
        "price": 1,
        "isFeatured": true
      }
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|size|integer(int32)|false|none|none|
|content|[[Lesson](#schemalesson)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

<h2 id="tocS_LessonDTO">LessonDTO</h2>
<!-- backwards compatibility -->
<a id="schemalessondto"></a>
<a id="schema_LessonDTO"></a>
<a id="tocSlessondto"></a>
<a id="tocslessondto"></a>

```json
{
  "id": "string",
  "lessonName": "string",
  "position": 0,
  "isWatched": true,
  "videoTime": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|lessonName|string|false|none|none|
|position|integer(int32)|false|none|none|
|isWatched|boolean|false|none|none|
|videoTime|integer(int32)|false|none|none|

<h2 id="tocS_EnrollmentDTO">EnrollmentDTO</h2>
<!-- backwards compatibility -->
<a id="schemaenrollmentdto"></a>
<a id="schema_EnrollmentDTO"></a>
<a id="tocSenrollmentdto"></a>
<a id="tocsenrollmentdto"></a>

```json
{
  "id": 0,
  "progress": 0,
  "title": "string",
  "thumbUrl": "string",
  "courseId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|progress|number|false|none|none|
|title|string|false|none|none|
|thumbUrl|string|false|none|none|
|courseId|integer(int32)|false|none|none|

<h2 id="tocS_SliceCourse">SliceCourse</h2>
<!-- backwards compatibility -->
<a id="schemaslicecourse"></a>
<a id="schema_SliceCourse"></a>
<a id="tocSslicecourse"></a>
<a id="tocsslicecourse"></a>

```json
{
  "size": 0,
  "content": [
    {
      "id": 0,
      "title": "string",
      "subtitle": "string",
      "author": "string",
      "category": "string",
      "rating": 0,
      "thumbUrl": "string",
      "price": 1,
      "isFeatured": true
    }
  ],
  "number": 0,
  "sort": {
    "empty": true,
    "sorted": true,
    "unsorted": true
  },
  "first": true,
  "last": true,
  "numberOfElements": 0,
  "pageable": {
    "offset": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageNumber": 0,
    "pageSize": 0,
    "unpaged": true,
    "paged": true
  },
  "empty": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|size|integer(int32)|false|none|none|
|content|[[Course](#schemacourse)]|false|none|none|
|number|integer(int32)|false|none|none|
|sort|[SortObject](#schemasortobject)|false|none|none|
|first|boolean|false|none|none|
|last|boolean|false|none|none|
|numberOfElements|integer(int32)|false|none|none|
|pageable|[PageableObject](#schemapageableobject)|false|none|none|
|empty|boolean|false|none|none|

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

