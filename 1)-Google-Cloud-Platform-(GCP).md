# Register to the GCP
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
---
# Create a Virtual Machine
- คลิก My First Project เพื่อเข้าสู่หน้าการจัดการ Project

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/b6391157-1114-4863-90a3-e74866921664)

- คลิก Compute Engine แล้วกด Enable เพื่อเปิดใช้งาน Computer Engine API

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/af1a05d2-0d7d-4c9d-852d-9f5221983a65)
    
    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/bb6288b9-2682-4b0d-bbb7-c8a477eec3a7)

- รอสักพักจะเข้าสู่หน้าจอ Compute Engine
   
    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/8f021e56-5a46-427e-af29-71042523a555)

- คลิก Create Instance

- กำหนด รายละเอียดของ VM Instance ที่ต้องการสร้าง
  - Name: เช่น instance-1 (ได้มีการเปลี่ยนชื่อเป็น iot-vm ในภายหลัง)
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

      ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/05690569-9a20-425d-b676-e153875db47b)
---
# Setup the Firewall
- ตรวจสอบ การเชื่อมต่อกับ VM ที่สร้างขึ้น โดยใช้ Command Prompt ของ Windows พิมพ์คำสั่ง ping ไปยัง External IP address ของ VM Instance 

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1af2688a-5ce2-4263-8a6c-9bd4da15d262)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/8ec665fb-c0e5-46b5-be2a-e71a576a34d3)

- อย่างไรก็ตาม ในการใช้งาน VM นี้ เพื่อเป็น servers สำหรับ NodeRed และ MQTT broker (ในที่นี้คือ Mosquitto) จำเป็นต้องเปิดพอร์ทเพิ่มเติม ดังนี้
  - NodeRed: TCP 1880
  - MQTT broker: TCP 1883
- เช้าสู่การตั้งค่า Firewall โดยกดคำสั่ง Set up firewall ระบบจะแสดงค่า firewall พื้นฐานที่มีอยู่

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f54b5f80-92f5-4a8d-862a-1e94d33acf5a)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/0edb28d5-1686-47d2-8cf3-c4d04cf60c4f)

- คลิก CREATE FIREWALL RULE *(ส่วนบนของหน้าจอ)*
  - Name: เช่น iot-firewall   *(แล้วจำหรือ capture ชื่อนี้ไว้ใช้ในภายหลัง)*
  - Direction of Traffic: Ingress (inbound)
  - Targets: All instances in the network
  - Source filter: IPv4 ranges
  - Source IPv4 ranges: 0.0.0.0/0
  - Protocols and ports: 
    - Specified protocols and ports
      - [x] TCP
        - 1880,1883
  - คลิก CREATE

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/fe9adc39-9b98-471f-b452-c03a2e958835)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/62d76081-29c5-4a6a-8aad-833c3f892e0a)

- การสร้างนี้เป็นการสร้าง rules เปล่าๆ ต้องนำไปติดตั้งกับ VM instance อีกที
  - ทั้งนี้ 1 rule ใช้ได้กับ 1 instance เท่านั้น เนื่องจากระบบจะสร้าง IP address เฉพาะสำหรับแต่ละ rule 
  - ดังนั้นหากมีหลาย instances ต้องสร้างหลาย rules เพื่อใช้งาน
- กลับไปยังหน้า VM (Compute Engine) เพื่อติดตั้ง firewall (เลือกปุ่ม 3 แถบด้านบน-ซ้าย แล้วกด Compute Engine)
- คลิกที่ชื่อของ VM Instance เพื่อแสดงรายละเอียด
- คลิก EDIT (ส่วนบนของจอ) เพื่อเข้าแก้ไข

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1ab5c7eb-4236-49a9-9554-c395811e19d8)

- เลื่อนลงมาหาหัวข้อ Network interfaces คลิกเครื่องหมายลูกศรเพื่อขยายแสดงรายละเอียด

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/a1d9ee77-564c-40b5-8841-34349380b1d9)

- ค้นหาหัวข้อย่อย External IPv4 address
  - RESERVE STATIC EXTERNAL IP ADDRESS
    - พิมพ์ชื่อ firewall rule ที่สร้างขึ้น (ในที่นี้คือ iot-firewall) แล้วกด RESERVE
    - ระบบจะสร้าง IP address ใหม่ เพื่อเชื่อมต่อ server ผ่าน firewall นี้
    - คลิกปุ่ม DONE อีกครั้งเพื่อปิดการแสดงหัวข้อย่อย

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/d19fe924-3498-49c2-a451-10035518ceab)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/053ca2cc-e1b7-4f2e-9398-2a2cc857c785)

- คลิก SAVE ส่วนล่างของหน้าจอ แล้วรอจนดำเนินการแล้วเสร็จ
- กลับไปที่หน้าจอ VM Instance จะเห็นว่า External IP address เปลี่ยนไป

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/4fa4ed2e-8a3a-4194-91cf-6ba90d7452d4)

- พร้อมสำหรับการลง Node-Red และ Mosquitto ต่อไป





    




