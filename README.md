# ZAIKIN Blood Math

`zmath` is a scalar vector library for [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
It stores coordinates as `f32` and returns `f64` from dot products and lengths. This is an independent, experimental project.

## Why use wider results?

A dot product can lose a small result even when every input is exactly representable.
For example, `4097 × 4097 − 4096 × 4098 = 1`. Rounding both products to `f32` first can produce zero.
Here each operand is widened before multiplication. This preserves the difference in this example.
The implementation still rounds when adding in `f64`, so it does not guarantee exact sums.

Blood already ships a [math package](https://github.com/anomalyco/blood/tree/v0.0.25/pkg/math).
ZAIKIN explores a different precision policy with a smaller API and no dependency beyond the standard library.

## Mesh normals

Use `polygon_normal(points)` on a slice of `zmath.Vec3`. For a model with a shared vertex buffer use
`polygon_normal_by(face) { i => mesh[i] }`. The callback reads one position per face index.
Validate each index **before** calling this function. A loader can also adapt its own vertex format
with `polygon_normal_by(vertices) { p => zmath.Vec3.new(p.x, p.y, p.z) }`.

```blood
namespace zmath.example

test "the first three vertices are collinear" {
    let mesh: [zmath.Vec3; 4] = [
        zmath.Vec3.new(0.0, 0.0, 0.0), zmath.Vec3.new(1.0, 0.0, 0.0),
        zmath.Vec3.new(0.0, 1.0, 0.0), zmath.Vec3.new(2.0, 0.0, 0.0),
    ]
    let face: [u64; 4] = [0, 1, 3, 2]
    let n = zmath.polygon_normal_by(face) { i => mesh[i] }
    assert (n ?? mesh[0]) == zmath.Vec3.new(0.0, 0.0, 1.0)
}
```

Provide one ordered, simple, planar loop. The closing edge is implicit. A repeated closing vertex is fine.
The algorithm sums signed triangle area vectors in a fan about the first vertex, using compensated
`f64` sums and a single normalization. Reversing winding flips the direction. It uses constant extra
space and a single pass. Fewer than three points, zero computed area and non-finite coordinates return `.None`.

This routine does not test planarity, repair self-intersections, handle holes or triangulate a face.
It cannot restore detail already lost when coordinates were stored as `f32`. Nearly degenerate inputs can
still suffer cancellation. Use an exact geometric predicate if your application requires one.

The [face tests](faces_tests.blood) cover two cases discussed in the Blood tracker:
[thin triangle orientation](https://github.com/anomalyco/blood/issues/10051)
and [collinear starting vertices](https://github.com/anomalyco/blood/issues/10358).
These are independent tests of this package. They do not modify the upstream implementation.

## Vector example

This is also a test you can put in a sibling `*_tests.blood` file.

```blood
namespace zmath.example

test "projection onto a unit vector" {
    let velocity = zmath.Vec3.new(3.0, 4.0, 0.0)
    let up = zmath.Vec3.new(0.0, 1.0, 0.0)
    assert velocity.dot(up) == 4.0
    assert velocity.length() == 5.0
}
```

## API and numerical behavior

| Method | Result | Contract |
| --- | --- | --- |
| `Vec2.new(x, y)`, `Vec3.new(x, y, z)` | Vector | Public `f32` fields |
| `add(v)`, `sub(v)`, `scale(k)` | Vector | Component arithmetic in `f32` |
| `dot(v)`, `length_squared()`, `length()` | `f64` | Widen before multiplying. Squared lengths of finite `f32` inputs fit in `f64`. |
| `try_normalize()` | `Option<Vec2>` or `Option<Vec3>` | Returns `.None` for signed zero vectors or any NaN/infinity. Otherwise divide in `f64` and round the components to `f32`. |
| `Vec3.cross(v)` | `Vec3` | Right-handed cross product, with each determinant evaluated in `f64` and stored in `f32` |

The coordinate convention is +X right, +Y up and −Z forward. X crossed with Y gives +Z.
Exact component equality is useful for integer-valued fixtures. The tests use an absolute tolerance of
`1e-6` for unit directions and lengths near one. There is no epsilon cutoff for tiny input vectors.
The tests assume IEEE subnormals are enabled. Arithmetic returning `f32` may overflow for out-of-range results.

## Build and test

The project pins the compiler in [package.blood](package.blood). On Linux x86-64 with
Blood 0.0.25 and Clang 16+ on the path, run from the repository root:

```sh
blood --version
blood check
blood test --engine vm
blood test --engine native --release
```

The [CI workflow](.github/workflows/vectors.yml) downloads the release for Linux x86-64,
checks its SHA-256 digest and runs both test engines. See [vectors_tests.blood](vectors_tests.blood)
for cancellation, orientation, extreme magnitudes, signed zero and non-finite cases.

## Roadmap

- [x] Pin Blood and test scalar Vec2 and Vec3 on Linux x86-64.
- [ ] Measure the same arithmetic in Blood and Rust with matching precision and input data.
- [ ] Explore Vec4, matrices, rotations and transforms with explicit convention tests.
- [ ] Evaluate SIMD only against the scalar reference and report any numerical tradeoffs.

## Ecosystem

The vector library works on its own.

Other projects: [ZAIKIN Blood Benchmarks](https://github.com/STG-44/zaikin-blood-benchmarks) · [ZAIKIN Blood ECS](https://github.com/STG-44/zaikin-blood-ecs) · [ZAIKIN Blood Vulkan](https://github.com/STG-44/zaikin-blood-vulkan) · [ZAIKIN Blood Assets](https://github.com/STG-44/zaikin-blood-assets) · [ZAIKIN Blood Physics](https://github.com/STG-44/zaikin-blood-physics) · [ZAIKIN Blood Engine](https://github.com/STG-44/zaikin-blood-engine).

## Contributing

Include a small reproducer for numeric bugs and document any changes to rounding, precision or exceptional values.
Run both test engines and include the compiler version with your results.

## License

MIT — see [LICENSE](LICENSE).
