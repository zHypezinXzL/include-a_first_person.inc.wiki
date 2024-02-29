**IsPlayerInFirstPerson:**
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
  if (IsPlayerInFirstPerson (playerid) {
    CancelCameraFirstPerson (playerid);
    SetCameraBehindPlayer (playerid);
  } else {
    SetFirstPersonCamPosition (playerid);
  }
  return 1;
}
```

-----------------------------------