# Lets get it running

## Required
*sbt
*java jdk 1.8

## Deployment
```
$ git clone https://github.com/htw-wise-2018/Datenverarbeitung.git
$ cd Datenverarbeitung
$ screen -S ecco_process
$ sbt clean
$ sbt package
$ sbt
$ jetty:start
```

Nach dem Screen Befehl kann die Console geschlossen werden und der Prozess läuft weiter.
Zur Auflisten der Hintergrundprozesse:
```
$ screen -ls
```

Um alle Screen Prozesse zu schließen:
```
$ pkill screen
```
