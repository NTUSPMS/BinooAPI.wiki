### Player
- void TogglePlayerMovement(bool toggle)
    - enable player movement (as in terrain level)
- Vector3 GetPlayerPosition()
    - returns (this) player position
    - result string is in format: x,y,z
- void SetPlayerPosition(float x, float y, float z)
    - sets players position
- void TweenMovePlayer(float x, float y, float z, float duration)
    - animates player position movement