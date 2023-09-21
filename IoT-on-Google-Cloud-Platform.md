# Google Cloud Setup
- ไปที่ http://cloud.google.com/ เลือก [Start free](https://console.cloud.google.com/freetrial)
- Login เข้า google account ของผู้ใช้งาน
- ทำการยืนยันตัวตน
  - เลือก Account Type เป็น Individual
  - แจ้งข้อมูลบัตรเครดิตหรือเดบิต 
    - จำเป็นต้องแจ้งไว้เพื่อยืนยันตัวตน ทั้งนี้ระบบระบุว่าหากเกินวงเงิน Free trial US$300 จะหยุดให้บริการ จึงไม่มีค่าบริการเพิ่ม
    - ไม่ควรบันทึกขอมูลเหล่านี้บนคอมพิวเตอร์สาธารณะ
  - คลิก START FREE
  - ตอบคำถามเพิ่มเติมเล็กน้อย แล้วคลิก DONE
- ไม่จำเป็นต้อง ACTIVATE FULL ACCOUNT
  - แต่หาก Activate จะมี option ในการบริหารจัดการ project ได้ (แต่ยังไม่จำเป็น)

      <img src="https://github.com/vasu-kmitl/gcp_iot/assets/135559205/5df7e69c-639d-406c-b3bb-a48b334c1c3e" width="75%" />
# Create A Virtual Machine
- คลิก My First Project เพื่อเข้าสู่หน้าการจัดการ Project

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/b6391157-1114-4863-90a3-e74866921664)

- คลิก Compute Engine แล้วกด Enable เพื่อเปิดใช้งาน Computer Engine API

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/af1a05d2-0d7d-4c9d-852d-9f5221983a65)
    
    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/bb6288b9-2682-4b0d-bbb7-c8a477eec3a7)

- รอสักพักจะเข้าสู่หน้าจอ Compute Engine
   
    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/8f021e56-5a46-427e-af29-71042523a555)

- คลิก Create Instance

- กำหนด รายละเอียดของ VM Instance ที่ต้องการสร้าง
  - Name: เช่น ae-iot-01
  - Region: ใช้ตามที่ระบบแนะนำ หรือที่อยู่ใกล้ เช่น Taiwan, Singapore, Hongkong หรือ เลือกจาก https://cloud.withgoogle.com/region-picker/
  - Machine configuration:
    - General purpose (E2 / e2-small) **เลือกตามความต้องการใช้งานและงบประมาณ**
  - Boot disk
    - Ubuntu / 10GB
  - Firewall
    - [x] Allow HTTP traffic
    - [x] Allow HTTPS traffic
  - คลิก CREATE

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/54b115cf-19e9-47f5-a3aa-40f153c6100e)

  - รอสักพัก ระบบจะสร้าง VM หรือ Computing Machine ตามที่ตั้งค่าให้
    - ทั้งนี้ บางพื้นที่อาจมีบางระบบไม่เพียงที่จะให้บริการ ต้องศึกษาหรือทดลองเลือกพื้นที่บริการอื่นดู

      ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1709b89f-3fbe-41ae-9f2e-e0c65e2fde91)

# Setup the Firewall
- ตรวจสอบ การเชื่อมต่อกับ VM ที่สร้างขึ้น โดยใช้ Command Prompt ของ Windows พิมพ์คำสั่ง ping ไปยัง External IP address ของ VM Instance 

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/cf49cb9c-f162-44e0-914d-27757abf6e70)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/4b9af075-b43f-4457-ba3d-eacf1212ae7c)

- อย่างไรก็ตาม ในการใช้งาน VM นี้ เพื่อเป็น servers สำหรับ NodeRed และ MQTT broker (ในที่นี้คือ Mosquitto) จำเป็นต้องเปิดพอร์ทเพิ่มเติม ดังนี้
  - NodeRed: TCP 1880
  - MQTT broker: TCP 1883




