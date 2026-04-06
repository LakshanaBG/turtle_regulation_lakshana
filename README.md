# Turtle Regulation Project

## Part 1 - Régulation en cap

In this part, the node `set_way_point.py` subscribes to `/turtle1/pose`, stores the turtle pose, defines a waypoint at `(7,7)`, computes the desired angle using `atan2`, computes the angular error, and publishes an angular command on `/turtle1/cmd_vel` using proportional control.

### Test of different Kp values

- **Kp = 0.5**: the turtle rotates slowly and then stops. The response is stable but less reactive.
- **Kp = 2.0**: the turtle rotates faster and then stops. The response is more efficient and still stable.
- **Kp = 5.0**: the response becomes too aggressive. The turtle may over-correct, oscillate, or fail to stabilize properly.

### Chosen value

I chose **Kp = 2.0** because it gives a good compromise between speed and stability.
