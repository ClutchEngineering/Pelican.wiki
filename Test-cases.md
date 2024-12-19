# Context: [phone portrait, phone landscape, CarPlay]

## Camera mode: [north-locked, orientation-locked, 3d]

### Test case: Camera mode memory

1. Change to this camera mode.
2. Close app / disconnect CarPlay and relaunch.
- [ ] Confirm still on this camera mode.

### Test case: Camera mode detaches and animates back

1. Drag the map, keeping vehicle location in view.
- [ ] Confirm camera mode detaches and stays in this mode.
2. Tap the camera mode button to re-attach.
- [ ] Confirm camera animates back to vehicle.

### Test case: Camera mode detaches and teleports back

1. Drag the map, moving vehicle location out of view.
- [ ] Confirm camera mode detaches.
2. Tap the camera mode button to re-attach.
- [ ] Confirm camera teleports to vehicle and that location and pitch do not animate.
