**SetCameraFirstPerson:**
-----------------------------------

**Parameters:**
```
(
  playerid // player id
  bool: use_in_veh // If the camera will be in first person even in vehicles (alpha)
);
```

**Return Values:**
  - does not return a specific value

**Example Usage:**
```pawn
public OnPlayerSpawn (playerid) {
  SetCameraFirstPerson (playerid, false);
  return 1;
}
```

-----------------------------------