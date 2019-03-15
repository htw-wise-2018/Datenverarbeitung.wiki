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