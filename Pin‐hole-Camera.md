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

For rotation I use good ol' [euler angles](https://en.wikipedia.org/wiki/Euler_angles). Though I skip the roll, because who needs that, am-i-right?

```
yaw: f32,
pitch: f32,
```

I can then calculate the forward vector of the camera using [spherical coordinates](https://en.wikipedia.org/wiki/Spherical_coordinate_system), keeping in mind my non-standard use of coordinate system:

```
pub fn forward(camera: Camera) Vec3 {
    const cos_yaw = @cos(camera.yaw);
    const sin_yaw = @sin(camera.yaw);
    const sin_pitch = @sin(camera.pitch);
    const cos_pitch = @cos(camera.pitch);
    return .{
        .x = cos_yaw * cos_pitch,
        .y = sin_yaw * cos_pitch,
        .z = sin_pitch,
    };
}
```

Using the forward vector I can get the right vector, by making a small assumption that `world_up` will always be the up of the camera. This is common in first person-style cameras, which omit roll:
```
pub fn right(camera: Camera) Vec3 {
    return camera.forward().cross(world_up).normalize();
}
``` 