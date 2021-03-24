# Asinello

Ein auf die Wohnungen aller Teilnehmer verteiltes Spiel, bei dem ein virtueller Ball oder "schwarzer Peter" fortwährend weitergereicht wird.

Jeder Spieler versucht Ballbesitz zu vermeiden, indem er den Ball möglichst schnell an einen anderen Spieler abgibt.

Anfangs ergibt sich möglicherweise ein hektisches hin und her des Balls. Später liegt der Ball eventuell eine Weile in der Wohnung eines Spielers herum, bis er dort bemerkt und an einen anderen Spieler abgespielt wird.

[[images/IMG_20210315_101221988.jpg]]

## Projektziel

Jeder Spieler hat ein Spielgerät zu Hause, das mit allen anderen Spielgeräten vernetzt ist (z.B. über einen zentralen Spielserver). Das Gerät muss zwei Funktionen bieten:

1. Eine Eingabemöglichkeit, um den Ball an einen anderen Spieler zu "werfen", sofern man den Ball selbst gerade inne hat. Dies kann etwa über dedizierte Taster für jeden anderen Spieler realisiert sein
Eine Anzeige, ob man den Ball gerade inne hat. Dies kann z.B. über eine (blinkende) LED realisiert sein.
Optionale Anforderungen:

2. Eine Anzeige, bei welchem Spieler sich der Ball gerade befindet, z.B. über LEDs für jeden teilnehmenden Spieler.
Anzeige der Dauer des eigenen Ballbesitzes (7-Segment-Anzeigen, farbliche Codierung der Besitz-LED, Uhrzeiger, abgefahrenes Anzeigemedium)
Akustische Rückmeldung für Eingaben (Bestätigung bei erfolgreicher Ballübergabe, Fehlersignal bei Übergabeproblem)
Akustischer Hinweis auf Ballempfang / fortwährenden Ballbesitz

Eine aktuelle und detailliertere [[Definition der Projektziele ist auf einer separaten Seite.|Projektziel]]

## Rollen

Zur [[Rollenmatrix|Rollen]]

## Vorschläge für Regeldetails

Der Ball ist immer bei genau einem Spieler. Dieser Spieler kann den Ball an einen anderen Spieler abspielen.

Für die Dauer des Ballbesitzes erhält ein Spieler Minuspunkte, z.B.

kontinuierlich als Gesamtzeit des Ballbesitzes
als Anzahl angebrochener n Minuten
als Anzahl vollständiger n Minuten
eine der oben genannten Varianten aber erst nach einer initialen Karenzzeit (also keine Minuspunkte bei schneller Reaktion)
über die Dauer anschwellend oder abklingend
Alternative / Variante: Der Ball ist eine Bombe und explodiert "sporadisch". Ein Spieler ehält Minuspunkte, wenn der Ball bei ihm explodiert. Das kann ggf. optisch angekündigt werden.


Alternativ oder zusätzlich könnte der abspielende Spieler die Minuspunkte des angespielten Spielers als Pluspunkte gutgeschrieben bekommen.



Variante Minispiel Ballabgabe: Um den Ball abgeben zu können, muss eine kleine Aufgabe (z.B. angelehnt an Senso) gelöst werden.



Um die in der Grundidee angedeutete Hektik zu entschärfen, könnte der Ballbesitz in einem Zeitraster stattfinden, z.B. minütlich. Würde bedeuten: Ich bekomme den Ball. Nach 10 Sekunden wähle ich Mario als nächsten Ballbesitzer. Weitere 50 Sekunden später wechselt der Ball zu Mario.



Spielzeiträume: Zeiten / Punkte immer aufzeichnen - All Time Score. Alternativ oder zusätzlich: wöchentliche Gewinner / Verlierer oder anderweitig definierbare Zeiträume.



Klipp: jeder Spieler darf begrenzt Zeiträume definieren, in denen er keine Strafpunkte erhält (weil er arbeitet, schläft, ...) [nur als Gedanke - finde ich eigentlich doof. ;) ]