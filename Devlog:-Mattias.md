How the Prince's Ball Works:

The Prince's ball in Katamari is maybe one of the most crucial aspects of the Game.
As a system, its actually surprisingly simple: When the ball collides with a collectable object,
it checks to see whether or not the size (can be thought of as mass) of the ball is greater than the
mass of the object. If it is greater, it sets the parent of the object to be the pivot of the ball
(which rests in the center of the ball) so that when the ball moves or rotates, the objects which have
been collected move and rotate as well, staying in the same position relative to where the collision happened.
Additionally, since the ball is constantly raycasting downward to make sure it stays above ground, the objects
get set to a new layer (9) to ensure that they are ignored by the raycast. The script also sends data to several
other scripts, notably the item thumbnail UI, which displays an image of the last picked up object.

Every 5 objects that the ball picks up, the size of the ball is increased slightly, and the Prince's model is moved
away from the ball, so that the main character isn't swallowed up by the growing ball.