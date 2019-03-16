# Lets get it running

## Required
*sbt
*java jdk 1.8

## Deployment
```
$ git clone https://github.com/htw-wise-2018/Datenverarbeitung.git
$ sbt package
$ screen -S ecco_process
$ run sbt
$ jetty:start
```

Nach dem Screen Befehl kann die Console geschlossen werden und der Prozess läuft weiter.
Zur Auflisten der Hintergrundprozesse:
```
screen -ls
```


