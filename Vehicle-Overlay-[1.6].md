# Opacity Overlay

Vehicle Framework has a feature to render additional graphics on the vehicle. It is used for rotating helicopter propellers, etc.  
In the Vehicle Map Framework, a CompClass is implemented to add an overlay with a slider to set the opacity, assuming that the upper structure (roof) will be rendered on top of the vehicle map.
  
Add the graphic overlay to `<drawProperties>` in VehicleDef.  
**_Example (Pantodon)_**  
```xml
<drawProperties>
	<graphicOverlays>
		<li>
			<identifier>Upper</identifier>
			<graphicData>
				<texPath>MapVehicles/Pantodon/Upper</texPath>
				<graphicClass>VehicleMapFramework.Graphic_VehicleOpacity</graphicClass>
				<shaderType>CutoutComplexPattern</shaderType>
				<pattern>VMF_RGBMask</pattern>
				<layer>1500</layer>
				<drawSize>(10, 20)</drawSize>
			</graphicData>
		</li>
	</graphicOverlays>
</drawProperties>
```  
* `<identifier>` should be a unique string to add an overlay to the vehicle.  
* Specify `VehicleMapFramework.Graphic_VehicleOpacity` for `<graphicClass>`  
* The `<layer>` tag needs to be about 1500 to appear above the things on the vehicle map. If it is too large, it will come behind the camera.  

Add the following statement to comps with the same `<identifier>` as the graphic overlay.
**_Example (Pantodon)_**  
```xml
<li Class="VehicleMapFramework.CompProperties_OpacityOverlay">
	<identifier>Upper</identifier>
	<label>upper</label>
</li>
```  
* `<label>` specifies a label to be displayed in the gizmo to adjust the opacity of the overlay.  
  
### Engine Light Overlay  
This is not really related to the vehicle map feature, but is a feature I personally created to enhance the visual appearance of Glypto.  
This is a feature that allows togglable overlays to be displayed when the vehicle's engine is turned on or when the vehicle is in flight, instead of gizmo operation.  
  
Add the graphic overlay to `<drawProperties>` in VehicleDef.  
**_Example (Glypto)_**  
```xml
<drawProperties>
	<graphicOverlays>
		<li>
			<identifier>Light</identifier>
			<graphicData>
				<texPath>MapVehicles/Glypto/Light</texPath>
				<graphicClass>VehicleMapFramework.Graphic_VehicleOpacity</graphicClass>
				<shaderType>CutoutComplexPattern</shaderType>
				<pattern>VMF_RGBMask</pattern>
				<drawSize>(12, 16)</drawSize>
			</graphicData>
		</li>
	</graphicOverlays>
</drawProperties>
```  
Add the following statement to comps with the same `<identifier>` as the graphic overlay.  
**_Example (Glypto)_**  
```xml
<li Class="VehicleMapFramework.CompProperties_EngineLightOverlay">
	<identifier>Light</identifier>
	<label>light</label>
	<engineOnOpacity>0.65</engineOnOpacity>
	<inFlightOpacity>1</inFlightOpacity>
	<ignitionDuration>150</ignitionDuration>
</li>
```  
`<engineOnOpacity>` sets the opacity of the overlay while the vehicle's engine is turned on.  
`<inFlightOpacity>` sets the opacity of the overlay while the vehicle is in flight.  
`<ignitionDuration>` specifies the tick count from the time the vehicle's engine is started until it reaches the opacity set by `<engineOnOpacity>`.  
The other statements are the same as for `CompProperties_OpacityOverlay`. There is no need to set `layer` high if you don't need to display on top of the vehicle map.