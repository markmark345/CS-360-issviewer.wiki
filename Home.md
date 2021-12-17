### การนำ Project ขึ้น Cloud บน EC2 วิธีทำมีดังนี้

ssh ec2 ของ ec2 ตัวเอง

clone project ตัวเอง  
   `git clone https://github.com/markmark345/CS_360_issviewer.git`

![](https://cdn.discordapp.com/attachments/877065394970591294/890248638964572171/unknown.png)


ปรับ port ใน app.js เป็น port "80" เพราะว่าโดนบังคับ
cd CS_360_issviewer
```
vi app.js
```

ทำการลง Node version 14

`curl -sL https://rpm.nodesource.com/setup_14.x | sudo bash -`

`sudo yum install -y nodejs`

`sudo yum -y install gcc-c++ make`

`curl -sL https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo`
`sudo yum -y install yarn`

อิมพอร์ต "ephem" module ของ python

`sudo pip3 install ephem`

![](https://cdn.discordapp.com/attachments/877065394970591294/890249500776595486/unknown.png)

**ลง redis server**
>การติดตั้ง redis server
>
>ติดตั้ง gcc compiler
>
>![](https://cdn.discordapp.com/attachments/877065394970591294/890250074242834493/unknown.png)
>
>sudo yum -y install gcc make 
>
>cd /usr/local/src 
>
>![](https://cdn.discordapp.com/attachments/877065394970591294/890250619636572170/unknown.png)
>
>sudo wget http://download.redis.io/redis-stable.tar.gz
>
>![](https://cdn.discordapp.com/attachments/877065394970591294/890250935073390602/unknown.png)
>
>sudo tar xvzf redis-stable.tar.gz
>
>sudo rm -f redis-stable.tar.gz
>
>cd redis-stable
>
>sudo yum groupinstall "Development Tools"
>
>sudo make distclean
>
>sudo make
>
>![](https://cdn.discordapp.com/attachments/877065394970591294/890253128325271612/unknown.png)
>
>sudo yum install -y tcl
>
>![](https://cdn.discordapp.com/attachments/877065394970591294/890253441945972837/unknown.png)
>
>sudo cp src/redis-server /usr/local/bin/
>
>sudo cp src/redis-cli /usr/local/bin/

ทำการรัน redis server

`nohup redis-server &`

ติดตั้ง npm

`sudo npm install`

เนื่องจากใช้ในเวอร์ชั่นเก่า แล้วติด error เรื่องเวอร์ชั่น ของ node

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`

![](https://cdn.discordapp.com/attachments/877065394970591294/890261972036231198/unknown.png)

`nvm install node`

`npm run build`

![](https://cdn.discordapp.com/attachments/877065394970591294/890261449585328129/unknown.png)

**เปิด server**

`sudo nohup node app.js &`

![](https://media.discordapp.net/attachments/877065394970591294/890227165378002984/unknown.png?width=1246&height=701)

***
### Config ค่าในตัว EC2
ต้องทำการ Config ในส่วนของ Security groups เพื่อทำการกำหนด Inbound rules

กำหนด TCP Port ที่สามารถ access เข้ามาในเครื่อง EC2 จาก Public IP ได้ ซึ่งจะต้องตั้งค่าตาม Port ที่กำหนดไว้

ในโปรเจคนี้ Port ของส่วนต่างๆ มีค่าดังนี้

![](https://media.discordapp.net/attachments/788061093494259792/921352420402016306/unknown.png?width=1437&height=193)

กำหนด source เป็น 0.0.0.0/0 หมายความว่าสามารถเข้าถึงได้จากทุกที
***
















