# ZAIKIN Blood Math

A small, dependency-light mathematics foundation for real-time 3D applications written in Blood.

**Status: planning / pre-alpha.** Implementation and performance are not yet verified; this repository establishes the design and initial backlog. This is an independent community project, not an official Blood project.

## Planned scope

- Vector types (Vec2, Vec3, Vec4), arithmetic, dot/cross products, lengths and normalization.
- Mat3/Mat4, explicit row/column and transformation conventions, quaternions.
- Scalar reference implementation first; optional SIMD only after correctness and measurement.

## Roadmap

- [ ] Pin a working Blood compiler revision and document a reproducible build/test command.
- [ ] Implement Vec2 and Vec3 with edge-case tests (zero-length normalization, tolerance, NaN policy).
- [ ] Implement Vec4, matrices, rotations and transforms; test identity, inverse and composition.
- [ ] Measure scalar and optional SIMD paths; document portability and numeric error.

## First milestone: Bootstrap the compiler and implement the scalar Vec2/Vec3 API

- [ ] Record the Blood compiler version or commit, operating system and actual commands used.
- [ ] Implement add/subtract, scalar multiply, dot, Vec3 cross product, length and fallible normalization.
- [ ] Add unit tests for known values, zero length and floating-point tolerance; run them successfully.
- [ ] Document coordinate and error conventions; avoid SIMD until the scalar reference passes.

## Boundaries

No renderer, physics engine or unmeasured performance claims.

## Ecosystem

No required sibling library for the first milestone.

Other projects: [ZAIKIN Blood Benchmarks](https://github.com/STG-44/zaikin-blood-benchmarks) · [ZAIKIN Blood ECS](https://github.com/STG-44/zaikin-blood-ecs) · [ZAIKIN Blood Vulkan](https://github.com/STG-44/zaikin-blood-vulkan) · [ZAIKIN Blood Assets](https://github.com/STG-44/zaikin-blood-assets) · [ZAIKIN Blood Physics](https://github.com/STG-44/zaikin-blood-physics) · [ZAIKIN Blood Engine](https://github.com/STG-44/zaikin-blood-engine).

## Development and contributing

- English documentation and issue discussions are preferred for international contributors.
- Linux x86-64 is the first target; other platforms are goals, not confirmed support.
- Pin and document the actual Blood toolchain before introducing code. Keep source, tests, examples and benchmark results reproducible.
- Every change should include tests or a clear validation plan. Report compiler bugs with minimal reproductions and version information; do not publish secrets or third-party code without permission.
- Prefer simple, measurable implementations and small reviewed commits. Track experimental API changes explicitly.

## License

MIT — see [LICENSE](LICENSE).
