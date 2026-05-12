Today I implemented a simple pin-hole camera.

When doing 3D graphics I like working with the +X right, +Y forward, +Z up coordinate system (like Blender).

zig```
pub const world_up: Vec3 = .{ .x = 0.0, .y = 0.0, .z = 1.0 };
pub const world_right: Vec3 = .{ .x = 1.0, .y = 0.0, .z = 0.0 };
pub const world_forward: Vec3 = .{ .x = 0.0, .y = 1.0, .z = 0.0 };
```