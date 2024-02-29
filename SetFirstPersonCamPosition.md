**SetFirstPersonCamPosition:**
-----------------------------------

**Parameters:**
```
(
  Float: position // the new camera position
  type // the [type](https://github.com/zHypezinXzL/include-a_first_person.inc/wiki/CAM-TYPES) of the camera that will be edited
  mode // the [mode]() that the camera will be edited
);
```

**Return Values:**
  - does not return a specific value

**Example Usage:**
```pawn
public OnGameModeInit () {
  SetFirstPersonCamPosition (0.28, FC_FOOT_TYPE, FC_FRONT_MODE);
  return 1;
}
```

-----------------------------------