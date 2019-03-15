# Models

### Coordinates
Ein Objekt, bestehend aus zwei Double Werten, die Longitude und Latitude entsprechen.



```{scala} 
case class Coordinates(longitude: Double, latitude: Double) {
  def getLongitude: Double = longitude
  def getLatitude: Double = latitude
}
```



### CoordinatesAndID

Ein Objekt, bestehend aus einer ID zur Identifizierung der Boje und einem Coordinates Objekt.

```{scala}
case class CoordinatesAndID(id: String, coordinates: Coordinates) {
  def getId: String = id
  def getCoordinates: Coordinates = coordinates
}
```



### MeasurementsAndPath

Ein Objekt, bestehend aus drei double Arrays für die gemessenen Werte (Salz, Druck und Temperatur) und einem Coordinates Array für den zurückgelegten Pfad der Boje.

```{scala}
case class MeasurementsAndPath(saltinessValues: Array[Double], pressureValues: Array[Double],
                               temperatureValues: Array[Double], path: Array[Coordinates]) {
  def getSaltinessValues: Array[Double] = saltinessValues
  def getPressureValues: Array[Double] = pressureValues
  def getTemperatureValues: Array[Double] = temperatureValues
  def getPath: Array[Coordinates] = path
}
```

### FloatProcessor
In unserm Projekt gibt es eine FloatProcessor Klasse, in der die Spark-Pipelines die für die REST-Schnittstellen benötigten Dateiformate erzeugen. Diese Klasse muss im Servlert initialisiert werden, da hier die Verbindungen zum Cluster und zur Datenbank aufgebaut werden. 
```{scala}
val sparkSession: SparkSession = SparkSession.builder().master("local[*]")
    .appName("FloatREST_Interface")
    .config("spark.mongodb.input.uri", "mongodb://ecco:kd23.S.W@hadoop05.f4.htw-berlin.de:27020/ecco.buoy")
    .config("spark.mongodb.output.uri", "mongodb://ecco:kd23.S.W@hadoop05.f4.htw-berlin.de:27020/ecco.buoy")
    .config("spark.ui.port", "4444")
    .getOrCreate()

...

val floats: RDD[(String, Iterable[Float])] = MongoSpark.load(sparkSession).as[Float]
    .map(float => float.floatSerialNo -> float).rdd.groupByKey()
```



Die Klasse enthält folgende Methoden:

- retrieveCoordinatesAndIDs

- retrieveMeasurementsAndPath



Die Methoden sind im Code genau Dokumentiert und sollten leicht verständlich sein.