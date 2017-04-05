Das soll der NodeMCU machen
1.	Immer im Wifi verbunden sein, als client
2.	Zugriff auf das Reley-Board bei bedarf ermäglichen
Aktion:
Raspberry will ventile auf dem Node ein- und ausschalten:
1.	Node_ wach auf!!1
2.	Schalte die Raley-Karte ein
3.	Räume alle GPIOs auf Ausgangsstatus (alle auf low)
4.	Schalte alle ventile durch
a.	Entweder aktiv durch skript auf Nodemcu
b.	Oder passiv durch befehl vom Rasberry
5.	Wenn alle ventile durch sind, räume deine GPIOS auf
6.	Schlaf wieder ein, aber lass das wifi an (reley-karte aus)


