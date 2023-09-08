# Funktionsbeskrivelse ud fra flowchart


## Vejr API
https://open-meteo.com/en/docs

#Funktioner
## InitApp()
    Kalder BuildLoadingScreen(),  
    Opdaterer myApp med HTML elementet med id'et "myApp",
    Kalder GeoData().

## BuildLoadingScreen()
    Byg et view der viser brugeren at siden loades.

## GeoData()
    Henter locations data med fetch.
    Kalder FetchData()
    Hvis den ikke kan få data kaldes ErrorView()

## FetchData()
    Får data fra GeoData.
    Henter data fra open-meteo API (https://open-meteo.com/en/docs) med en fetch.
    Kalder DataConversion() med rå data.
    Hvis den ikke kan få data kaldes ErrorView()

## DataConversion()
    Kalder MakeDayData() med data
    Kalder Make WeekData() med data
    Kalder BuildMobilView() med data
    Kalder BuildTabletView() med data
    Kalder BuildPCView() med data
    Gemmer nødvendig data i globale variabler.

## MakeDayData()
    Find DayData og send retur til DataConversion()

## MakeWeekData()
    Find WeekData og send retur til DataConversion()

## BuildMobilView()
    Byg HTML og indset data fra DataConversion()
    Lyt efter Click på menuknap > Kalder BuildMenu()

## Kalder BuildTabletVies()
    Byg HTML og indset data fra DataConversion()
    Lyt efter Click på menuknap > Kalder BuildMenu()
    Lyt efter Click på dagknap > Kalder BuildDayView()

## Kalder BuildPCView()
    Byg HTML og indset data fra DataConversion()
    Lyt efter click på ugeknap > Kalder BuildWeekView()
    Lyt efter click på dagknap > kalder BuildDayPCView()

## BuildMenu()
    Byg menu HTML

## BuildDayView()
    Byg HTML og indset data fra DataConversion()

## BuildWeekView()
    Byg HTML og indset data fra DataConversion()

## BuildDayPCView()
    Byg HTML og indset data fra DataConversion()
   
