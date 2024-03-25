// will be changed

* Entities: Station (id, name, WMO code, air temperature, wind speed, weather phenomenon, timestamp)
* ? DTOs: StationDto (id, name, WMO code, air temperature, wind speed, weather phenomenon, timestamp)
* ? Components: StationMapper (mapstruct interface)
* Services: StationService (updatingDatabase(), deliveryFeeCalculation())
* Components: WeatherData (requestData())
* Repository: StationsRepository (JpaRepository interface)
* Controllers: DeliveryController (getDeliveryFee() endpoint)
