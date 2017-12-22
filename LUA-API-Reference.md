### Contents
- [Interactive Objects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#interactive-objects)
- [Using External Objects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#using-external-objects)
- [Using External Objects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#using-external-objects)
- [Animation Component](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#animation-component)
- [Internal Variables](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#internal-variables)
- [Using CommandServer Commands](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#using-commandserver-commands)
- [Controlling Modes & Scripts](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#controlling-modes--scripts)
- [Creating GameObjects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#creating-gameobjects)
- [Procedural Meshes](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#procedural-meshes)
- [Working with GameObjects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#working-with-gameobjects)
- [Moving and Scaling Objects](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#moving--scaling-objects)
- [Working with Lines](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#working-with-lines)
- [Queries](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#queries)
- [Text](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#text)
- [Videos](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#videos)
- [PhotoSpheres](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#photospheres)
- [Server Data](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#server-data)
- [Debugging](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#debugging)
- [Audio and Sounds](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#audio--sounds)
- [Saving/Loading Local Data](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#saving--loading-local-data)
- [Working with Textures](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#working-with-textures)
- [Multiplayer](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#multiplayer)
- [Notifications](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#notifications)
- [Common Errors](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#common-errors)
- [Flow Fields](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#flowfields)
- [Terrain](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#terrain)
- [Player](https://github.com/NTUSPMS/BinooAPI/wiki/LUA-API-Reference#player)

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