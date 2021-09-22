### การนำ Project ขึ้น Cloud บน EC2 วิธีทำมีดังนี้

ssh ec2 ของ ec2 ตัวเอง

clone project ตัวเอง 
git clone project https://github.com/markmark345/CS_360_issviewer.git


ปรับ port ใน app.js เป็น port "80"
cd CS_360_issviewer

vi app.js

อิมพอร์ต "ephem" module ของ python

-sudo pip3 install ephem

**ลง redis server**
>การติดตั้ง redis server
>
>ติดตั้ง gcc compiler
>
>sudo yum -y install gcc make 
>
>cd /usr/local/src 
>
>sudo wget http://download.redis.io/redis-stable.tar.gz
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
>sudo yum install -y tcl
>
>sudo cp src/redis-server /usr/local/bin/
>
>sudo cp src/redis-cli /usr/local/bin/

ทำการรัน redis server

nohup redis-server &

ติดตั้ง npm

sudo npm install

npm run build

**เปิด server**

sudo nohup node app.js &

***















