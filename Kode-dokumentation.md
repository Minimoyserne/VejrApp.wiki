# Funktionsbeskrivelse ud fra flowchart

## Vejr API
    https://open-meteo.com/en/docs
    Vores API, med de oplysninger vi skal bruge (beskrevet i FetchData)
    https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m,relativehumidity_2m,precipitation,weathercode,windspeed_10m,winddirection_10m,uv_index&daily=temperature_2m_max,temperature_2m_min,sunrise,sunset&timezone=Europe%2FBerlin

#Funktioner
## InitApp() /Controller,js
    Kalder BuildLoadingScreen(),  
    Opdaterer myApp med HTML elementet med id'et "myApp",
    Kalder GeoData().

## BuildLoadingScreen() /view.js
    Byg et view der viser brugeren at siden loades.

## GeoData() /model.js
    Henter locations data med fetch.
    Kalder FetchData()
    Hvis den ikke kan få data kaldes ErrorView()

## FetchData() /model.js
    Får data fra GeoData.
    Henter data fra open-meteo API (https://open-meteo.com/en/docs) med en fetch. 
    Vi skal bruge følgende informationer fra API: 

    > sol op på dagen
    > sol ned på dagen
    > Højeste temperatur på dagen
    > Laveste temperatur på dagen
    > Vejr typen lige nu og 5 dage frem  
    > Vindhastighed lige nu og 8 timer frem(2 timer int.) og 5 dage frem 
    > Vindretning lige nu og 8 timer frem(2 timer int.) og 5 dage frem 
    > Temperaturen lige nu og 8 timer frem(2 timer int.) og 5 dage frem
    > UV maks lige nu og 6 timer frem(2 timer int.)
    > Luftfugtighed lige nu og 6 timer frem(2 timer int.)
    > Nedbør lige nu
    > Klokken lige nu. 

    Kalder DataConversion() med rå data.
    Hvis den ikke kan få data kaldes ErrorView()

## DataConversion() /controller.js
    Kalder MakeDayData() med data opdatere DayData variablen med resultatet
    Kalder MakeWeekData() med data opdatere WeekData variablen med resultatet
    Hvis vi er på mobil skal den BuildMobilView() med data
    Hvis vi er på tablet skal den BuildTabletView() med data
    Hvis vi er på pc skal den BuildPCView() med data

## MakeDayData() /controller.js
    Find DayData og send retur til DataConversion()

## MakeWeekData() /controller.js
    Find WeekData og send retur til DataConversion()

## BuildMobilView() /view.js
    Byg HTML og indset data fra DataConversion()
    Lyt efter Click på menuknap > Kalder BuildMenu()

## BuildTabletView() /view.js
    Byg HTML og indset data fra DataConversion()
    Lyt efter Click på menuknap > Kalder BuildMenu()
    Lyt efter Click på dagknap > Kalder BuildDayView()

## Kalder BuildPCView() /view.js
    Byg HTML og indset data fra DataConversion()
    Lyt efter click på ugeknap > Kalder BuildWeekView()
    Lyt efter click på dagknap > kalder BuildDayView()

## BuildMenu() /view.js
    Byg menu HTML

## BuildDayView() /view.js
    Byg HTML og indset data fra DataConversion()

## BuildWeekView() /view.js
    Byg HTML og indset data fra DataConversion() 
