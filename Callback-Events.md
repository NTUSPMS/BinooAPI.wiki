When videoplayer starts or ends, LUA method is called (if its available in the script)

- `function OnVideoStart()`

- `function OnVideoEnd()`

- `function OnVideoFailed()`
    - called when video fails to play (for example live stream url not founded)

example:
https://github.com/NTUSPMS/BinooAPI/blob/master/Callbacks/videoplayer-callback.lua
