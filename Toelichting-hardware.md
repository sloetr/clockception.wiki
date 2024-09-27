Voor een prototype had ik de voorplaat zelf rond uitgezaagd en er 9 gaten in geboord, maar dit bleek net niet precies genoeg, dus laten lasersnijden is dan toch mooier en makkelijker. De positioneringsplaat voor de motoren zorgt dat alle steppers op juiste plek passen blijven zitten. 

De BKA30D-r5c steppers zijn het goedkoopst (rond de €4 via Ali). Let wel op dat je de c-versie koopt, want zonder die c heeft hij waarschijnlijk een eindstop en kan hij dus minder dan 360 graden draaien. 

De zoektocht naar de stepper driver was het meest complex. Ik begon bij A4988 drivers, maar die kunnen niet goed overweg met de specs van deze steppers. Uiteindelijk kwam ik op het spoor van AX1201728sg / VID6606 / STI6606 drivers. Echter kreeg ik die niet aan de praat, zie ook mijn forumpost hierover (https://gathering.tweakers.net/forum/list_messages/2181530). Toen bleek dat ik de driver 180 graden moest draaien en dus niet naar de oriëntatie van de tekst op de chip in de datasheet moest kijken. Dat had me een jaar aan stilstand kunnen besparen. Die drivers zijn overigens erg handig: je kan per chip 4 steppers aansturen, dus 2 sets aan wijzers. Aan 5 stuks heb je dan genoeg voor de 9 klokjes. Per wijzer heb je een STEP en DIR output nodig. Het solderen van de drivers op de SOP to DIP adapters vond ik eerst wat lastig, maar daar hielpen wat voorbeeldvideo’s weer goed bij.

Ik ben al snel stekkertjes (JST-XH2.54) gaan gebruiken om eventuele defecte chips te kunnen vervangen en de boel beter te kunnen ordenen. 
Een Arduino Mega mini is het kloppende hart van de klok. Deze voorziet in voldoende outputs (18 wijzers x 2 outputs, daarnaast I2C voor de RTC en 3 inputs voor de knoppen. De chip is met wat programmeeruitdagingen snel genoeg om de boel te draaien. Ik heb zelf geen behoefte om de klok aan WiFi te hangen, aangezien je met een RTC slechts eenmaal de tijd instelt en ik niet per se op ieder gewenst moment een animatie wil kunnen instarten. Op de Mega kom ik terug in het softwaregedeelte. 

In het kort gaan alle STEP- en DIR-signalen vanaf de Arduino met stekkertjes naar de stepper drivers. De stepper drivers zijn dan weer verbonden met alle steppers. Hier heb ik wat aansluitschema’s voor gemaakt. Vanaf de voedingsstekker loop een + en – stroomkring die de Arduino, RTC en stepper drivers van 5v voorziet. De condensator dient om eventuele spanningsdips van een matige voeding op te vangen. 

In een prototype heb ik hall sensors en magneten onder de wijzers gebruikt om daarmee een homing mechanisme te creëren. Deze bleken echter niet precies genoeg. Daarnaast vind ik het geen ramp om na een stroomstoring de wijzers zelf weer even goed te zetten. 

De wijzers heb ik laten 3D-printen omdat ik zelf geen printer heb. De drivers kunnen de wijzers geruisloos laten draaien. Toch lukte het me niet om iedere klok volledig stil te krijgen. Mogelijk door wat speling in de tandwielen van de steppers of wrijving tussen de wijzers onderling en/of behuizing.
Ik heb uiteindelijk 3 klokken gebouwd. De derde kon ik in ongeveer 5 uur compleet afbouwen, dus dat valt erg mee. Over de ontwikkeltijd moeten we het dan niet hebben 😉 

![Hardware](https://github.com/user-attachments/assets/1ddd2154-151e-48e7-8836-fd6395014342)


