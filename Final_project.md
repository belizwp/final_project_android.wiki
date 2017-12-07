# WallSplash
* แสดงรูปล่าสุดจาก Unsplash.com
* ค้นหารูปที่ต้องการจาก keyword
* ตั้งรูปเป็นพื้นหลังประจำเครื่องของคุณ
* จัดเก็บเป็น Collection ที่ชื่นชอบของตัวเอง ส่งต่อให้เพื่อนๆ หรือโหลดเก็บไว้ดูภายหลัง
* ติดตามผลงานของเจ้าของรูปต่อได้ที่ Unsplash.com

## Design
### Theme
ออกแนว Material + Flat เหลี่ยมๆ ตาม Youtube
สีหลักใช้เป็นสีขาว เพราะจะทำให้ผู้ใช้โฟกัสที่รายละเอียดของรูปได้ชัดเจนขึ้น และเป็นการอ้างอิงถึง unsplash
### Layout
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-124706.png" width="200">
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-125215.png"  width="200">
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-124945.png"
width="200">
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-125829.png"  width="200">
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-125404.png" width="200">
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/device-2017-11-18-125421.png" width="200">

* ที่หน้าหลัก(ภาพแรก) การวาง layout จะแบ่งเป็น 2 ส่วน คือ header และ showcase\
โดย header จะเป็นการแสดงภาพล่าสุดที่เราเพิ่งเพิ่มเข้า Collection และ View All เพื่อดูภาพทั้งหมดที่เราเพิ่มไว้\
ส่วน showcase เอาไว้แสดงรายการของรูป
เหตุผลที่เอาภาพที่เราเพิ่มเองไว้ที่ header เพราะคิดว่าน่าจะทำให้สะดวกมากกว่าแบบ drawer เนื่องจากเปิดมาก็พบเลย\
และหากเกิดผู้ใช้เลื่อนลงไปดูด้านล่าง ก็แสดงว่าผู้ใช้ไม่ได้ต้องการดูรูปของตัวเองแล้ว
* การแสดงรูปทั้งในหน้ารายการ หรือหน้าpreview จะใช้อัตราส่วนที่ 16:9 แนวตั้ง ซึ่งเป็นอัตราส่วนของหน้าจอมือถือส่วนใหญ่ และเป็นการ preview คร่าวๆว่าภาพจะเป็นยังไง หากนำมาตั้งเป็นพื้นหลัง
* ที่หน้า preview จะทำการซ่อนรายละเอียดหรือเมนูให้มากที่สุด เพื่อที่ผู้ใช้จะได้ชมรายละเอียดภาพได้เต็มที่

## Unsplash API ที่ใช้
### Base API url
`https://api.unsplash.com/`

***

### Photo list
`GET /photos`\
params : page, per_page, oder_by\
ตัวอย่าง response
```
[
  {
    "id": "LBI7cgq3pbM",
    "created_at": "2016-05-03T11:00:28-04:00",
    "updated_at": "2016-07-10T11:00:01-05:00",
    "width": 5245,
    "height": 3497,
    "color": "#60544D",
    "likes": 12,
    "liked_by_user": false,
    "description": "A man drinking a coffee.",
    "user": {...},
    "current_user_collections": [...],
    "urls": {...},
    "links": {...}
  },
  // ... more photos
]
```

***

### Collection list
`GET /collections`\
params : page, per_page\
ตัวอย่าง response
```
[
  {
    "id": 296,
    "title": "I like a man with a beard.",
    "description": "Yeah even Santa...",
    "published_at": "2016-01-27T18:47:13-05:00",
    "updated_at": "2016-07-10T11:00:01-05:00",
    "curated": false,
    "total_photos": 12,
    "private": false,
    "share_key": "312d188df257b957f8b86d2ce20e4766",
    "cover_photo": {...},
    "user": {...},
    "links": {...}
  },
  // ... more Collections ...
]
```

***

### Search photos
`GET /search/photos`\
params : query, page, per_page, collections\
ตัวอย่าง response
```
{
  "total": 133,
  "total_pages": 7,
  "results": [
    {
      "id": "eOLpJytrbsQ",
      "created_at": "2014-11-18T14:35:36-05:00",
      "width": 4000,
      "height": 3000,
      "color": "#A7A2A1",
      "likes": 286,
      "liked_by_user": false,
      "description": "A man drinking a coffee.",
      "user": {...},
      "current_user_collections": [],
      "urls": {...},
      "links": {...}
    },
    // more photos ...
  ]
}
```

***

### Search collections
`GET /search/collections`\
params : query, page, per_page\
ตัวอย่าง response
```
{
  "total": 237,
  "total_pages": 12,
  "results": [
    {
      "id": 193913,
      "title": "Office",
      "description": null,
      "published_at": "2016-04-15T21:05:44-04:00",
      "curated": false,
      "featured": true,
      "total_photos": 60,
      "private": false,
      "share_key": "79ec77a237f014935eddc774f6aac1cd",
      "cover_photo": {...},
      "user": {...},
      "links": {...}
    },
    // more collections...
  ]
}
```

## Presentation
[Presentation Video](https://youtu.be/t2flKFoOa78)
## Review
[Review Video](https://youtu.be/w1__QVW3774)
## Testing
[Monkey Test Video](https://www.youtube.com/watch?v=6jv0N5xjql0)
### Coverage
```
$gradlew clean testDebugUnitTest
$gradlew fullCoverageReport
```
<img src="https://github.com/belizwp/final_project_android/blob/master/wiki/images/coverage-test.png?raw=true" width="800">

## Download
<p><a href='https://play.google.com/store/apps/details?id=kmitl.afinal.nakarin58070064.wallsplash&hl=th'><img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' width="200"/></a></p>

[Download APK](https://github.com/belizwp/final_project_android/releases/download/v1.0/wallsplash-v1.apk)