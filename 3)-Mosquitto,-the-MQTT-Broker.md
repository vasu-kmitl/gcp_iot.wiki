# Install the Mosquitto
- เปิด SSH

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/1951b972-5f1b-4003-82ec-bc55f81c257f)

    ![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f738960a-8831-4a27-9668-cf67807ac0c9)

- update/upgrade (ถ้ายังไม่ได้ทำ) แล้ว install Mosquitto
```
sudo apt update
sudo apt upgrade
sudo apt install mosquitto
```
- เพิ่มคำสั่งใน configuration file ของ Mosquitto เพื่ออนุญาตให้ทุก IP address สามารถเข้าถึง broker ได้ แล้ว restart โปรแกรม
```
echo "listener 1883 0.0.0.0" | sudo tee -a /etc/mosquitto/mosquitto.conf
sudo systemctl restart mosquitto
```
- ตรวจสอบว่า Mosquitto ถูก installed และ run อยู่หรือไม่
```
ps ax|grep mosq
```
![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f619393a-12fc-4840-94b5-82e66e7d0860)


- พร้อมสำหรับการใช้งาน broker โดยผ่าน External IP address ของ GCP ที่สร้างขึ้น ทางพอร์ท TCP 1883 (ที่เคยตั้ง firewall rule ไว้)

---
# Test with Node-RED

- ทดลองใช้งานบน Node-RED โดยเพิ่มและเปลี่ยน server มาใช้ IP address ดังกล่าวแทน ทั้งของ mqtt out node และ mqtt in node

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/271650be-a33a-457a-ac75-a919caffe92a)

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/f9a98de9-f192-4156-9406-fc15aac173ec)

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/5e14d10b-8638-4de6-b758-c64338deb568)

- สั่ง deploy Flow ใหม่ (ต้อง deploy ใหม่ทุกครั้งที่มีการแก้ไข Flow)
- ทดลองแก้ไข message แล้วทำการ inject/publish 
- เห็นว่า broker ได้รับ message และส่งข้อความมาให้ mqtt in node และแสดงผลทาง debug ได้อย่างถูกต้อง
- ลองเช็คดูกับ HiveMQ ทียังคงใช้ broker ตัวเดิม จะไม่ได้รับข้อความ

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/86aaa227-d5aa-4d1e-a23b-b51261b3d8a5)

- จบการทดลองการใช้งานเบื้องต้น

---

# Install Mosquitto MQTT Clients *(Optional)*

- หากต้องการใช้งานเป็น client เพื่อ publish/subscribe ผ่านคำสั่งทาง command line ให้ลงโปรแกรมเพิ่มเติมดังนี้
```
sudo apt install mosquitto-clients
```
- เราสามารถ publish ด้วยคำสั่ง mosquitto_pub บน SSH โดยระบุ host(-h), topic (-t) และ message (-m) เช่น
```
mosquitto_pub -h 34.87.112.202 -t ae_iot/from_cli -m hey
```
- client ต่าง ๆ ที่ subscribed topic เอาไว้ เช่นบน Node-RED จะได้รับข้อความที่ส่งไป

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/0818bf4e-db55-45e9-911d-3894c97afe96)

- หรือ subscribe ด้วยคำสั่ง mosquitto_sub โดยระบุ host(-h) และ topic (-t) เช่น
```
mosquitto_sub -h 34.87.112.202 -t ae_iot/#
```
  - ในระหว่างการ subscribe โปรแกรมจะรอรับ message เพียงอย่างเดียว โดยรอการ publish มาจาก client อื่นๆ เช่น บน Node-RED หรือเปิด SSH อีกหนึ่งหน้าต่าง เพื่อ publish ด้วย command line
    - หากต้องการยกเลิก ให้กด Ctrl-C
    - หากต้องการ subscribe เพิ่มเติม หรือต้องการใช้งาน command line คำสั่งอื่น ๆ ให้เปิด SSH หน้าต่างใหม่เพื่อดำเนินการ

![image](https://github.com/vasu-kmitl/gcp_iot/assets/135559205/e728d76c-29b5-4786-96f9-6470b0cb5d38)

- ทั้งนี้สามารถนำ client นี้ ไป pub/sub บน broker อื่นๆ ได้ตามที่ต้องการ โดยระบุ IP หรือชื่อของ server ให้ถูกต้อง

- จบสมบูรณ์ ขอให้ศึกษาคู่มือแต่ละคำสั่งโดยละเอียด เพื่อให้สามารถใช้งานได้อย่างมีประสิทธิภาพ
