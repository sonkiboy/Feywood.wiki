How to set up an object to be Pushed/Pulled

1) Create the object and add a Collider, box colliders are best for this as it helps visualize where the player will be positioned. 
2) Add the Pushable object script to the object, this will generate the points where the player will latch onto the object (pos/neg x and z)
3) Set the game object tag to "PushPull"
4) That's it! You can now push and pull the object with the player along its **LOCAL** x and z axis