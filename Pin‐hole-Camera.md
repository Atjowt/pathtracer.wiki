Today I implemented a simple pin-hole camera.

When doing 3D graphics I like working with the +X right, +Y forward, +Z up coordinate system (like Blender):

```
pub const world_up: Vec3 = .{ .x = 0.0, .y = 0.0, .z = 1.0 };
pub const world_right: Vec3 = .{ .x = 1.0, .y = 0.0, .z = 0.0 };
pub const world_forward: Vec3 = .{ .x = 0.0, .y = 1.0, .z = 0.0 };
```

It is possible to define the viewport in many different ways, but I opt to provide the focal length, vertical field of view, and aspect ratio:

```
focal_length: f32,
field_of_view: f32,
aspect_ratio: f32,
```

For rotation I use good ol' euler angles. Though I skip roll to make things simpler (because who needs it, right?):

```
yaw: f32,
pitch: f32,
```