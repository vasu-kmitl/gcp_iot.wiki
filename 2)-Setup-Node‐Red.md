# 
- เปิด SSH (Secure Socket Shell) ซึ่งเป็น terminal หรือ command line window ในการเชื่อมต่อกับ VM instance

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1951b972-5f1b-4003-82ec-bc55f81c257f)

- หน้าต่าง SSH จะถูกสร้างขึ้น (แต่ละ VM สามารถสร้างได้หลายหน้าต่างเพื่อทำงานคู่ขนานกันได้)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f738960a-8831-4a27-9668-cf67807ac0c9)

- Update / upgrade OS & components
```
sudo apt update
sudo apt upgrade
```
- สร้างและติดตั้ง NodeJS (Core สำหรับการติดตั้งและรัน Node-Red)
  - NodeJS มีการทำเวปลิงก์เก็บชุดคำสั่งในการสร้างตัว NodeJS สำหรับแต่ละเวอร์ชั่นไว้ (deb.nodesource.com)
  - ให้ทำการตรวจสอบเลขเวอร์ชั่นปัจจุบันของ NodeJS จาก https://nodejs.org/en โดยเลือกเวอร์ชั่นที่ระบุว่าเป็น LTS (Long term stable) 
  - ตัวอย่างข้างล่างนี้เป็นคำสั่งสำหรับเวอร์ชั่น 18.18.0 LTS (ให้ระบุเป็น 18.x โดยไม่ต้องสนใจเวอร์ชั่นย่อย)
```
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs build-essential
```
- ติดตั้ง Node-Red
```
sudo npm install -g --unsafe-perm node-red
```
- ที่จริงเมื่อถึงจุดนี้ เราสามารถรันโปรแกรม node-red ได้แล้ว แต่เพื่อความสะดวกให้ไม่ต้องมารันโปรแกรมนี้แบบ manual ทุกครั้ง จึงทำการติดตั้ง Production Process Manager และสร้าง auto-boot เพื่อรัน node-red อัตโนมัติและทำงานเป็น background ดังนี้
```
sudo npm install -g --unsafe-perm pm2
pm2 start `which node-red` -- -v
pm2 save
pm2 startup
```
- **สำคัญ** คำสั่งสุดท้ายข้างต้น `pm2 startup` จะสร้างชุดคำสั่งเพิ่มเติมขึ้นมา ให้ทำการ copy และ paste คำสั่งดังกล่าวแล้วกด enter เพื่อรัน จึงจะเสร็จสิ้นการติดตั้ง

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/45a7944e-4006-4486-9a10-f071a638b21c)
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1f527edb-c0e6-4288-bdc4-458ad55b0c52)

- ตรวจสอบว่า node-red กำลังรันอยู่หรือไม่โดยใช้คำสั่ง
```
ps ax|grep node
```
  - ต้องมี node-red แสดงในรายชื่อโปรแกรม

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/a4d85174-da72-4eb0-9de9-5b974ada8509)

- สามารถรัน node-red บนโปรแกรม Browser (เช่น Chrome, Edge, Safari เป็นต้น) ทาง External IP address แล้วระบุต่อท้ายด้วย port 1880 เช่น ตัวอย่างต่อไปนี้
  - หากไม่สามารถเชื่อมต่อได้ให้ตรวจสอบการกำหนด firewall ให้ถูกต้อง 

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/fe6748cd-6917-4ebc-b139-bfaf19f68e01)

# Setup HiveMQ for testing
- สร้าง MQTT client บน public broker เช่น HiveMQ 
  - เข้าเวป https://www.hivemq.com/demos/websocket-client/
  - คลิก Connect

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/6a059aff-ee2a-4ad3-ad39-878ec088d2b1)

  - คลิก Add New Topic Subscription
  - ระบุ topic ที่ต้องการ subscribe เช่น ae_iot/# แล้วคลิก Subscribe

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/66bab65c-5617-4691-bcb7-5f20e2dc723d)
 
  - ทดลอง publish (บน client เดียวกัน) ไปยัง topic เช่น ae_iot ด้วยข้อความที่ต้องการ เช่น hello 

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/4f86f71b-bfa9-4447-863d-f3f32e0933a9)

# First Flow on Node-Red
- กลับมาที่ห้าต่าง Node-Red บน browser ที่สร้างไว้บนขั้นตอนก่อนหน้า
- ลากโหนด inject และ debug (จาก Common pellet) และ mqtt in และ mqtt out (จาก Network pellet) แล้วลากเส้นเชื่อมต่อดังภาพ

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1d5800ea-c685-4087-8845-884d396a63ac)
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/14308ac2-14cf-4402-bedb-2d488862b265)

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/d916b932-79c2-46d2-aef0-7d8a6dd03dea)

- ดับเบิลคลิก เพื่อแก้ไข inject เปลี่ยนชนิดข้อมูลของ Payload จาก timestamp เป็น string

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/dcd895e0-a5b8-4243-a725-d7901a36672f)

- พิมพ์ข้อความที่ต้องการส่งตามที่ต้องการ เช่น hi แล้วคลิก Done

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/5e8ee74a-ca0e-43c6-a177-016c854532c5)






