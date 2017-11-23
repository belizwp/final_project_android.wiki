# WallSplash
* แสดงรูปล่าสุดจาก Unsplash.com
* ค้นหารูปที่ต้องการจาก keyword
* ตั้งรูปเป็นพื้นหลังประจำเครื่องของคุณ
* จัดเก็บเป็น Collection ที่ชื่นชอบของตัวเอง ส่งต่อให้เพื่อนๆ หรือโหลดเก็บไว้ดูภายหลัง
* ติดตามผลงานของเจ้าของรูปต่อได้ที่ Unsplash.com

## Design
### Theme
ออกแนว Material + Flat ตาม Youtube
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

## Unsplash API
## Review
## Testing
## Download