- [How to Create GeneratorCell](#How%20to%20Create%20GeneratorCell)
- [Tips](#Tips)
- [Scene Tree](#Scene%20Tree)
    - [floor](#floor)
    - [doorwayN](#doorway_N)
        - [NorthDoor](#NorthDoor)
    - [wallN](#wall_N)
    - [doorwayS](#doorway_S)
        - [SouthDoor](#SouthDoor)
    - [wallS](#wall_S)
    - [doorwayE](#doorway_E)
        - [EastDoor](#EastDoor)
    - [wallE](#wall_E)
    - [doorwayW](#doorway_W)
        - [WestDoor](#WestDoor)
    - [wallW](#wall_W)

## How to Create GeneratorCell
1. Create an instantiated scene of the GeneratorCell scene located here:  res://addons/anomalyAcesGenerator/MeshLibrary/GeneratorCell/GeneratorCell.tscn
2. Save the scene in a dedicated folder in your project
3. Update the meshes in the new scene replacing walls, doorways, doors, and the floor mesh with meshes for your current project
4. Be sure to take note of the amount of area your generator cell is taking up. Using top down view you can accurately denote the x and z axis of the generator cell size
   [[/images/GeneratorCellUnits.svg]]
5. For the best results your wall meshes should touch the edges of your floor mesh

## Tips
### Grid Map Cell Size and Generator Cell
Your [Cell Size](Room%20Generator%20Configuration.md#Cell%20Size) should be determined by how many 1x1 cells it takes to build the generator scene

### Importing 3D Assets
If you have converted your 3D asset (.fbx, .gltf, .etc) into a Godot Scene, find the mesh of the object in that scene. Make that mesh unique and save it as a mesh in another location to reference it later. 

## Scene Tree

The GeneratorCell Scene consists of a number of [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html) Nodes that make up the parts of the room and a [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) that handles door animations. The following nodes need to be present for the generator to work

### floor
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the floor tiles. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### doorway_N
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the north doorway. **Note**: this should be the mesh that holds the doorway and not the door itself. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

#### NorthDoor
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh that holds the actual door mesh and not its doorway. The name of this node should always be "NorthDoor" and it should be marked as a unique name in the scene

##### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
This static body is a child of the door and should the script attached to it called "door.gd" which enables the door to be interacted with. See [[GeneratorDoor]] in the [[Custom Types]] section for more details

###### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### wall_N
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the North Wall tiles. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### doorway_S
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the South doorway. **Note**: this should be the mesh that holds the doorway and not the door itself. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody
#### SouthDoor
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh that holds the actual door mesh and not its doorway. The name of this node should always be "SouthDoor" and it should be marked as a unique name in the scene

##### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
This static body is a child of the door and should the script attached to it called "door.gd" which enables the door to be interacted with. See [[GeneratorDoor]] in the [[Custom Types]] section for more details

###### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### wall_S
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the South Wall tiles. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### doorway_E
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the east doorway. **Note**: this should be the mesh that holds the doorway and not the door itself. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody
#### EastDoor
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh that holds the actual door mesh and not its doorway. The name of this node should always be "EastDoor" and it should be marked as a unique name in the scene

##### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
This static body is a child of the door and should the script attached to it called "door.gd" which enables the door to be interacted with. See [[GeneratorDoor]] in the [[Custom Types]] section for more details

###### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### wall_E
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the East Wall tiles. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody
### doorway_W
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the west doorway. **Note**: this should be the mesh that holds the doorway and not the door itself. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody
#### WestDoor
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh that holds the actual door mesh and not its doorway. The name of this node should always be "WestDoor" and it should be marked as a unique name in the scene

##### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
This static body is a child of the door and should the script attached to it called "door.gd" which enables the door to be interacted with. See [[GeneratorDoor]] in the [[Custom Types]] section for more details

###### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody

### wall_W
Type: [MeshInstance3D](https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html)

This is the mesh instance that represents the West Wall tiles. 

#### [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html)
It should have a child that's a [StaticBody3D](https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html) that has a child that is a [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)

##### [CollisionShape3D](https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html)
Collision shape needed for physics detection and must be a child of a StaticBody