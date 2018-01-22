### Contents
- [Animation Component](https://github.com/NTUSPMS/BinooAPI/wiki/Animation-Component)
- [Audio and Sounds](https://github.com/NTUSPMS/BinooAPI/wiki/Audio-&-Sounds)
- [Callback Events](https://github.com/NTUSPMS/BinooAPI/wiki/Callback-Events)
- [Client Control](https://github.com/NTUSPMS/BinooAPI/wiki/Client-Control)
- [Controlling Modes & Scripts](https://github.com/NTUSPMS/BinooAPI/wiki/Controlling-Modes-&-Scripts)
- [Creating GameObjects](https://github.com/NTUSPMS/BinooAPI/wiki/Creating-GameObjects)
- [Debugging](https://github.com/NTUSPMS/BinooAPI/wiki/Debugging)
- [Flow Fields](https://github.com/NTUSPMS/BinooAPI/wiki/FlowFields)
- [Interactive Objects](https://github.com/NTUSPMS/BinooAPI/wiki/Interactive-Objects)
- [Internal Variables](https://github.com/NTUSPMS/BinooAPI/wiki/Internal-Variables)
- [Lines](https://github.com/NTUSPMS/BinooAPI/wiki/Lines)
- [Math](https://github.com/NTUSPMS/BinooAPI/wiki/Math)
- [Moving and Scaling Objects](https://github.com/NTUSPMS/BinooAPI/wiki/Moving-&-Scaling-Objects)
- [Multiplayer](https://github.com/NTUSPMS/BinooAPI/wiki/Multiplayer)
- [Notifications](https://github.com/NTUSPMS/BinooAPI/wiki/Notifications)
- [PhotoSpheres](https://github.com/NTUSPMS/BinooAPI/wiki/Photospheres)
- [Player](https://github.com/NTUSPMS/BinooAPI/wiki/Player)
- [Procedural Meshes](https://github.com/NTUSPMS/BinooAPI/wiki/Procedural-meshes)
- [Queries](https://github.com/NTUSPMS/BinooAPI/wiki/Queries)
- [Saving/Loading Local Data](https://github.com/NTUSPMS/BinooAPI/wiki/Saving---Loading-local-data)
- [Server Data & Logging](https://github.com/NTUSPMS/BinooAPI/wiki/Server-Data-&-Logging)
- [Terrain](https://github.com/NTUSPMS/BinooAPI/wiki/Terrain)
- [Text](https://github.com/NTUSPMS/BinooAPI/wiki/Text)
- [Textures](https://github.com/NTUSPMS/BinooAPI/wiki/Textures)
- [Using CommandServer Commands](https://github.com/NTUSPMS/BinooAPI/wiki/Using-CommandServer-Commands)
- [Using External Data](https://github.com/NTUSPMS/BinooAPI/wiki/Using-External-Data)
- [Videos](https://github.com/NTUSPMS/BinooAPI/wiki/Videos)
- [Working with GameObjects](https://github.com/NTUSPMS/BinooAPI/wiki/Working-with-GameObjects)
- [Common Errors](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#common-errors)

***

## Example Script
    b = BinooAPI
    b:CreateSphere("red",1,3,0,0)
    b:AddGazeTarget("red")
    b:AddEvent("red","CLICK","ClickCorrect","myparams")
    function ClickCorrect(sender,params)
        b:ShowMessage("Clicked "..tostring(sender).." with params "..tostring(params))
        b:ClearObjects()
    end

More examples: https://github.com/NTUSPMS/BinooAPI

## LUA Unity API reference

### Common Errors
- "ScriptRuntimeException: attempt to call a nil value", maybe you missed "b:" in front of the method? or "math." in front of "random()"