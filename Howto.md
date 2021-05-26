# RaspberryPi - PLK25

## Inspiration


## Gérer les .sf2

Pour installer de nouvelles fonts, il faut déposer des fichiers nom_sans_espaces.sf2 dans `/home/pi/SF2`.

Le plus simple c'est de monter de `stfp://pi@rlpk25/home/pi/SF2` en local, ou d'envoyer les fichiers avec scp.


## Fluidweb

Pour controller fluidsynth, on peut utiliser `telnet localhost 9800` et rentrer des commandes (ex: `fonts`, `channels`, `load "/path/to/font.sf2"`)

Pour que ce soit un peu plus simple, il existe des frontaux HTML. J'ai repris le code de https://github.com/lucidbeaming/Fluidsynth-Webapp mais je n'ai jamais réussi à faire fonctionner le switch d'instrument :/ J'ai laissé le code original dans `/home/pi/fluidweb`

Du coup j'ai cloné sur https://github.com/vincent/Fluidsynth-Webapp dans `/home/pi/fluidweb2` et j'ai remplacé la liste d'instrument par une liste de SF2.
Actuellement en cliquant sur la liste ça change de font, mais ça reste sur l'instrument "par défaut" (le 0 je suppose) de cette font, donc c'est pas super utile avec les fonts polyphoniques.



