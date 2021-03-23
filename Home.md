# Asinello

Ein auf die Wohnungen aller Teilnehmer verteiltes Spiel, bei dem ein virtueller Ball oder "schwarzer Peter" fortwährend weitergereicht wird.

Jeder Spieler versucht Ballbesitz zu vermeiden, indem er den Ball möglichst schnell an einen anderen Spieler abgibt.

Anfangs ergibt sich möglicherweise ein hektisches hin und her des Balls. Später liegt der Ball eventuell eine Weile in der Wohnung eines Spielers herum, bis er dort bemerkt und an einen anderen Spieler abgespielt wird.

## Projektziel

Jeder Spieler hat ein Spielgerät zu Hause, das mit allen anderen Spielgeräten vernetzt ist (z.B. über einen zentralen Spielserver). Das Gerät muss zwei Funktionen bieten:

1. Eine Eingabemöglichkeit, um den Ball an einen anderen Spieler zu "werfen", sofern man den Ball selbst gerade inne hat. Dies kann etwa über dedizierte Taster für jeden anderen Spieler realisiert sein
Eine Anzeige, ob man den Ball gerade inne hat. Dies kann z.B. über eine (blinkende) LED realisiert sein.
Optionale Anforderungen:

2. Eine Anzeige, bei welchem Spieler sich der Ball gerade befindet, z.B. über LEDs für jeden teilnehmenden Spieler.
Anzeige der Dauer des eigenen Ballbesitzes (7-Segment-Anzeigen, farbliche Codierung der Besitz-LED, Uhrzeiger, abgefahrenes Anzeigemedium)
Akustische Rückmeldung für Eingaben (Bestätigung bei erfolgreicher Ballübergabe, Fehlersignal bei Übergabeproblem)
Akustischer Hinweis auf Ballempfang / fortwährenden Ballbesitz

## Rollen

Zur [[Rollenmatrix|Rollen]]