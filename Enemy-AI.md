Enemy movement and logic will largely be controlled by the NavMesh tool within Unity. 

There are three main components we can add to objects within a scene to control the movement of an NPC. 

Navmesh Agents are objects(NPCs normally) that can move around based on the bounds of other Navmesh components. As of now, there is an attached script that has navmesh agents move between a public list of transforms, and switching to the next point on the list after getting .5 units away (this keeps the agent from stopping and abruptly moving in a new direction to make movmement look nicer. It still looks not the best though, and should most likely be adjusted).

Navmesh surfaces are surfaces that will allow an Agent to walk on them. It is notable that after adding a navmesh surface component, you must click "bake" in the component window before the surface will be designated as a true navmesh surface.

Navmesh obstacles will be avoided by navmesh agents during their pathing by an adjustable distance (which can be found and adjusted in the navmesh Agent component window).

[Official Unity NavMesh Documentation](https://docs.unity3d.com/ScriptReference/AI.NavMesh.html)


