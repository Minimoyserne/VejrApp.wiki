# Funktionsbeskrivelse ud fra flowchart


## Vejr API
https://open-meteo.com/en/docs

#Funktioner
## InitApp()
    Kalder BuildMobilLoading(), 
    Kalder BuildTabletLoading(),
    Kalder BuildPCLoading(), 
    Opdaterer myApp med HTML elementet med id'et "myApp",
    Kalder GeoData().

## BuildMobilLoading()
   Byg et view der viser brugeren at siden loades.

## BuildTabletLoading()
   Byg et view der viser brugeren at siden loades.

## BuildPCLoading()
   Byg et view der viser brugeren at siden loades.

## GeoData()
   Henter locations data.
   Kalder FetchData()

## FetchData()
   Henter data fra open-meteo API (https://open-meteo.com/en/docs)
   Kalder DataConversion() med rå data.
   Hvis den ikke kan få data kaldes ErrorView()