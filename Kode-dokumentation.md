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
    Vi skal bruge følgende informationer fra API: 
    1. dfb
    
    > db

    * sol op på dagen
    * sol ned på dagen
    * Højeste temperatur på dagen
    * Laveste temperatur på dagen
    * Vejr typen lige nu og 5 dage frem  
    * Vindhastighed lige nu og 8 timer frem(2 timer int.) og 5 dage frem 
    * Vindretning lige nu og 8 timer frem(2 timer int.) og 5 dage frem 
    * Temperaturen lige nu og 8 timer frem(2 timer int.) og 5 dage frem
    * UV maks lige nu og 6 timer frem(2 timer int.)
    * Luftfugtighed lige nu og 6 timer frem(2 timer int.)
    * Nedbør lige nu
    * Klokken lige nu. 

    Kalder DataConversion() med rå data.
    Hvis den ikke kan få data kaldes ErrorView()

## DataConversion()
    Kalder MakeDayData() med data opdatere DayData variablen med resultatet
    Kalder MakeWeekData() med data opdatere WeekData variablen med resultatet
    Hvis vi er på mobil skal den BuildMobilView() med data
    Hvis vi er på tablet skal den BuildTabletView() med data
    Hvis vi er på pc skal den BuildPCView() med data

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
    Lyt efter click på dagknap > kalder BuildDayView()

## BuildMenu()
    Byg menu HTML

## BuildDayView()
    Byg HTML og indset data fra DataConversion()

## BuildWeekView()
    Byg HTML og indset data fra DataConversion() 
