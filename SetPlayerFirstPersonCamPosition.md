**SetPlayerFirstPersonCamPosition:**
-----------------------------------

**Parameters:**
```
(
  playerid // the player id
  Float: position // the new camera position
  type // the type of the camera that will be edited
  mode // the mode that the camera will be edited
);
```

**Return Values:**
  - does not return a specific value

**Example Usage:**
```pawn
public OnPlayerConnect (playerid) {
  SetPlayerFirstPersonCamPosition (playerid, -3.0, FC_FOOT_TYPE, FC_FRONT_MODE);
  return 1;
}
```

-----------------------------------