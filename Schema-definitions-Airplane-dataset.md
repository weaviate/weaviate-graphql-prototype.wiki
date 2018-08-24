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
    * [MetaAirportnameObj](#metaairportnameobj)
    * [MetaAirportnameTopOccurrencesObj](#metaairportnametopoccurrencesobj)
    * [MetaBuyAction](#metabuyaction)
    * [MetaBuyActionMetaObj](#metabuyactionmetaobj)
    * [MetaBuyActionbuyerObj](#metabuyactionbuyerobj)
    * [MetaBuyActionpriceObj](#metabuyactionpriceobj)
    * [MetaBuyActionsellerObj](#metabuyactionsellerobj)
    * [MetaCity](#metacity)
    * [MetaCityMetaObj](#metacitymetaobj)
    * [MetaCitycoordinatesObj](#metacitycoordinatesobj)
    * [MetaCitycoordinatesTopOccurrencesObj](#metacitycoordinatestopoccurrencesobj)
    * [MetaCityinCountryObj](#metacityincountryobj)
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
    * [MetaFlightarrivalAirportObj](#metaflightarrivalairportobj)
    * [MetaFlightdateObj](#metaflightdateobj)
    * [MetaFlightdateTopOccurrencesObj](#metaflightdatetopoccurrencesobj)
    * [MetaFlightdepartureAirportObj](#metaflightdepartureairportobj)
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
    * [MetaPersonnameObj](#metapersonnameobj)
    * [MetaPersonnameTopOccurrencesObj](#metapersonnametopoccurrencesobj)
    * [MetaPersonnationalityObj](#metapersonnationalityobj)
    * [MetaPlane](#metaplane)
    * [MetaPlaneMetaObj](#metaplanemetaobj)
    * [MetaPlaneaircraftObj](#metaplaneaircraftobj)
    * [MetaPlanecodeObj](#metaplanecodeobj)
    * [MetaPlanecodeTopOccurrencesObj](#metaplanecodetopoccurrencesobj)
    * [MetaPlaneofAirlineObj](#metaplaneofairlineobj)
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
    * [WeaviateNetworkFetchObj](#weaviatenetworkfetchobj)
    * [WeaviateNetworkFetchThingsObj](#weaviatenetworkfetchthingsobj)
    * [WeaviateNetworkIntrospectActionsObj](#weaviatenetworkintrospectactionsobj)
    * [WeaviateNetworkIntrospectBeaconObj](#weaviatenetworkintrospectbeaconobj)
    * [WeaviateNetworkIntrospectObj](#weaviatenetworkintrospectobj)
    * [WeaviateNetworkIntrospectPropertiesObj](#weaviatenetworkintrospectpropertiesobj)
    * [WeaviateNetworkIntrospectThingsObj](#weaviatenetworkintrospectthingsobj)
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

Query a local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Network</strong></td>
<td valign="top"><a href="#weaviatenetworkobj">WeaviateNetworkObj</a></td>
<td>

Query a Weaviate network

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaAircraftnameObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaAircraftnameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaAircraftnumberOfSeatsObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaAirlinebasedInObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaAirlinecodeObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaAirlinecodeTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaAirlinehasNumberOfPlanesObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

</td>
</tr>
</tbody>
</table>

### MetaAirlinenameObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaAirlinenameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaAirportcodeObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaAirportcodeTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaAirportinCityObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaAirportnameObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaAirportnameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaBuyActionbuyerObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaBuyActionpriceObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

</td>
</tr>
</tbody>
</table>

### MetaBuyActionsellerObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaCitycoordinatesObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaCitycoordinatesTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaCityinCountryObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaCityisCapitalObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>totalTrue</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

total amount of boolean value is true in the dataset for this property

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

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaCitynameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaCitypopulationObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaCountrynameObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaCountrynameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaCountrypopulationObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaFlightaircraftObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaFlightarrivalAirportObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaFlightdateObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaFlightdateTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaFlightdepartureAirportObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaFlightestimatedFlightDurationObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

</td>
</tr>
</tbody>
</table>

### MetaFlightflightNumberObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaFlightflightNumberTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaFlightisDelayedObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>totalTrue</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

total amount of boolean value is true in the dataset for this property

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

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>lowest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Lowest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>highest</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Highest value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>average</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Average value found in the dataset for this property

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>sum</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

sum of values found in the dataset for this property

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaPersonbirthdayObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaPersonbirthdayTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaPersonlivesInObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaPersonnameObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaPersonnameTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaPersonnationalityObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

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

Meta information about a class object and its (filtered) objects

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

Object of the meta information about a class object and ts (filteered) objects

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
<td colspan="2" valign="top"><strong>count</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td>

how many class instances are there

</td>
</tr>
</tbody>
</table>

### MetaPlaneaircraftObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

</td>
</tr>
</tbody>
</table>

### MetaPlanecodeObj

Object for property meta information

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
<td>

total amount of found instances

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### MetaPlanecodeTopOccurrencesObj

object for most frequent property values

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

number of occurrence of this property value

</td>
</tr>
</tbody>
</table>

### MetaPlaneofAirlineObj

Object for property meta information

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
<td>

total amount of found instances

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>pointingTo</strong></td>
<td valign="top">[<a href="#string">String</a>]</td>
<td>

to which other classes the object property is pointing to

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

Type of Actions i.e. Actions classes to Get on the Local Weaviate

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetMetaActionsObj

Type of Actions i.e. Actions classes to GetMeta information of on the Local Weaviate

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetMetaObj

Type of meta function to get meta information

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
<td>

Get Meta information about Things on the Local Weaviate

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatelocalgetmetaactionsobj">WeaviateLocalGetMetaActionsObj</a></td>
<td>

Get Meta information about Actions on the Local Weaviate

</td>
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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetObj

Type of Get function to get Things on the Local Weaviate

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
<td>

Get Things on the Local Weaviate

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatelocalgetactionsobj">WeaviateLocalGetActionsObj</a></td>
<td>

Get Actions on the Local Weaviate

</td>
</tr>
</tbody>
</table>

### WeaviateLocalGetThingsObj

Type of Things i.e. Things classes on the Local Weaviate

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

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
<td colspan="2" align="right" valign="top">first</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the first x results

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">after</td>
<td valign="top"><a href="#int">Int</a></td>
<td>

Pagination option, show the results after the first x results

</td>
</tr>
</tbody>
</table>

### WeaviateLocalObj

Type of query on the local Weaviate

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
<td>

Get Things or Actions on the local weaviate

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top"><a href="#weaviatelocalgetwhereinpobj">WeaviateLocalGetWhereInpObj</a></td>
<td>

Filter options for the Get search, to convert the data to the filter input

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>GetMeta</strong></td>
<td valign="top"><a href="#weaviatelocalgetmetaobj">WeaviateLocalGetMetaObj</a></td>
<td>

Query to Get Meta information about the data in the local Weaviate instance

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top"><a href="#weaviatelocalgetmetawhereinpobj">WeaviateLocalGetMetaWhereInpObj</a></td>
<td>

Filter options for the GetMeta search, to convert the data to the filter input

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchActionsObj

Type of Actions i.e. classes to fetch on the network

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
<td>

Beacon as an Action result found in the Network

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Certainty of beacon result found in the Network has expected ontology characterisics

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchObj

Type of network fetch: e.g. Things, Actions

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
<td>

Things to fetch on the network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#networkfetchwhereinpobj">NetworkFetchWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top">[<a href="#weaviatenetworkfetchactionsobj">WeaviateNetworkFetchActionsObj</a>]</td>
<td>

Actions to fetch on the network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#networkfetchwhereinpobj">NetworkFetchWhereInpObj</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkFetchThingsObj

Type of Things i.e. classes to fetch on the network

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
<td>

Beacon as a Thing result found in the Network

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

Certainty of beacon result found in the Network has expected ontology characterisics

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkIntrospectActionsObj

Object for which Actions to introspect in the network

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
<td>

to filter on which class name

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

to filter with which certainty from 0-1

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkintrospectpropertiesobj">WeaviateNetworkIntrospectPropertiesObj</a>]</td>
<td>

Which properties to filter on

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkIntrospectBeaconObj

Object for which beacon to introspect in the network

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
<td>

to filter on which class name

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

to filter with which certainty from 0-1

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkintrospectpropertiesobj">WeaviateNetworkIntrospectPropertiesObj</a>]</td>
<td>

Which properties to filter on

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkIntrospectObj

type of object to introspect in the network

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
<td valign="top">[<a href="#weaviatenetworkintrospectthingsobj">WeaviateNetworkIntrospectThingsObj</a>]</td>
<td>

Things to introspect in the network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#weaviatenetworkintrospectwhereinpobj">WeaviateNetworkIntrospectWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Actions</strong></td>
<td valign="top"><a href="#weaviatenetworkintrospectactionsobj">WeaviateNetworkIntrospectActionsObj</a></td>
<td>

Actions to introspect in the network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">where</td>
<td valign="top">[<a href="#weaviatenetworkintrospectwhereinpobj">WeaviateNetworkIntrospectWhereInpObj</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Beacon</strong></td>
<td valign="top"><a href="#weaviatenetworkintrospectbeaconobj">WeaviateNetworkIntrospectBeaconObj</a></td>
<td>

Beacon to introspect in the network

</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">id</td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
</tbody>
</table>

### WeaviateNetworkIntrospectPropertiesObj

which properties to filter on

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
<td>

Which property name to filter properties on

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

With which certainty 0-1 to filter properties on

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkIntrospectThingsObj

Object for which Things to introspect in the network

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
<td>

to filter on which class name

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>certainty</strong></td>
<td valign="top"><a href="#float">Float</a></td>
<td>

to filter with which certainty from 0-1

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>properties</strong></td>
<td valign="top">[<a href="#weaviatenetworkintrospectpropertiesobj">WeaviateNetworkIntrospectPropertiesObj</a>]</td>
<td>

Which properties to filter on

</td>
</tr>
</tbody>
</table>

### WeaviateNetworkObj

Type of query on the Weaviate network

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
<td>

Do a fuzzy search fetch to search Things or Actions on the network weaviate

</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>Introspect</strong></td>
<td valign="top"><a href="#weaviatenetworkintrospectobj">WeaviateNetworkIntrospectObj</a></td>
<td>

To fetch meta information about the ontology of Things or Actions on the network weaviate

</td>
</tr>
</tbody>
</table>

## Enums

### WhereOperatorEnum

Enumeration object for the 'where' filter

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

