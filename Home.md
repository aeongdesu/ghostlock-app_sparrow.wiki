# GhostLock sparrow

Fork of [YuKongA/ghostlock-app](https://github.com/YuKongA/ghostlock-app) on the
`sparrow` branch. This fork carries the PICO 4 Ultra changes and the runtime
fixes used by NestLock.

## What is different from upstream

**Build target**
`kernel/target_sparrow.h` is the default `TARGET_CONFIG`. It sets the image base
to `0xffffffc008000000` and the KMI fallback to `android12-5.10`.

**Bionic flag**
`COMMON_FLAGS` includes `-D__BIONIC_NO_PAGE_SIZE_MACRO`. Without it, Bionic's
`PAGE_SIZE` macro collides with `kernel/constants.hpp`.

**Runtime fixes**
The root-script poll waits with `read -t` against `/dev/zero` instead of
`/dev/null`; the iomem cache is stamped with the profile release; stale policy
dumps are reaped; safe mode records only the modules it disabled.

**Offset handling**
Missing task offsets fail closed instead of falling back to 6.6 values.

## Build

```sh
make -C src ghostlock
```

The output is `build/native/ghostlock`. Gradle packages it as
`app/src/main/jniLibs/arm64-v8a/libghostlock.so` through
`prepareGhostlockJniLibs`.

For NestLock, the same binary is published as a release asset named
`libghostlock.so`.

## Host tests

```sh
make -C src native-host-tests
make -C src lint-tidy
```

`native-host-tests` compiles and runs on x86_64. The TCP route's spin hint is
ARM-only; on other hosts it uses `sched_yield`.

`lint-tidy` needs `ANDROID_NDK_HOME` or `NDK_ROOT`.

## Verify before release

```sh
python3 tools/cmp_disasm.py <baseline> build/native/ghostlock
```

The tool compares the attack functions. Address-only differences are expected
when strings change; instruction shape changes are not.

## Notes

`libghostlock.so` is a PIE executable renamed to `.so` so Android packages it in
`jniLibs`. It is not a JNI library and is never loaded with
`System.loadLibrary`.
