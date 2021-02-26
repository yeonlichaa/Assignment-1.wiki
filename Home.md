# Assignment#1 วิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration)
## Step 1 ติดตั้ง java jdk 
* ไปที่ https://www.oracle.com/in/java/technologies/javase-jdk11-downloads.html เพื่อ Download Java SE Development Kit 11.0.10 (ต้องใช้ Java version 1.8 และ 11 เท่านั้น)
* คลิกไฟล์ที่ Download จากนั้นกด Next ไปจนติดตั้งเสร็จ และกด close 

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/0.1.JPG)

## Step 2 ติดตั้ง Jenkins 
* Download Jenkins โดยเปิดไปที่ https://www.jenkins.io/download/ เพื่อทำการ download Jenkins
* ในการณีนี้จะเป็นการติดตั้ง version windows package ตามรูป

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/1.JPG)

* หลังจากโหลด file install แล้วรัน file setup jenkins.msi ขึ้นมา จากนั้นก็กด Next ไปเรื่อยๆ จนติดตั้งเสร็จ Jenkins จะถูกรันขึ้นมาที่ port 8080 หรือ http://localhost:8080/

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/2.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/3.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/4.JPG)

## Step 3 Setup admin account และ ติดตั้ง Plug-in เริ่มต้น
* หลังจากหน้าเว็บโหลดเสร็จแล้ว เราจะมาเจอหน้านี้ ให้เราไปเปิด file initialAdminPassword ที่ขึ้นตัวหนังสือสีแดง จะมี password อยู่ในนั้น แล้วนำมากรอกลงในช่องได้เลย

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/5.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/6.JPG)

* หลักจากนั้น จะเข้ามาสู่หน้า ติดตั้ง plug-in ให้เราเลือก Install suggested plugins
* รอสักครู่ให้ Jenkins ติดตั้ง Plug-in จนเสร็จ จะมี form ให้เรากรอก admin username และ password เท่านี้ ก็พร้อมใช้งาน Jenkins ได้แล้ว

## Step 4 ตั้งค่า Jenkins ให้สามารถใช้งานกับ Robot Framework ได้
* เปิดบราวเซอรไปที่ Jenkins URL (http://localhost:8080/) แล้ว Login ด้วย Username และ Password ที่ได้ทำการตั้งค่าไว้ เมื่อเข้าสู่ระบบเสร็จจะขึ้นหน้าจอแบบนี้

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/13.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/8.JPG)

* เลือก Manage Jenkins > Manage Plugins > Available

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/9.JPG)

* Search หา Robot Framework plugin ที่ช่อง Filter และ ติ้กเลือกที่หน้า plugin ดังกล่าว แล้วเลือก Download now and install after restar

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/14.JPG)

* เมื่อ Install เสร็จก็ให้ Restar Jenkins Server โดยที่การไปที่ localhost:8080/restar แล้วกด YES

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/15.JPG)

* เมื่อกดแล้วก็จะแสดงหน้าจอแบบนี้ ให้ทำการรอ แล้วมันจะเด้งหน้า Login ให้มาใส่ username และ password อีกครั้ง

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/16.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/17.JPG)

# Step 5 ทำให้ Jenkins สามารถ Pull code จาก github ได้
* เลือก new item ตั้งชื่อ และเลือก Freestyle project

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/18.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/19.JPG)

* กำหนด source code management โดยใช้ url git ที่ต้องการ กด Apply และ save

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/20.JPG)

# Step 6 ทำให้ Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ
* เลือก new item ตั้งชื่อ และเลือก pipeline

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/22.JPG)

* เลือก pipeline กด Apply และ save 

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/21.JPG)

# Step 7 การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้
* เลือก new item ตั้งชื่อที่ต้องการจะสร้าง และเลือก Freestyle project

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/18.JPG)
![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/23.JPG)

* จากนั้นตั้งชื่อ Job ที่ต้องการจะสร้าง 

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/24.JPG)

* กำหนด source code management โดยใช้ url git ที่ต้องการ กด apply 

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/25.JPG)

* เพิ่มคำสั่งให้ Jenkins รันการทดสอบ ส่วนการ build ให้เลือก Add build step > Execute Windows batch command จากนั้นเพิ่ม command "robot" เข้าไป

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/26.JPG)

* เพิ่มคำสั่งการแสดงให้กับ Job นี้ โดยเพิ่ม Publish Robot Framework Test Results 

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/27.JPG)

* เพิ่มคำสั่งการแสดงให้กับ Job นี้ โดยเพิ่ม Publish Robot Framework Test Results เข้าไปภายใต้ Post-build Actions แล้วตั้งค่าดังนี้ Directory of Robot output: .
Output xml name: */output.xml
Report html name: */report.html Log html name: */log.html
Other file to copy: *screenshot.jpg Enable cache: checked
Threshold for build result: 100.0 และ 100.0 Use threshold for critical tests only: checked

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/28.JPG)

* กด apply และ save job จากนั้นรันการทดสอบด้วยการกด Build now

![](https://github.com/yeonlichaa/Assignment-1/blob/main/image_jenkins/29.JPG)