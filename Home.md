# Mitä repositorio sisältää
 Mobiiliohjelmointi kurssin lopputyö, Sääsovellus androidille (kielenä Kotlin).

# Asennus
 Kloonaa tai forkkaa repo, aja android studiolla.

# Tech

 ## Api
  Säätietojen hakuun käytetään OpenWeather apia: https://openweathermap.org/api

 ## UI
  Sovelluksen käynnistyessä näytetään SplashScreen, jonka aikakatkaisu ohjaa sovelluksen pää activityyn.
  Ulkoasu rakentuu yhdestä activitystä (MainActivity) ja kahdesta fragmentista (WeatherFragment & SearchFragment).
  Kummatkin fragmentit näytetään jatkuvasti pää-activityssä.
  Sää fragment luodaan uudestaan kun haku fragmentissä olevaan syöttökenttään annetaan uusi arvo ja painetaan hakunappia.


