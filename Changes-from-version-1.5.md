## Most important: The namespace has been changed  
To avoid confusion, the namespace has been unified to VehicleMapFramework. Yes, I should have done that at the time of release.  
Therefore, please rename all elements with the `VehicleInteriors` namespace to `VehicleMapFramework`.  
Example: `VehicleInteriors.VehicleMapProps` --> `VehicleMapFramework.VehicleMapProps`  
  
### Specification changes to vehicle overlay function  
The Togglable Overlay feature has been renamed to Opacity Overlay, and now allows you to set the opacity of overlays matched by the graphic overlay identifier added as a basic feature of the Vehicle Framework. This is because a feature to set an identifier for graphic overlays has been added.  
[Vehicle Overlay](https://github.com/oelsart/VehicleMapFramework/wiki/Vehicle-Overlay-%5B1.6%5D)