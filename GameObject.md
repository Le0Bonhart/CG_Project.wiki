# Overview
Class for in-game objects, inherits Entity

# Constructors
* `GameObject(Game game, Point position, Vector direction)`
> Creates GameObject linked to game, with set position and direction it's facing

# Methods
* `void Move(Vector direction)`
> Moving object on given direction
* `void RotatePlanar(int axis1, int axis2, float angle)`
> Rotates object in plane, determined by 2 axes, on specified angle
* `void Rotate3D(int angleX, int angleY, int angleZ)`
> Rotates object in 3D along X, Y, Z axes
* `void SetPos(Point point)`
> Changes current position
* `void SetDir(Vector vector)`
> Changes current direction