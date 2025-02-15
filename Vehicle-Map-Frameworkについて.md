Vehicle Map Frameworkは、Smash Phil氏のVehicle Frameworkを利用した車両に、専用のマップを載せるためのフレームワークMODです。  
https://steamcommunity.com/sharedfiles/filedetails/?id=3426502333

ユーザー向けの機能説明はSteamワークショップを見てもらうとして、このページではどのようにマップ付きVehicleを作ればいいのか、モッダー向けの機能解説を行います。  
  
# マップ付き車両の作り方  
Vehicle Frameworkを使用したVehicleの作り方は知っていますか？ ここではその解説はしません。下のリンクをご覧ください。  
https://github.com/SmashPhil/Vehicle-Framework/wiki  

### テクスチャ
あらかじめどこにマップを表示するのか決めてテクスチャを描くべきです。1マスを128pxや256pxにして、マップの大きさと車両自体の大きさを計算しながら描きましょう。  
![Pantodon_east](https://github.com/user-attachments/assets/b280a57d-ab68-4eab-a546-2285c221557d)  
後に触れますが、擬似的に長方形でないマップも載せることができます。  
  
### VehicleBuildDef  
VehicleBuildDefはParentNameにVehicleBaseBuildable、もしくはVehicleBoatBaseBuildable（海のVehicleの場合）を指定することが推奨されます。  
これは実際には車両マップ上での建設を禁止する単一のPlaceWorkerがあるだけに過ぎません。  
```
<Vehicles.VehicleBuildDef Name="VehicleWithMapBaseBuildable" ParentName="VehicleBaseBuildable" Abstract="True">
	<placeWorkers>
		<li>VehicleInteriors.PlaceWorker_ForbidOnVehicle</li>
	</placeWorkers>
</Vehicles.VehicleBuildDef>

<Vehicles.VehicleBuildDef Name="VehicleBoatWithMapBaseBuildable" ParentName="VehicleBoatBaseBuildable" Abstract="True">
	<placeWorkers>
		<li>VehicleInteriors.PlaceWorker_ForbidOnVehicle</li>
	</placeWorkers>
</Vehicles.VehicleBuildDef>
```