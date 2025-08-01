Vehicle Map Framework is a framework mod to put a dedicated map on a vehicle that uses Smash Phil's Vehicle Framework.  
[Vehicle Framework](https://steamcommunity.com/workshop/filedetails/?id=3014915404)  
[Vehicle Map Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3426502333)  

I'll leave it to the Steam Workshop to explain the features for players, and this page will explain how to create a vehicle with a map for modders. 
Basically, of course, all of this can be done in XML!  
All questions are welcome on my [Discord](https://discord.gg/zTAv9zb65A) server.
  
# How to create a vehicle with a map  
Do you know how to create vehicles using the Vehicle Framework? I will not explain it here. Please see the link below.  
https://github.com/SmashPhil/Vehicle-Framework/wiki  

### Texture
You should decide in advance the position where the map will be displayed and draw the texture, making each square (recommend 128px or 256px), and calculating the size of the map and the size of the vehicle itself.   
<img src="https://github.com/user-attachments/assets/b280a57d-ab68-4eab-a546-2285c221557d" width="800">  
As will be mentioned later, a pseudo-non-rectangular map can also be placed.  
  
### VehicleBuildDef  
It is recommended that VehicleBuildDef specify VehicleBaseBuildable or VehicleBoatBaseBuildable (for sea vehicle) for `ParentName`.  
This is actually just having a single PlaceWorker that forbids construction on the vehicle map.
```xml
<Vehicles.VehicleBuildDef Name="VehicleWithMapBaseBuildable" ParentName="VehicleBaseBuildable" Abstract="True">
	<placeWorkers>
		<li>VehicleMapFramework.PlaceWorker_ForbidOnVehicle</li>
	</placeWorkers>
</Vehicles.VehicleBuildDef>

<Vehicles.VehicleBuildDef Name="VehicleBoatWithMapBaseBuildable" ParentName="VehicleBoatBaseBuildable" Abstract="True">
	<placeWorkers>
		<li>VehicleMapFramework.PlaceWorker_ForbidOnVehicle</li>
	</placeWorkers>
</Vehicles.VehicleBuildDef>
```
For large seavehicles, the following tags may be used to allow construction over deep water.  
```xml
<terrainAffordanceNeeded>VMF_DeepWater</terrainAffordanceNeeded>
```
  
### VehicleDef
It is recommended that VehicleDef specify BaseVehiclePawnWithMap (for land vehicle), BaseVehiclePawnWithMapHover (for land hover vehicle), BaseSeaVehiclePawnWithMap (for sea vehicle), and BaseSeaVehiclePawnWithMapHover (for sea hover vehicle) for `ParentName`.  
This actually just specifies the `thingClass` of the vehicle, and contains an `enabled` tag that specifies whether the raider can use the vehicle.  
```xml
<Vehicles.VehicleDef Name="BaseVehiclePawnWithMap" ParentName="BaseVehiclePawn" Abstract="True">
	<thingClass>VehicleMapFramework.VehiclePawnWithMap</thingClass>
	<enabled>Player</enabled>
</Vehicles.VehicleDef>

<Vehicles.VehicleDef Name="BaseVehiclePawnWithMapHover" ParentName="BaseVehiclePawn" Abstract="True">
	<thingClass>VehicleMapFramework.VehiclePawnWithMap_Hover</thingClass>
	<enabled>Player</enabled>
</Vehicles.VehicleDef>

<Vehicles.VehicleDef Name="BaseSeaVehiclePawnWithMap" ParentName="BaseSeaVehicle" Abstract="True">
	<thingClass>VehicleMapFramework.VehiclePawnWithMap</thingClass>
	<enabled>Player</enabled>
</Vehicles.VehicleDef>

<Vehicles.VehicleDef Name="BaseSeaVehiclePawnWithMapHover" ParentName="BaseSeaVehicle" Abstract="True">
	<thingClass>VehicleMapFramework.VehiclePawnWithMap_Hover</thingClass>
	<enabled>Player</enabled>
</Vehicles.VehicleDef>
```
  
> **_What is hover vehicle?_**  
> Vehicles that are offset in drawing as if they were floating when the engine is On (like Glypto and Pantodon in Map Vehicles).  
> Also, the construction of lift fan will be permitted. There are no other differences at this time.  
  
Another thing you need to do is to specify a ModExtension called `VehicleMapFramework.VehicleMapProps` in the VehicleDef.  
  
**_Example (Pantodon)_**  
```xml
<modExtensions>
	<li Class="VehicleMapFramework.VehicleMapProps">
		<size>(7,15)</size>
		<offsetNorth>(0,0,0.615234375)</offsetNorth>
		<offsetSouth>(0,0,-0.029296875)</offsetSouth>
		<offsetEast>(0.259765625,0,0.205078125)</offsetEast>
		<filledStructureCellRects>
			<li>(0,5,0,14)</li>
			<li>(6,5,6,14)</li>
		</filledStructureCellRects>
	</li>
</modExtensions>
```
Each tag is explained below.  
* `<size>`  
Map size based on when the vehicle is facing north.`(x,y)`  
  
* `<offset>`
The offset (map center) from the vehicle's drawing position (center) when the vehicle is facing each direction.`(x,y,z)`  
You can specify 8 directions, but as shown in the example, if you fill in the required values, it will be adjusted by inverting it as needed.  
  
* `<filledStructureCellRects>`  
Adds a transparent building to the map in the specified area that is indestructible and whose damage is absorbed by the vehicle.(fillPercent=1)`(x1,y1,x2,y2)`  
This virtually makes the map non-rectangular.  
You can also use `<filledStructureCells>` to specify one square at a time.`(x,y)`  
_Bullets (Projectile) recognize this building._  
_Designator (the feature that focuses on the vehicle map when you build) does not recognize this building._  
_It is usually not possible to place another building on top of this building in this position, but in god mode it is possible._  
  
* `<emptyStructureCellRects>`  
Adds a transparent building to the map in the specified area that is indestructible and whose damage is absorbed by the vehicle.(fillPercent=0)`(x1,y1,x2,y2)`  
This virtually makes the map non-rectangular.  
You can also use `<emptyStructureCells>` to specify one square at a time.`(x,y)`  
_Bullets (Projectile) **not** recognize this building._  
_Designator (the feature that focuses on the vehicle map when you build) does not recognize this building._  
_It is usually not possible to place another building on top of this building in this position, but in god mode it is possible._  
  
* `<outOfBoundsCellRects>`  
Specified area is set as out of bounds of the map.`(x1,y1,x2,y2)`  
Actually, the same buildings as `<emptyStructureCells>` will be installed, but the pawns can come up to the vehicle map towards the inside of one square of the cell designated as out of bounds of the map.  
In addition, ladders and ramps can only be placed facing to out of bounds cells.  
Internally, edge cells that are expanded by 1 than the map size are also set as out of bounds.  
<img src="https://github.com/user-attachments/assets/c6264f78-c3ee-43a1-8a6a-daf35cdb607c" width="500">  
  
  
* `<edgeSpace>`  
Specify the distance, in float value, from the actual position of the ladder or ramp to where it will be drawn.`(float)`  
You can specify the distance in 8 directions x 4 directions, but as shown in the example, if you enter the required values, it will be adjusted by inverting it as appropriate.  
  
**_Example (Cart)_**  
```xml
<edgeSpaceNorth>
	<north>0.75</north>
	<south>0.15</south>
	<east>0.3984375</east>
</edgeSpaceNorth>
<edgeSpaceEast>
	<north>0.5</north>
	<east>0.15</east>
	<west>0.5</west>
</edgeSpaceEast>
```
<img src="https://github.com/user-attachments/assets/47c275a8-9cc9-4b06-ad13-d65e5927c25d" width="300">  
<img src="https://github.com/user-attachments/assets/b4cc9a7c-725e-4644-920f-63b92dbde3ca" width="490">  


