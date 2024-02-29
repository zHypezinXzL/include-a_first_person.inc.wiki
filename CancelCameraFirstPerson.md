**CancelCameraFirstPerson:**
-----------------------------------

**Parameters:**
```
(
  playerid // player id
);
```

**Return Values:**
  - does not return a specific value

**Example Usage:**
```pawn
public OnPlayerSpawn (playerid) {
  CancelCameraFirstPerson (playerid);
  SetCameraBehindPlayer (playerid);
  return 1;
}
```

-----------------------------------