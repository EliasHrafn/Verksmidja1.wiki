### 5.1 Pushbutton (Digital Input) (2%)
* Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)?  
*þá myndi rafmagn fara framhjá viðnámi vegna þess að taki myndi fara í floating state þar sem hann er ekki með innbygt viðnám*
* Afhverju þarf pinni 2 að vera tengdur við jörð?  
*ef það væri enginn jörð þá myndi pin 2 vera í floating state*
* Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.  
*þá breyti ég bara if í low og else í high*
[Video af verki]()
[Kóði fyrir pushbutton]()
### 5.2 Potentiometer (Analog Input)(2%)
* Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
* Hvað gerist ef við tengjum digital skynjara við analog pinna?  
[Video af verki]()
[Kóði fyrir potentiometer]()
### 5.3 Using the Serial Monitor (2%)
* Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?  
[Video af verki]()
[Kóði fyrir pushbutton]()
### 5.4 Photoresistor (Analog Input) (2%)
* Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?  analogWrite(9, map(sensorValue, 0, 1023, 0, 255));  
[Video af verki]()
[Kóði fyrir pushbutton]()
### 5.5 Ultrasonic Distance Sensor (2%)
* Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
* Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);  
[Video af verki]()
[Kóði fyrir pushbutton]()
### 5.6 Project 5: Mood Cue (servo motor) (2.5%)
* Hvers vegna þarf að nota rafþéttir (e. capacitor) og hvað ber að varast við notkun þeirra?
* Afhverju snýst servo motor venjulega aðeins í hálfhring (180 gráður) en ekki í heilan hring (360 gráður)?  
[Video af verki]()
[Kóði fyrir pushbutton]()
### 5.7 Project 6: Light Theremin (hátalari og ljósviðnám) (2.5%)
* Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
* Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.