Vehicle Map Frameworkは、Smash Phil氏のVehicle Frameworkを利用した車両に、専用のマップを載せるためのフレームワークMODです。  
[Vehicle Framework](https://steamcommunity.com/workshop/filedetails/?id=3014915404)  
[Vehicle Map Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3426502333)  

ユーザー向けの機能説明はSteamワークショップを見てもらうとして、このページではどのようにマップ付きVehicleを作ればいいのか、モッダー向けの機能解説を行います。  
基本的にはもちろん全てXMLで可能です！  
質問は、作者の[Discordサーバー](https://discord.gg/zTAv9zb65A)で受け付けています。日本のRimWorld Discordコミュニティ（RimMod相談所）でもいいよ！
  
# マップ付き車両の作り方  
Vehicle Frameworkを使用したVehicleの作り方は知っていますか？ ここではその解説はしません。下のリンクをご覧ください。  
https://github.com/SmashPhil/Vehicle-Framework/wiki  

### テクスチャ
あらかじめどこにマップを表示するのか決めてテクスチャを描くべきです。1マスを128pxや256pxにして、マップの大きさと車両自体の大きさを計算しながら描きましょう。  
<img src="https://github.com/user-attachments/assets/b280a57d-ab68-4eab-a546-2285c221557d" width="800">  
後に触れますが、擬似的に長方形でないマップも載せることができます。  
  
### VehicleBuildDef  
VehicleBuildDefはParentNameにVehicleBaseBuildable、もしくはVehicleBoatBaseBuildable（海のVehicleの場合）を指定することが推奨されます。  
これは実際には、車両マップ上での建設を禁止する単一のPlaceWorkerがあるだけに過ぎません。  
```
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
大きな海上Vehicleのため、海（Deep Water）の上に建設できるようにする以下のタグが用意されています。  
```xml
<terrainAffordanceNeeded>VMF_DeepWater</terrainAffordanceNeeded>
```
  
### VehicleDef
VehicleDefはParentNameにBaseVehiclePawnWithMap（地上のVehicleの場合）、BaseVehiclePawnWithMapHover（地上のホバーVehicleの場合）、BaseSeaVehiclePawnWithMap（海のVehicleの場合）、BaseSeaVehiclePawnWithMapHover（海のホバーVehicleの場合）を指定することが推奨されます。  
これは実際には、車両の`thingClass`の指定、レイダーが車両を使うことができるかを指定する`enabled`のタグが含まれているに過ぎません。  
```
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
  
> **_ホバーVehicleとは？_**  
> エンジンがOnの時浮いているかのように描画のオフセットが行われるVehicleです（Map Vehiclesのグリプト、パントドンのような）。  
> また、リフトファンの建設が許可されます。今のところはそれ以外の違いはありません。  
  
もう一つ必要なことは、VehicleDefに`VehicleMapFramework.VehicleMapProps`というModExtensionを指定することです。  
  
**_例（パントドン）_**  
```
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
各タグの説明をします。 
* `<size>`  
Vehicleが北向きの時を基準とした、マップサイズです。`(x,y)`  
  
* `<offset>`
Vehicleが各方向を向いている時の、Vehicleの描画位置（中央）からのオフセット（マップ中央）です。`(x,y,z)`  
8方向分の指定をすることができますが、例のように必要な分を入力すれば適宜反転したりして調節されます。  
  
* `<filledStructureCellRects>`  
指定した範囲にマップに破壊不可能かつダメージがVehicleに吸収される透明な建築物を追加します。(fillPercent=1)`(x1,y1,x2,y2)`  
これにより、実質的にマップを非長方形にすることができます。  
`<filledStructureCells>`を使って、1マスずつ指定することもできます。`(x,y)`  
_弾丸（Projectile）は、この建築物を認識します。_  
_Designator（建築時に車両マップにフォーカスする機能）は、この建築物を認識しません。_  
_この建築物の位置に重ねて他の建築物を置くことは通常できませんが、ゴッドモードの場合はできます。_  
  
* `<emptyStructureCellRects>`  
指定した範囲にマップに破壊不可能かつダメージがVehicleに吸収される透明な建築物を追加します。(fillPercent=0)`(x1,y1,x2,y2)`  
これにより、実質的にマップを非長方形にすることができます。  
`<emptyStructureCells>`を使って、1マスずつ指定することもできます。`(x,y)`  
_弾丸（Projectile）は、この建築物を認識しません。_  
_Designator（建築時に車両マップにフォーカスする機能）は、この建築物を認識しません。_  
_この建築物の位置に重ねて他の建築物を置くことは通常できませんが、ゴッドモードの場合はできます。_  
  
* `<outOfBoundsCellRects>`  
指定した範囲をマップ範囲外として設定します。`(x1,y1,x2,y2)`  
実際には`<emptyStructureCells>`と同じ建築物が設置されますが、ポーンたちはマップ範囲外と指定されたセルの1マス内側に向けて車両マップに登ってくることができます。  
また、はしごやスロープなどの建築物はマップ範囲外セルに向けてのみ設置できます。  
内部的には、マップサイズを1マス拡大した境界のセルもマップ範囲外として設定されます。  
<img src="https://github.com/user-attachments/assets/c6264f78-c3ee-43a1-8a6a-daf35cdb607c" width="500">  
  
  
* `<edgeSpace>`  
はしごやスロープなどの実際の位置から、それが描画される位置への距離を小数点で指定します。`(float)`  
8方向×4方向で距離を指定できますが、例のように必要な分を入力すれば適宜反転したりして調節されます。  
  
**_例（荷車）_**  
```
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


