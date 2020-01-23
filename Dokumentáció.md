# Dokumentáció
## Színfelismerő és LED szalag vezérlő

### Felhasznált eszközök: 
* Raspberry Pi 4 Model B 4GB
* A1356 Flora Color Sensor with White LED - TCS34725
* Próbapanel 55x85
* Jumper kábelek (21 db)
* 12V LED szalag
* IRLZ34N Mosfet (3 db)
* 12V / 3A adapter és ehhez való csatlakozó
### Felhasznált szoftverek:
* balentaEtcher
* Raspbian Buster 4.19
* függőségek (pl.: libncurses5-dev stb..)
* python 3.8 
* ftp
* PuTTY
* Filezilla
* VNC viewer (Android / Windows)

### Előkészületek:
Először egy 16Gb-os Class10-es microsd-kártyára flasheltem a Raspbian Buster 4.19-et balentaEtcher segítségével, ezután ezt a Raspberry Pi 4-be tettem, és áram alá helyeztem a gépet. Az első indulás után, UTP kábellel internetre kapcsoltam, és egér, billentyűzet és monitor segítségével bekapcsoltam az I2C and SPI, SSH, VNC interfészeket/szolgáltatásokat, valamint WiFi-re csatlakoztattam az eszközt. Ezután már PuTTY-ból is elérhetővé vált a terminál az SSH, VNC viewer-rel pedig a grafikus felület a VNC engedélyezésével, miután a `sudo raspi-config` | 7 (Advenced options ) | 5 Resolution menüpontban beállítottam egy megfelelő felbontást. A következő lépés a függősegek telepítése. Ez a `sudo apt-get install -y build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev tar wget vim` parancs kiadásával történt meg, majd az FTP: `sudo apt install proftpd`. Ezután Python fejlesztői környezetet töltöttem le a `wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tgz` paranccsal. A letöltött fájlt kicsomagoltam: `sudo tar zxf Python-3.8.0.tgz` majd a következő parancsokkal lefordítottam:
 `cd Python-3.8.0`  
 `sudo ./configure --enable-optimizations`  
 `sudo make -j 4 // 4 magos processzor miatt //`  
 `sudo make altinstall.`  
 A `python3.8 –V` kiadásával leellenőriztem a verziószámot.

Végül a Python függőségek installálása következett: 
`pip3.8 install tweepy` // twitter //   
`pip3.8 install adafruit-circuitpython-tcs34725` // szenzor //  
`pip3.8 install board` // board, mátrix //  
`pip3.8 install Adafruit-Blinka` // szenzor //  
`pip3.8 install pygame`  
`pip3.8 install pigpio` //LED-szalag//  
A Twitter eléréshez felkerestem az erre a célra létrehozott fiókkal (pi_peti) a  [Twitter developer](https://developer.twitter.com) valamint a [Twitter developer app](https://developer.twitter.com/en/apps) weboldalakat, az utóbbin létrehoztam az appot, és innen a tokeneket kimásoltam.
### A program:
A program megírásához Python programozási nyelvet használtam, ez volt a legmegfelelőbb az elképzelésem megvalósításához. A program úgy épül fel, hogy először importálom a szükséges kiegészítőket, majd a színszenzor elindítása és a LED importálása következik. Ezután a szenzorral beolvasott szín paramétereit változókban tárolja a program. Utána következik a színek kiírása lokálisan, valamint hexadecimális kóddá konvertálása, hogy a Tweetben vizuálisan is meg lehessen jeleníteni a színt, ne csak számokként lássuk azt. A következő lépés a twitter fiók authentikálása, ez az előkészületek pontban írt weblapokról kimentett tokenekkel tudtam megtenni. Az utolsó lépés a LED szalag színeinek beállítása. Ehhez program elején létrehozott változókat, valamint a LED által használt pineket kell felhasználni.
### A forráskód:
`import tweepy`  
`import time`  
`import board`  
`import pigpio`  
`import busio`  
`import adafruit_tcs34725`  

`# Szenzor eletre keltese #`  
`i2c = busio.I2C(board.SCL, board.SDA)`  
`sensor = adafruit_tcs34725.TCS34725(i2c)`  
`# led #`  
`pi = pigpio.pi()`  
`# Piros beolvasasa`  
`Rs = sensor.color_rgb_bytes[0]`  
`# Zold beolvasasa`  
`Gs = sensor.color_rgb_bytes[1]`  
`# Kek beolvasasa`  
`Bs = sensor.color_rgb_bytes[2]`  
`# ? to int # `  
`R=int(Rs)`  
`G=int(Gs)`  
`B=int(Bs)`  
`# Consumer API keys #`  
`auth = tweepy.OAuthHandler("TusohUgMPrDqUtk1gJjZqXECV", "EenWi2QfLYYkHo4LYcmvKYl5lkWlDpIYTrtnoCv13kuHOVir7N")`  
`# Access token #`  
`auth.set_access_token("1188950735423193089-IBPwf1euXeqYuwfWig7mvmViFZB4pJ",   "cgrs5wZncAw1zxPjvau9qZ7YO8b14K4at6yFxeDcPr6av")`  
`api = tweepy.API(auth) `    
`#Lokalisan irom ki`  
`print('Az alabbi szineket olvastuk be. Piros: {} Zold {} Kek {} '.format(R,G,B))`  
`# DEC -> HEX a weboldalhoz # `  
`if R > 15:`  
`RX = str(hex(R).lstrip("0x").rstrip("L"))else:`  
`RX = str("0"+hex(R).lstrip("0x").rstrip("L"))`  
`if G > 15:`  
`GX = str(hex(G).lstrip("0x").rstrip("L"))`  
`else:`  
`GX = str("0"+hex(G).lstrip("0x").rstrip("L"))`  
`if B > 15:`  
`BX = str(hex(B).lstrip("0x").rstrip("L"))`  
`else:`  
 `BX = str("0"+hex(B).lstrip("0x").rstrip("L"))`  
`#Lokalis HEx link #`  
`print('https://www.colorhexa.com/{}{}{} '.format(RX,GX,BX))`  
`#tweet - jelenleg on # `  
`api.update_status('Uj meres tortent, az alabbi szint olvasta be a szenzor: https://www.colorhexa.com/{}{}{}'.format(RX,GX,BX)) `  
`#led#`  
`pi.set_PWM_dutycycle(17, R)`  
`pi.set_PWM_dutycycle(22, G)`  
`pi.set_PWM_dutycycle(24, B)`  
`input("Nyomj entert a kilepeshez.")`  

Egy shell script meghívja a python programot:  
`#!/bin/sh`  
`python3.8 Led_Controler.py`  
Az F12 billentyűre bebindeltem a script futását:  
`bind '"\e[24~":"./Led\n"'`  
`sudo systemctl enable pigpiod` - paranccsal a LED szalag bootoláskor használhatóvá válik. Enélkül a parancs nélkül minden indítás után ki kellett adni a `sudo pigpiod `parancsot
### A Feladat fizikai mevalósítása:
A Szín szenzor 4 portjához hozzáforrasztottam különböző színű jumper kábeleket. A 3V-os portot a Raspberry Pi első 3 Voltos portjához kötöttem hozzá, az SDA portot a GPIO2-es porthoz, a SCL-t a GPIO3-ashoz a földet pedig a kilences porthoz. Ezután következett a LED vezérlés összerakása. Ezt egy próbapanelen valósítottam meg. Először a MOSFET-eket csatlakoztattam, majd ezek SOURCE pinjét kivezettem egy kábellel a panelen található „Ground Bus”-hoz. Ezt követően a DRAIN portokat a LED szalag megfelelő színeihez vezettem, a színnek megfelelő színű kábellel, valamint a panel „SUPPLY BUS”-ából egy kábel a szalag áramellátását biztosítja, és egy csatlakozó tüskével a ledszalaghoz csatlakoztattam őket.. Ezutána GATE pineket a Raspberry pi megfelelő csatlakozóihoz vezettem. A piros színt vezérlő Mosfetet a GPIO17, a zöldet a GPIO22 a kéket pedig a GPIO24-hez. Utolsó lépésként az áramellátást biztosító 12v-os Adapter aljzatot a panel negatív valamint pozitív soraira kötöttem. 
![](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Header-with-Photo-1078x516.png)
### Debug:
A szenzor tesztelését egy olyan programmal teszteltem, amely valós időben mutatja a szenzor által látott színt. Erre a tárgytól való megfelelő távolság megállapításhoz, valamint a szenzor működésének ellenőrzése miatt volt szükség.

`import busio`  
`import adafruit_tcs34725`  
`from random import randrange`  
`import pygame`  
`import sys`  

`# Szenzor eletre keltese #`  
`i2c = busio.I2C(board.SCL, board.SDA)`  
`sensor = adafruit_tcs34725.TCS34725(i2c)`  

`while True:`  
    `R = int(sensor.color_rgb_bytes[0])`  
    `G = int(sensor.color_rgb_bytes[1])`  
    `B = int(sensor.color_rgb_bytes[2])`  
    `screen = pygame.display.set_mode((640,480))`  
    `hatter = (R,G,B)`  
    `screen.fill(hatter)`  
    `pygame.display.update()`  
    `time.sleep(0.1)`  
### Hiba lehetőség:
Amikor tükröződő tárgyra irányítom a szenzort, a program hibaüzenettel leáll.

### Források:
[Color Sensor](https://www.mouser.com/datasheet/2/737/adafruit-color-sensors-932769.pdf)  
[Led szalag bekötés](https://dordnung.de/raspberrypi-ledstrip/)  
[Shell script futtatás billenytűzettel](https://stackoverflow.com/questions/4377109/shell-script-execute-a-python-program-from-within-a-shell-script)  