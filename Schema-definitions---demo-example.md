# Schema Types

<details>
  <summary><strong>Table of Contents</strong></summary>

  * [Query](#query)
  * [Objects](#objects)
    * [Aircraft](#aircraft)
    * [Airline](#airline)
    * [Airport](#airport)
    * [BuyAction](#buyaction)
    * [City](#city)
    * [Country](#country)
    * [Flight](#flight)
    * [MetaAircraft](#metaaircraft)
    * [MetaAircraftMetaObj](#metaaircraftmetaobj)
    * [MetaAircraftnameObj](#metaaircraftnameobj)
    * [MetaAircraftnameTopOccurrencesObj](#metaaircraftnametopoccurrencesobj)
    * [MetaAircraftnumberOfSeatsObj](#metaaircraftnumberofseatsobj)
    * [MetaAirline](#metaairline)
    * [MetaAirlineMetaObj](#metaairlinemetaobj)
    * [MetaAirlinebasedInObj](#metaairlinebasedinobj)
    * [MetaAirlinebasedInPointingObj](#metaairlinebasedinpointingobj)
    * [MetaAirlinecodeObj](#metaairlinecodeobj)
    * [MetaAirlinecodeTopOccurrencesObj](#metaairlinecodetopoccurrencesobj)
    * [MetaAirlinehasNumberOfPlanesObj](#metaairlinehasnumberofplanesobj)
    * [MetaAirlinenameObj](#metaairlinenameobj)
    * [MetaAirlinenameTopOccurrencesObj](#metaairlinenametopoccurrencesobj)
    * [MetaAirport](#metaairport)
    * [MetaAirportMetaObj](#metaairportmetaobj)
    * [MetaAirportcodeObj](#metaairportcodeobj)
    * [MetaAirportcodeTopOccurrencesObj](#metaairportcodetopoccurrencesobj)
    * [MetaAirportinCityObj](#metaairportincityobj)
    * [MetaAirportinCityPointingObj](#metaairportincitypointingobj)
    * [MetaAirportnameObj](#metaairportnameobj)
    * [MetaAirportnameTopOccurrencesObj](#metaairportnametopoccurrencesobj)
    * [MetaBuyAction](#metabuyaction)
    * [MetaBuyActionMetaObj](#metabuyactionmetaobj)
    * [MetaBuyActionbuyerObj](#metabuyactionbuyerobj)
    * [MetaBuyActionbuyerPointingObj](#metabuyactionbuyerpointingobj)
    * [MetaBuyActionbuyerTopOccurrencesObj](#metabuyactionbuyertopoccurrencesobj)
    * [MetaBuyActionpriceObj](#metabuyactionpriceobj)
    * [MetaBuyActionsellerObj](#metabuyactionsellerobj)
    * [MetaBuyActionsellerPointingObj](#metabuyactionsellerpointingobj)
    * [MetaBuyActionsellerTopOccurrencesObj](#metabuyactionsellertopoccurrencesobj)
    * [MetaCity](#metacity)
    * [MetaCityMetaObj](#metacitymetaobj)
    * [MetaCitycoordinatesObj](#metacitycoordinatesobj)
    * [MetaCitycoordinatesTopOccurrencesObj](#metacitycoordinatestopoccurrencesobj)
    * [MetaCityinCountryObj](#metacityincountryobj)
    * [MetaCityinCountryPointingObj](#metacityincountrypointingobj)
    * [MetaCityisCapitalObj](#metacityiscapitalobj)
    * [MetaCitynameObj](#metacitynameobj)
    * [MetaCitynameTopOccurrencesObj](#metacitynametopoccurrencesobj)
    * [MetaCitypopulationObj](#metacitypopulationobj)
    * [MetaCountry](#metacountry)
    * [MetaCountryMetaObj](#metacountrymetaobj)
    * [MetaCountrynameObj](#metacountrynameobj)
    * [MetaCountrynameTopOccurrencesObj](#metacountrynametopoccurrencesobj)
    * [MetaCountrypopulationObj](#metacountrypopulationobj)
    * [MetaFlight](#metaflight)
    * [MetaFlightMetaObj](#metaflightmetaobj)
    * [MetaFlightaircraftObj](#metaflightaircraftobj)
    * [MetaFlightaircraftPointingObj](#metaflightaircraftpointingobj)
    * [MetaFlightarrivalAirportObj](#metaflightarrivalairportobj)
    * [MetaFlightarrivalAirportPointingObj](#metaflightarrivalairportpointingobj)
    * [MetaFlightdateObj](#metaflightdateobj)
    * [MetaFlightdateTopOccurrencesObj](#metaflightdatetopoccurrencesobj)
    * [MetaFlightdepartureAirportObj](#metaflightdepartureairportobj)
    * [MetaFlightdepartureAirportPointingObj](#metaflightdepartureairportpointingobj)
    * [MetaFlightestimatedFlightDurationObj](#metaflightestimatedflightdurationobj)
    * [MetaFlightflightNumberObj](#metaflightflightnumberobj)
    * [MetaFlightflightNumberTopOccurrencesObj](#metaflightflightnumbertopoccurrencesobj)
    * [MetaFlightisDelayedObj](#metaflightisdelayedobj)
    * [MetaFlightnumberOfPassengersObj](#metaflightnumberofpassengersobj)
    * [MetaPerson](#metaperson)
    * [MetaPersonMetaObj](#metapersonmetaobj)
    * [MetaPersonbirthdayObj](#metapersonbirthdayobj)
    * [MetaPersonbirthdayTopOccurrencesObj](#metapersonbirthdaytopoccurrencesobj)
    * [MetaPersonlivesInObj](#metapersonlivesinobj)
    * [MetaPersonlivesInPointingObj](#metapersonlivesinpointingobj)
    * [MetaPersonnameObj](#metapersonnameobj)
    * [MetaPersonnameTopOccurrencesObj](#metapersonnametopoccurrencesobj)
    * [MetaPersonnationalityObj](#metapersonnationalityobj)
    * [MetaPersonnationalityPointingObj](#metapersonnationalitypointingobj)
    * [MetaPlane](#metaplane)
    * [MetaPlaneMetaObj](#metaplanemetaobj)
    * [MetaPlaneaircraftObj](#metaplaneaircraftobj)
    * [MetaPlaneaircraftPointingObj](#metaplaneaircraftpointingobj)
    * [MetaPlanecodeObj](#metaplanecodeobj)
    * [MetaPlanecodeTopOccurrencesObj](#metaplanecodetopoccurrencesobj)
    * [MetaPlaneofAirlineObj](#metaplaneofairlineobj)
    * [MetaPlaneofAirlinePointingObj](#metaplaneofairlinepointingobj)
    * [Person](#person)
    * [Plane](#plane)
    * [WeaviateLocalGetActionsObj](#weaviatelocalgetactionsobj)
    * [WeaviateLocalGetMetaActionsObj](#weaviatelocalgetmetaactionsobj)
    * [WeaviateLocalGetMetaObj](#weaviatelocalgetmetaobj)
    * [WeaviateLocalGetMetaThingsObj](#weaviatelocalgetmetathingsobj)
    * [WeaviateLocalGetObj](#weaviatelocalgetobj)
    * [WeaviateLocalGetThingsObj](#weaviatelocalgetthingsobj)
    * [WeaviateLocalObj](#weaviatelocalobj)
    * [WeaviateNetworkFetchActionsObj](#weaviatenetworkfetchactionsobj)
    * [WeaviateNetworkFetchMetaActionsObj](#weaviatenetworkfetchmetaactionsobj)
    * [WeaviateNetworkFetchMetaBeaconObj](#weaviatenetworkfetchmetabeaconobj)
    * [WeaviateNetworkFetchMetaObj](#weaviatenetworkfetchmetaobj)
    * [WeaviateNetworkFetchMetaPropertiesObj](#weaviatenetworkfetchmetapropertiesobj)
    * [WeaviateNetworkFetchMetaThingsObj](#weaviatenetworkfetchmetathingsobj)
    * [WeaviateNetworkFetchObj](#weaviatenetworkfetchobj)
    * [WeaviateNetworkFetchThingsObj](#weaviatenetworkfetchthingsobj)
    * [WeaviateNetworkObj](#weaviatenetworkobj)
  * [Enums](#enums)
    * [WhereOperatorEnum](#whereoperatorenum)
  * [Scalars](#scalars)
    * [Boolean](#boolean)
    * [Float](#float)
    * [Int](#int)
    * [String](#string)

</details>

## Query (WeaviateObj)
Location of the root query

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Local</strong></td>
<td valign="top"><a href="#weaviatelocalobj">WeaviateLocalObj</a></td>
<td>

Locate on the local Weaviate

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Network</strong></td>
<td valign="top"><a href="#weaviatenetworkobj">WeaviateNetworkObj</a></td>
<td>

Locate on the Weaviate network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">networkTimeout</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

the max time to request an answer from the network. It is the time in seconds

</td>
</tr>
</tbody>
</table>

## Objects

### Aircraft

The kind of aircraft (e.g., "Boeing 747")

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

name of the aircraft

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>numberOfSeats</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

number of seats available in the aircraft.

</td>
</tr>
</tbody>
</table>

### Airline

An organization that provides flights for passengers

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

identifier for an airport

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>BasedIn</strong></td>
<td valign="top"><a href="#airlinebasedinobj">AirlineBasedInObj</a></td>
<td>

City or country where the airline is based.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Official name of the airline

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>hasNumberOfPlanes</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Number of airplanes the airline owns

</td>
</tr>
</tbody>
</table>

### Airport

An airport

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

identifier for an airport

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>InCity</strong></td>
<td valign="top"><a href="#airportincityobj">AirportInCityObj</a></td>
<td>

City where the airport lies.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Official name of the airport

</td>
</tr>
</tbody>
</table>

### BuyAction

An agent buys an object, product, or service from a seller for a price.

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>seller</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The seller of the thing

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Seller</strong></td>
<td valign="top"><a href="#buyactionsellerobj">BuyActionSellerObj</a></td>
<td>

The seller of the thing

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>price</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

The offer price of a product

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>buyer</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The buyer of the good

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Buyer</strong></td>
<td valign="top"><a href="#buyactionbuyerobj">BuyActionBuyerObj</a></td>
<td>

The buyer of the good

</td>
</tr>
</tbody>
</table>

### City

A city, place or town

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Official name of the city.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>coordinates</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The city's longitude and latitude

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>InCountry</strong></td>
<td valign="top"><a href="#cityincountryobj">CityInCountryObj</a></td>
<td>

The country the city lies in

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>population</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Number of inhabitants of the city

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>isCapital</strong></td>
<td valign="top"><a href="#boolean">Boolean</a></td>
<td>

True if the city is a capital

</td>
</tr>
</tbody>
</table>

### Country

Country

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Official name of the country

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>population</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Amount of people living in the country

</td>
</tr>
</tbody>
</table>

### Flight

An airline flight

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Aircraft</strong></td>
<td valign="top"><a href="#flightaircraftobj">FlightAircraftObj</a></td>
<td>

The kind of aircraft

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>ArrivalAirport</strong></td>
<td valign="top"><a href="#flightarrivalairportobj">FlightArrivalAirportObj</a></td>
<td>

The airport where the flight terminates

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>DepartureAirport</strong></td>
<td valign="top"><a href="#flightdepartureairportobj">FlightDepartureAirportObj</a></td>
<td>

The airport where the flight originates.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>flightNumber</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The unique identifier for a flight

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>date</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The date the person is moving

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>estimatedFlightDuration</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

The estimated time in minutes the flight will take

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>numberOfPassengers</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Total number of passengers

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>isDelayed</strong></td>
<td valign="top"><a href="#boolean">Boolean</a></td>
<td>

True if the flight is delayed

</td>
</tr>
</tbody>
</table>

### MetaAircraft

The kind of aircraft (e.g., "Boeing 747")

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metaaircraftmetaobj">MetaAircraftMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metaaircraftnameobj">MetaAircraftnameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>numberOfSeats</strong></td>
<td valign="top"><a href="#metaaircraftnumberofseatsobj">MetaAircraftnumberOfSeatsObj</a></td>
<td>

Meta information about the property "numberOfSeats"

</td>
</tr>
</tbody>
</table>

### MetaAircraftMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaAircraftnameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaaircraftnametopoccurrencesobj">MetaAircraftnameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaAircraftnameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaAircraftnumberOfSeatsObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaAirline

An organization that provides flights for passengers

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metaairlinemetaobj">MetaAirlineMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#metaairlinecodeobj">MetaAirlinecodeObj</a></td>
<td>

Meta information about the property "code"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>basedIn</strong></td>
<td valign="top"><a href="#metaairlinebasedinobj">MetaAirlinebasedInObj</a></td>
<td>

Meta information about the property "basedIn"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metaairlinenameobj">MetaAirlinenameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>hasNumberOfPlanes</strong></td>
<td valign="top"><a href="#metaairlinehasnumberofplanesobj">MetaAirlinehasNumberOfPlanesObj</a></td>
<td>

Meta information about the property "hasNumberOfPlanes"

</td>
</tr>
</tbody>
</table>

### MetaAirlineMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaAirlinebasedInObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaairlinebasedinpointingobj">MetaAirlinebasedInPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaAirlinebasedInPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaAirlinecodeObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaairlinecodetopoccurrencesobj">MetaAirlinecodeTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaAirlinecodeTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaAirlinehasNumberOfPlanesObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaAirlinenameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaairlinenametopoccurrencesobj">MetaAirlinenameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaAirlinenameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaAirport

An airport

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metaairportmetaobj">MetaAirportMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#metaairportcodeobj">MetaAirportcodeObj</a></td>
<td>

Meta information about the property "code"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>inCity</strong></td>
<td valign="top"><a href="#metaairportincityobj">MetaAirportinCityObj</a></td>
<td>

Meta information about the property "inCity"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metaairportnameobj">MetaAirportnameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
</tbody>
</table>

### MetaAirportMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaAirportcodeObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaairportcodetopoccurrencesobj">MetaAirportcodeTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaAirportcodeTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaAirportinCityObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaairportincitypointingobj">MetaAirportinCityPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaAirportinCityPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaAirportnameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaairportnametopoccurrencesobj">MetaAirportnameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaAirportnameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaBuyAction

An agent buys an object, product, or service from a seller for a price.

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metabuyactionmetaobj">MetaBuyActionMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>seller</strong></td>
<td valign="top"><a href="#metabuyactionsellerobj">MetaBuyActionsellerObj</a></td>
<td>

Meta information about the property "seller"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>price</strong></td>
<td valign="top"><a href="#metabuyactionpriceobj">MetaBuyActionpriceObj</a></td>
<td>

Meta information about the property "price"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>buyer</strong></td>
<td valign="top"><a href="#metabuyactionbuyerobj">MetaBuyActionbuyerObj</a></td>
<td>

Meta information about the property "buyer"

</td>
</tr>
</tbody>
</table>

### MetaBuyActionMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaBuyActionbuyerObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metabuyactionbuyertopoccurrencesobj">MetaBuyActionbuyerTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metabuyactionbuyerpointingobj">MetaBuyActionbuyerPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaBuyActionbuyerPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaBuyActionbuyerTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaBuyActionpriceObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaBuyActionsellerObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metabuyactionsellertopoccurrencesobj">MetaBuyActionsellerTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metabuyactionsellerpointingobj">MetaBuyActionsellerPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaBuyActionsellerPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaBuyActionsellerTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaCity

A city, place or town

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metacitymetaobj">MetaCityMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metacitynameobj">MetaCitynameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>coordinates</strong></td>
<td valign="top"><a href="#metacitycoordinatesobj">MetaCitycoordinatesObj</a></td>
<td>

Meta information about the property "coordinates"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>inCountry</strong></td>
<td valign="top"><a href="#metacityincountryobj">MetaCityinCountryObj</a></td>
<td>

Meta information about the property "inCountry"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>population</strong></td>
<td valign="top"><a href="#metacitypopulationobj">MetaCitypopulationObj</a></td>
<td>

Meta information about the property "population"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>isCapital</strong></td>
<td valign="top"><a href="#metacityiscapitalobj">MetaCityisCapitalObj</a></td>
<td>

Meta information about the property "isCapital"

</td>
</tr>
</tbody>
</table>

### MetaCityMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaCitycoordinatesObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metacitycoordinatestopoccurrencesobj">MetaCitycoordinatesTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaCitycoordinatesTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaCityinCountryObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metacityincountrypointingobj">MetaCityinCountryPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaCityinCountryPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaCityisCapitalObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>totalTrue</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

total amount of boolean value is true

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>percentageTrue</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaCitynameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metacitynametopoccurrencesobj">MetaCitynameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaCitynameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaCitypopulationObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaCountry

Country

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metacountrymetaobj">MetaCountryMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metacountrynameobj">MetaCountrynameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>population</strong></td>
<td valign="top"><a href="#metacountrypopulationobj">MetaCountrypopulationObj</a></td>
<td>

Meta information about the property "population"

</td>
</tr>
</tbody>
</table>

### MetaCountryMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaCountrynameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metacountrynametopoccurrencesobj">MetaCountrynameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaCountrynameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaCountrypopulationObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaFlight

An airline flight

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metaflightmetaobj">MetaFlightMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>aircraft</strong></td>
<td valign="top"><a href="#metaflightaircraftobj">MetaFlightaircraftObj</a></td>
<td>

Meta information about the property "aircraft"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>arrivalAirport</strong></td>
<td valign="top"><a href="#metaflightarrivalairportobj">MetaFlightarrivalAirportObj</a></td>
<td>

Meta information about the property "arrivalAirport"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>departureAirport</strong></td>
<td valign="top"><a href="#metaflightdepartureairportobj">MetaFlightdepartureAirportObj</a></td>
<td>

Meta information about the property "departureAirport"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>flightNumber</strong></td>
<td valign="top"><a href="#metaflightflightnumberobj">MetaFlightflightNumberObj</a></td>
<td>

Meta information about the property "flightNumber"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>date</strong></td>
<td valign="top"><a href="#metaflightdateobj">MetaFlightdateObj</a></td>
<td>

Meta information about the property "date"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>estimatedFlightDuration</strong></td>
<td valign="top"><a href="#metaflightestimatedflightdurationobj">MetaFlightestimatedFlightDurationObj</a></td>
<td>

Meta information about the property "estimatedFlightDuration"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>numberOfPassengers</strong></td>
<td valign="top"><a href="#metaflightnumberofpassengersobj">MetaFlightnumberOfPassengersObj</a></td>
<td>

Meta information about the property "numberOfPassengers"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>isDelayed</strong></td>
<td valign="top"><a href="#metaflightisdelayedobj">MetaFlightisDelayedObj</a></td>
<td>

Meta information about the property "isDelayed"

</td>
</tr>
</tbody>
</table>

### MetaFlightMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaFlightaircraftObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaflightaircraftpointingobj">MetaFlightaircraftPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaFlightaircraftPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaFlightarrivalAirportObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaflightarrivalairportpointingobj">MetaFlightarrivalAirportPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaFlightarrivalAirportPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaFlightdateObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaflightdatetopoccurrencesobj">MetaFlightdateTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaFlightdateTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaFlightdepartureAirportObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaflightdepartureairportpointingobj">MetaFlightdepartureAirportPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaFlightdepartureAirportPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaFlightestimatedFlightDurationObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaFlightflightNumberObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaflightflightnumbertopoccurrencesobj">MetaFlightflightNumberTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaFlightflightNumberTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaFlightisDelayedObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>totalTrue</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

total amount of boolean value is true

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>percentageTrue</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaFlightnumberOfPassengersObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

path from the root Thing or Action until class property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value occurrence

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values of found instances

</td>
</tr>
</tbody>
</table>

### MetaPerson

Person

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metapersonmetaobj">MetaPersonMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>livesIn</strong></td>
<td valign="top"><a href="#metapersonlivesinobj">MetaPersonlivesInObj</a></td>
<td>

Meta information about the property "livesIn"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>birthday</strong></td>
<td valign="top"><a href="#metapersonbirthdayobj">MetaPersonbirthdayObj</a></td>
<td>

Meta information about the property "birthday"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#metapersonnameobj">MetaPersonnameObj</a></td>
<td>

Meta information about the property "name"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>nationality</strong></td>
<td valign="top"><a href="#metapersonnationalityobj">MetaPersonnationalityObj</a></td>
<td>

Meta information about the property "nationality"

</td>
</tr>
</tbody>
</table>

### MetaPersonMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaPersonbirthdayObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metapersonbirthdaytopoccurrencesobj">MetaPersonbirthdayTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaPersonbirthdayTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaPersonlivesInObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metapersonlivesinpointingobj">MetaPersonlivesInPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaPersonlivesInPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaPersonnameObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metapersonnametopoccurrencesobj">MetaPersonnameTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaPersonnameTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaPersonnationalityObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metapersonnationalitypointingobj">MetaPersonnationalityPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaPersonnationalityPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaPlane

An airplane

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>meta</strong></td>
<td valign="top"><a href="#metaplanemetaobj">MetaPlaneMetaObj</a></td>
<td>

meta information about class object

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#metaplanecodeobj">MetaPlanecodeObj</a></td>
<td>

Meta information about the property "code"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>aircraft</strong></td>
<td valign="top"><a href="#metaplaneaircraftobj">MetaPlaneaircraftObj</a></td>
<td>

Meta information about the property "aircraft"

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>ofAirline</strong></td>
<td valign="top"><a href="#metaplaneofairlineobj">MetaPlaneofAirlineObj</a></td>
<td>

Meta information about the property "ofAirline"

</td>
</tr>
</tbody>
</table>

### MetaPlaneMetaObj

meta information about class object

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the class.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### MetaPlaneaircraftObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaplaneaircraftpointingobj">MetaPlaneaircraftPointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaPlaneaircraftPointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### MetaPlanecodeObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>topOccurrences</strong></td>
<td valign="top">[<a href="#metaplanecodetopoccurrencesobj">MetaPlanecodeTopOccurrencesObj</a>]</td>
<td>

most frequent property values

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### MetaPlanecodeTopOccurrencesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>value</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

property value of the most frequent properties

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>occurs</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

number of occurrence

</td>
</tr>
</tbody>
</table>

### MetaPlaneofAirlineObj

Property meta information

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>type</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

datatype of the property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>kind</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

The kind or suggested format based on the contextionary attached to the property.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointing</strong></td>
<td valign="top"><a href="#metaplaneofairlinepointingobj">MetaPlaneofAirlinePointingObj</a></td>
<td>

pointing to and from how many other things

</td>
</tr>
</tbody>
</table>

### MetaPlaneofAirlinePointingObj

pointing to and from how many other things

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>to</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing to

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>from</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many other classes the class is pointing from

</td>
</tr>
</tbody>
</table>

### Person

Person

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>LivesIn</strong></td>
<td valign="top"><a href="#personlivesinobj">PersonLivesInObj</a></td>
<td>

The place where the person lives in.

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>birthday</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Birthday of the person

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>name</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

Name of the person

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Nationality</strong></td>
<td valign="top"><a href="#personnationalityobj">PersonNationalityObj</a></td>
<td>

Nationality of the person

</td>
</tr>
</tbody>
</table>

### Plane

An airplane

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>uuid</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

uuid of the thing given by the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>code</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>

identifier for the plane

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Aircraft</strong></td>
<td valign="top"><a href="#planeaircraftobj">PlaneAircraftObj</a></td>
<td>

the kind of aircraft

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>OfAirline</strong></td>
<td valign="top"><a href="#planeofairlineobj">PlaneOfAirlineObj</a></td>
<td>

Airline the plane is owned by

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetActionsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Flight</strong></td>
<td valign="top">[<a href="#flight">Flight</a>]</td>
<td>

An airline flight

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>BuyAction</strong></td>
<td valign="top">[<a href="#buyaction">BuyAction</a>]</td>
<td>

An agent buys an object, product, or service from a seller for a price.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetMetaActionsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Flight</strong></td>
<td valign="top"><a href="#metaflight">MetaFlight</a></td>
<td>

An airline flight

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>BuyAction</strong></td>
<td valign="top"><a href="#metabuyaction">MetaBuyAction</a></td>
<td>

An agent buys an object, product, or service from a seller for a price.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetMetaObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Things</strong></td>
<td valign="top"><a href="#weaviatelocalgetmetathingsobj">WeaviateLocalGetMetaThingsObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">maxArraySize</td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatelocalgetmetaactionsobj">WeaviateLocalGetMetaActionsObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">maxArraySize</td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateLocalGetMetaThingsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>City</strong></td>
<td valign="top"><a href="#metacity">MetaCity</a></td>
<td>

A city, place or town

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Person</strong></td>
<td valign="top"><a href="#metaperson">MetaPerson</a></td>
<td>

Person

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Country</strong></td>
<td valign="top"><a href="#metacountry">MetaCountry</a></td>
<td>

Country

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Airport</strong></td>
<td valign="top"><a href="#metaairport">MetaAirport</a></td>
<td>

An airport

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Airline</strong></td>
<td valign="top"><a href="#metaairline">MetaAirline</a></td>
<td>

An organization that provides flights for passengers

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Plane</strong></td>
<td valign="top"><a href="#metaplane">MetaPlane</a></td>
<td>

An airplane

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Aircraft</strong></td>
<td valign="top"><a href="#metaaircraft">MetaAircraft</a></td>
<td>

The kind of aircraft (e.g., "Boeing 747")

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Things</strong></td>
<td valign="top"><a href="#weaviatelocalgetthingsobj">WeaviateLocalGetThingsObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatelocalgetactionsobj">WeaviateLocalGetActionsObj</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateLocalGetThingsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>City</strong></td>
<td valign="top">[<a href="#city">City</a>]</td>
<td>

A city, place or town

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Person</strong></td>
<td valign="top">[<a href="#person">Person</a>]</td>
<td>

Person

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Country</strong></td>
<td valign="top">[<a href="#country">Country</a>]</td>
<td>

Country

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Airport</strong></td>
<td valign="top">[<a href="#airport">Airport</a>]</td>
<td>

An airport

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Airline</strong></td>
<td valign="top">[<a href="#airline">Airline</a>]</td>
<td>

An organization that provides flights for passengers

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Plane</strong></td>
<td valign="top">[<a href="#plane">Plane</a>]</td>
<td>

An airplane

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Aircraft</strong></td>
<td valign="top">[<a href="#aircraft">Aircraft</a>]</td>
<td>

The kind of aircraft (e.g., "Boeing 747")

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">certainty</td>
<td valign="top"><a href="#float">Float</a></td>
<td>

How certain about these values?

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">limit</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the max returned values.

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">skip</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

define the amount of values to skip

</td>
</tr>
</tbody>
</table>

### WeaviateLocalObj

Type of fetch on the internal Weaviate

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Get</strong></td>
<td valign="top"><a href="#weaviatelocalgetobj">WeaviateLocalGetObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top"><a href="#weaviatelocalgetwhereinpobj">WeaviateLocalGetWhereInpObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>GetMeta</strong></td>
<td valign="top"><a href="#weaviatelocalgetmetaobj">WeaviateLocalGetMetaObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top"><a href="#weaviatelocalgetmetawhereinpobj">WeaviateLocalGetMetaWhereInpObj</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchActionsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>beacon</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchMetaActionsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>className</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchmetapropertiesobj">WeaviateNetworkFetchMetaPropertiesObj</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchMetaBeaconObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>className</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchmetapropertiesobj">WeaviateNetworkFetchMetaPropertiesObj</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchMetaObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Things</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchmetathingsobj">WeaviateNetworkFetchMetaThingsObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#weaviatenetworkintrospectwhereinpobj">WeaviateNetworkIntrospectWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatenetworkfetchmetaactionsobj">WeaviateNetworkFetchMetaActionsObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#weaviatenetworkintrospectwhereinpobj">WeaviateNetworkIntrospectWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Beacon</strong></td>
<td valign="top"><a href="#weaviatenetworkfetchmetabeaconobj">WeaviateNetworkFetchMetaBeaconObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">id</td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchMetaPropertiesObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>propertyName</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchMetaThingsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>className</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchmetapropertiesobj">WeaviateNetworkFetchMetaPropertiesObj</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Things</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchthingsobj">WeaviateNetworkFetchThingsObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#networkfetchwhereinpobj">NetworkFetchWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchactionsobj">WeaviateNetworkFetchActionsObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#networkfetchwhereinpobj">NetworkFetchWhereInpObj</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchThingsObj

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>beacon</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkObj

Type of fetch on the Weaviate network

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>Fetch</strong></td>
<td valign="top"><a href="#weaviatenetworkfetchobj">WeaviateNetworkFetchObj</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Introspect</strong></td>
<td valign="top"><a href="#weaviatenetworkfetchmetaobj">WeaviateNetworkFetchMetaObj</a></td>
<td></td>
</tr>
</tbody>
</table>

## Enums

### WhereOperatorEnum

<table>
<thead>
<th align="left">Value</th>
<th align="left">Description</th>
</thead>
<tbody>
<tr>
<td valign="top"><strong>And</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>Or</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>Equal</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>Not</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>NotEqual</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>GreaterThan</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>GreaterThanEqual</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>LessThan</strong></td>
<td></td>
</tr>
<tr>
<td valign="top"><strong>LessThanEqual</strong></td>
<td></td>
</tr>
</tbody>
</table>

## Scalars

### Boolean

The `Boolean` scalar type represents `true` or `false`.

### Float

The `Float` scalar type represents signed double-precision fractional values as specified by [IEEE 754](http://en.wikipedia.org/wiki/IEEE_floating_point). 

### Int

The `Int` scalar type represents non-fractional signed whole numeric values. Int can represent values between -(2^31) and 2^31 - 1. 

### String

The `String` scalar type represents textual data, represented as UTF-8 character sequences. The String type is most often used by GraphQL to represent free-form human-readable text.

