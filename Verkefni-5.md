### 5.1 Pushbutton (Digital Input) (2%)
* Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)?  
*þá myndi rafmagn fara framhjá viðnámi vegna þess að taki myndi fara í floating state þar sem hann er ekki með innbygt viðnám*
* Afhverju þarf pinni 2 að vera tengdur við jörð?  
*ef það væri enginn jörð þá myndi pin 2 vera í floating state*
* Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.  
*þá breyti ég bara if í low og else í high*  
[Video af verki](https://youtu.be/AJrNBMYVlBk)  
[Kóði fyrir pushbutton](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Pushbutton/push.ino)  
### 5.2 Potentiometer (Analog Input)(2%)
* Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?  
*Það er verið að vinna með high og low gildi.*  
*ADC er analog-to-digital-converter og það breytir analog gildum í digital sem sagt high eða low.*
* Hvað gerist ef við tengjum digital skynjara við analog pinna?  
*Það myndi ekki breyta miklu því analog pinni getur unnið eins og digital digital pinna.*  
[Video af verki](https://youtu.be/HXqSWalufAw)  
[Kóði fyrir potentiometer](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Potentionmeter/potentiometer.ino)  
### 5.3 Using the Serial Monitor (2%)
* Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?  
*Það þýðir hversu hratt það sendir skilaboð til að hafa samskipti við annað dót, í þessu tilviki 9600 bits á sekúndu, og ef ég breyti gildinu þá breyti ég hraða á samskiptum.*  
[Video af verki](https://youtu.be/c5rBrIACocs)  
[Kóði fyrir Serial Monitor](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Serialmonitor/serialmonitor.ino)  
### 5.4 Photoresistor (Analog Input) (2%)
* Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?  analogWrite(9, map(sensorValue, 0, 1023, 0, 255));  
*"0, 1023" er inputið og "0, 255" er outputtið, semsagt fyrri tölurnar er hversu mikið hann mun skynja og hinar eru output hversu mikið ljós á að skila eftir því hversu mikið input er*  
[Video af verki](https://youtu.be/b7tw6Er4gro)  
[Kóði fyrir Photoresistor](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Photoresistor/photoresistor.ino)  
### 5.5 Ultrasonic Distance Sensor (2%)
* Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.  
*[Hér er eingöngu sentimetra kóði](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Ultra%20sonic%20sensor/sensor.ino)*  
* Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);  
*Les frá pinna og í þessu tilfelli echopin, les hvers konar merki á að lesa high eða low, í þessu tilfelli high, og seinasti dálkurinn er biðin í míkrósekúndum.*  
[Video af verki](https://youtu.be/JgvilkP9WcI)  
### 5.6 Project 5: Mood Cue (servo motor) (2.5%)
* Hvers vegna þarf að nota rafþéttir (e. capacitor) og hvað ber að varast við notkun þeirra?  
*Þéttarinn virkar sem rafgeymir fyrir mótorinn til að nota, þannig að þegar hann ræsir tekur hann hleðslu frá þéttinum sem og Arduino hafa.*  
*Varast skal því þéttar geyma straum einsog battery og geta þar leitt gefið straum frá sér.*
* Afhverju snýst servo motor venjulega aðeins í hálfhring (180 gráður) en ekki í heilan hring (360 gráður)?  
*vegna þess að stjórnkerfið á PWM staðpúlsum er ekki fær um að koma beiðnum yfir handahófskennt svið - verður að takmarka kortlagningu púlsbreiddar til stöðu og það er skynsamlega sett upp til að kortleggja eitthvað sem tengist gagnlegu sviðinu.*  
[Video af verki](https://youtu.be/CysUmIgCRv0)  
[Kóði fyrir Servo Motor](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Servo%20motor/servomotor.ino)  
### 5.7 Project 6: Light Theremin (hátalari og ljósviðnám) (2.5%)
* Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?  
*Frequency er gefin upp í lotum á sekúndu, eða Hz. Duty cycles er prósent af þeim tíma sem merkið helst á háu stigi. Það er venjulega gefið upp sem hlutfall tímabilsins. Sem dæmi hefur 100MHz merki (100 milljónir cycles á sekúndu) 10 nanósekúndur duty cycle.*  
* Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.  
*Því tíðni er mæld í "Cycles" og hz er ein "Cycle" á sekúndu.*  
[Video af verki](https://youtu.be/a5fFH3AxT20)  
[Kóði fyrir Light Theremin](https://github.com/EliasHrafn/Verksmidja1/blob/master/Code%20for%20ardunino/Light_theremin/light_theremin.ino)  