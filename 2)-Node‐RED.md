# Install Node-RED

- เปิด SSH (Secure Socket Shell) ซึ่งเป็น terminal หรือ command line window ในการเชื่อมต่อกับ VM instance

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1951b972-5f1b-4003-82ec-bc55f81c257f)

- หน้าต่าง SSH จะถูกสร้างขึ้น (แต่ละ VM สามารถสร้างได้หลายหน้าต่างเพื่อทำงานคู่ขนานกันได้)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f738960a-8831-4a27-9668-cf67807ac0c9)

- Update / upgrade OS & components
```
sudo apt update
sudo apt upgrade
```
- สร้างและติดตั้ง NodeJS (Core สำหรับการติดตั้งและรัน Node-RED)
  - NodeJS มีการทำเวปลิงก์เก็บชุดคำสั่งในการสร้างตัว NodeJS สำหรับแต่ละเวอร์ชั่นไว้ (deb.nodesource.com)
  - ให้ทำการตรวจสอบเลขเวอร์ชั่นปัจจุบันของ NodeJS จาก https://nodejs.org/en โดยเลือกเวอร์ชั่นที่ระบุว่าเป็น LTS (Long term stable) 
  - ตัวอย่างข้างล่างนี้เป็นคำสั่งสำหรับเวอร์ชั่น 18.18.0 LTS (ให้ระบุเป็น 18.x โดยไม่ต้องสนใจเวอร์ชั่นย่อย)
```
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs build-essential
```
- ติดตั้ง Node-RED
```
sudo npm install -g --unsafe-perm node-red
```
- ที่จริงเมื่อถึงจุดนี้ เราสามารถรันโปรแกรม node-red ได้แล้ว แต่เพื่อความสะดวกให้ไม่ต้องมารันโปรแกรมนี้แบบ manual ทุกครั้ง จึงทำการติดตั้ง Production Process Manager และสร้าง auto-boot เพื่อรัน Node-RED อัตโนมัติและทำงานเป็น background ดังนี้
```
sudo npm install -g --unsafe-perm pm2
pm2 start `which node-red` -- -v
pm2 save
pm2 startup
```
- **สำคัญ** คำสั่งสุดท้ายข้างต้น `pm2 startup` จะสร้างชุดคำสั่งเพิ่มเติมขึ้นมา ให้ทำการ copy และ paste คำสั่งดังกล่าวแล้วกด enter เพื่อรัน จึงจะเสร็จสิ้นการติดตั้ง

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/45a7944e-4006-4486-9a10-f071a638b21c)
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1f527edb-c0e6-4288-bdc4-458ad55b0c52)

- ตรวจสอบว่า Node-RED กำลังรันอยู่หรือไม่โดยใช้คำสั่ง
```
ps ax|grep node
```
  - ต้องมี node-red แสดงในรายชื่อโปรแกรม

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/a4d85174-da72-4eb0-9de9-5b974ada8509)

- สามารถรัน Node-RED บนโปรแกรม browser (เช่น Chrome, Edge, Safari เป็นต้น) ทาง external IP address แล้วระบุต่อท้ายด้วย port 1880 เช่น ตัวอย่างต่อไปนี้
  - หากไม่สามารถเชื่อมต่อได้ให้ตรวจสอบการกำหนด firewall ให้ถูกต้อง 

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/fe6748cd-6917-4ebc-b139-bfaf19f68e01)
---
# Setup HiveMQ (for testing)
- สร้าง MQTT client บน public broker เช่น HiveMQ 
  - เข้าเวป https://www.hivemq.com/demos/websocket-client/
  - คลิก Connect

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/6a059aff-ee2a-4ad3-ad39-878ec088d2b1)

  - คลิก Add New Topic Subscription
  - ระบุ topic ที่ต้องการ subscribe เช่น ae_iot/# แล้วคลิก Subscribe

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/66bab65c-5617-4691-bcb7-5f20e2dc723d)
 
  - ทดลอง publish (บน client เดียวกัน) ไปยัง topic เช่น ae_iot/from_web ด้วยข้อความที่ต้องการ เช่น 'hello' 

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/7c3cfefd-841f-4d42-b119-3cd95591f51d)
---
# My First Flow
- กลับมาที่หน้าต่าง Node-RED บน browser ที่สร้างไว้บนขั้นตอนก่อนหน้า
- ลาก inject node และ debug node (จาก Common pellet) และ mqtt in node และ mqtt out node (จาก Network pellet) แล้วลากเส้นเชื่อมต่อดังภาพ

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1d5800ea-c685-4087-8845-884d396a63ac)
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/14308ac2-14cf-4402-bedb-2d488862b265)

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/d916b932-79c2-46d2-aef0-7d8a6dd03dea)

- ดับเบิลคลิก เพื่อแก้ไข inject node เปลี่ยนชนิดข้อมูลของ Payload จาก timestamp เป็น string

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/dcd895e0-a5b8-4243-a725-d7901a36672f)

- พิมพ์ข้อความที่ต้องการส่งตามที่ต้องการ เช่น 'hi' แล้วคลิก Done

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/5e8ee74a-ca0e-43c6-a177-016c854532c5)

- ดับเบิลคลิก เพื่อเข้าแก้ไข mqtt out node
- คลิก ปุ่มดินสอ 
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/dcf742ba-2f7e-4ea9-b59d-0cee0862d0c3)
เพื่อเพิ่ม mqtt-broker

- ป้อนลิงก์ของ MQTT broker ที่ใช้ เช่น mqtt-dashboard.com (สำหรับ Hive MQ) แล้วคลิก Add
    - ค่าอื่น ๆ อาจปรับตามความเหมาะสม โดยอาจใช้ตามที่เป็นอยู่ก่อนเพื่อคว่ามสะดวก
    - อาจเพิ่มความปลอดภัยโดยกำหนด username / password ในแท็บ Security ทั้งนี้ขึ้นกับการกำหนดค่าในฝั่ง broker ด้วย

      ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/0f87305d-2d77-4c4f-83c0-850a7a644d27)

- กำหนด topic ที่ต้องการ publish เช่น ae_iot/from_nodered แล้วคลิก Done

      
<img width="627" height="397" alt="image" src="https://github.com/user-attachments/assets/0c05242d-8328-4e65-9fd8-04c9b51f641a" />


- ดับเบิลคลิก เพื่อเข้าแก้ไข mqtt in node
- เลือก Server เป็นค่าเดียวกับฝั่ง mqtt out 
- กำหนด topic ที่ต้องการ subscribed เช่น ae_iot/# แล้วคลิก Done 

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/8ed793b7-dd60-4ce2-86ef-6efcf418e3f4)

- Flow Diagram ที่ได้จะมีลักษณะดังนี้
  - หากมีสัญลักษณ์รูปสามเหลี่ยมสีแดงบน node ใด แสดงว่า node นั้นมี error ให้อ่านและแก้ไขให้ถูกต้อง

  ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/5e4cd2b8-ac9f-4e73-a8f2-5224fc249a49)

- เมื่อทุกอย่างถูกต้องให้กด ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/ee517cca-98ba-4485-8a36-32ac60dfc405)
เพื่อ deploy (สั่งใช้งาน) Flow ที่สร้างขึ้น
- หากสามารถเชื่อมต่อกับ broker ได้ MQTT nodes จะแสดงสถานะ connected

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/ee9bb2c0-541b-416c-9281-32ad26004af2)

- คลิกปุ่ม ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/be90c126-b2fd-4371-898b-253608277f9e) เพื่อเปิดหน้าต่างแสดงข้อมูลการ debug

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/aa2cd20e-b4f3-4cc8-92b1-64a8df0589ff)
---
# Test the Flow
- ทดลองพ่นข้อมูล (inject) โดยกดปุ่ม inject ข้อมูล 
  - ข้อมูลจะถูก publish ผ่าน mqtt out node ไปยัง MQTT broker ที่ตั้งไว้
  - MQTT broker จะ publish ส่งต่อข้อมูลออกมายัง client ที่ subscribed topic ที่เกี่ยวข้อง ซึ่ง mqtt in node ได้ subscribed เอาไว้
  - เมื่อ mqtt in node ได้รับ message จาก broker จะส่งข้อมูลมาแสดงผลในหน้าต่าง debug ที่กำหนดไว้เป็นปลายทางของข้อมูล

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/db9f2f04-95b8-45aa-ace0-8ac401d2a903)

- หากเปิดดูใน HiveMQ ก็จะเห็นว่าได้รับ message ที่ subscribed ไว้เช่นกัน

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/2d1f46bc-f485-48f6-b1e3-b4e9b1e74076)

- เช่นเดียวกัน หากทำการ publish จาก HiveMQ บน topic ที่เกี่ยวข้อง ฝั่งของ Node-RED ก็จะได้รับ message เหมือนกัน

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/3c44afe8-16c6-49b9-bf03-3a8edba24ccc)

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/0ca6fced-ba06-4db5-81c0-d75fc08e9d80)

- จบในส่วนของ Node-RED ตอนต่อไปจะทำ broker ใช้เองล่ะ (Mosquitto)



