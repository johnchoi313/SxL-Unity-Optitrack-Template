# OptiTrack rigid body tracking

**Spatial Experience Design Lab** · Unity template

Move a real prop and watch **BlueCube** follow its position and rotation in the MM127 lab model. This is a starting point for tracked tools, tangible controls and objects that leave virtual trails.

## First run

1. In Motive, confirm that the calibrated camera system sees your rigid body. Note its streaming ID, enable NatNet streaming and check the selected network interface and transmission mode.
2. Add the repository root to Unity Hub with Unity **6000.6.4f1**. Open [Spatial Experience Lab](Assets/Scenes/Spatial%20Experience%20Lab.unity).
3. Select **Client - OptiTrack**. Set the server and local addresses using the table below. Match the connection type to Motive.
4. Select **BlueCube** and set **Rigid Body Id** to the streaming ID from step 1. The scene uses `502`. Keep the Streaming Client reference assigned.
5. Press Play. Slide the prop along one axis, then rotate it in place. The cube should follow both motions. Check a second known point in the room before aligning content to furniture.

## Connect to Motive

| Client field | Saved value | When Motive is on another computer |
| --- | --- | --- |
| Server Address | 127.0.0.1 | Address of the Motive computer |
| Local Address | 127.0.0.1 | Address of the Unity computer's adapter on the tracking network |
| Connection Type | Multicast | Match Motive and use a network that carries the selected mode |

The [client prefab](Assets/optitrack-unity/OptiTrack/Prefabs/Client%20-%20OptiTrack.prefab) stores the addresses. The lab scene enables marker drawing on the client and network compensation on the cube.

## Trace a missing pose

- **Nothing moves in Motive.** Check marker visibility and confirm that Motive identifies a rigid body.
- **Motive works but Unity receives nothing.** Check streaming, interface selection and the Unity Console. Loopback addresses refer to the computer running Unity.
- **Markers appear but the cube stays still.** Compare the rigid body's numeric streaming ID with BlueCube's ID. Check the [rigid body component](Assets/optitrack-unity/OptiTrack/Scripts/OptitrackRigidBody.cs) and its [streaming client](Assets/optitrack-unity/OptiTrack/Scripts/OptitrackStreamingClient.cs).
- **Motion is correct but the model is offset.** Check the physical pivot and tracking origin. A shared room model alone does not align the two coordinate systems.

## Try a tracked drawing tool

Create a child object at the tip of the prop and give it a Trail Renderer. Adjust the child's local position until rotating the prop around its physical tip leaves the virtual tip still. Keep tracking on the parent so the next pose update preserves your tip offset.
