# Mesa Lavapipe for Windows

The Windows software Vulkan adapter is Mesa's Lavapipe (`vulkan_lvp.dll`), built from Mesa 26.3.1 with one
patch. It replaces SwiftShader, which crashed on Zen 4 CPUs and drew validation errors on the Windows runners
(#5021). The dependency lock file pins it as the `mesa-lavapipe` package; the build stages `vulkan_lvp.dll`
beside every graphics-linked executable, and `VulkanDevice` loads it from there through
`VK_LUNARG_direct_driver_loading`.

The archive is the release asset of the public, archived repository
[`iphid/vibe-mesa-lavapipe`](https://github.com/iphid/vibe-mesa-lavapipe), release
`mesa-26.3.1-stretchdibits-1`, and is mirrored on the NAS by URL path like every pinned package.

## The archive

`vibe-mesa-lavapipe-26.3.1-stretchdibits-1-win-x64.zip` holds, at its root:

| File | SHA-256 |
|---|---|
| `vulkan_lvp.dll` (x64, static LLVM and static CRT) | `b13b16f97db133232e97e0b4c1b42c9be92b2735d36770cefe35e8e2857b2124` |
| `vulkan_lvp.pdb` (Mesa's private symbols; LLVM has none) | `f7b5d0004d822eae1c9af32119eed584858d30a242a160e6f192358fb1933090` |
| `mesa-stretchdibits.patch` | the patch in this folder |
| `README.md` | this file |
| `LICENSES/Mesa-license.rst`, `LICENSES/LLVM-LICENSE.TXT` | Mesa (MIT) and LLVM (Apache-2.0 with LLVM exception) |

The PDB stays in the shared fetch folder; only the DLL is staged beside executables. Point a debugger's symbol
path at that folder to symbolize a Lavapipe frame.

## The patch

[`mesa-stretchdibits.patch`](mesa-stretchdibits.patch) changes only `src/vulkan/wsi/wsi_common_win32.cpp`. Upstream's
software present path copies every mapped row into a DIB section selected into a compatible DC, then `StretchBlt`s
it to the window, and reports `VK_ERROR_MEMORY_MAP_FAILED` when `StretchBlt` fails; inside the Windows runner
container that path failed. The patch drops the intermediate DC, bitmap and copy and presents the mapped image
directly with `StretchDIBits`: the mapped memory is described as a top-down 32-bit `BI_RGB` DIB whose width is
`row_pitches[0] / 4`, and only the visible extent is drawn. A missing window DC reports
`VK_ERROR_SURFACE_LOST_KHR`; a failed `StretchDIBits` still reports `VK_ERROR_MEMORY_MAP_FAILED`. The DXGI path is
unchanged.

## Building it

All of it runs in one x64 MSVC developer command prompt
(`"C:\Program Files\Microsoft Visual Studio\18\Professional\VC\Auxiliary\Build\vcvars64.bat"`).
The pinned build used MSVC 19.51.36256 (linker 14.51.36256.0), CMake 4.4.3, Ninja 1.13.2, Python 3.12 and, in a
virtual environment, Meson 1.12.1, Mako 1.4.3, MarkupSafe 3.0.4, packaging 26.4, ply 3.11 and PyYAML 6.0.4.

Sources and build tools:

| What | Where | Pin |
|---|---|---|
| Mesa | `git clone --depth 1 --branch mesa-26.3.1 https://gitlab.freedesktop.org/mesa/mesa.git` | commit `fec8830e9c94b1d67f3d8469467d5529fb2978cd` |
| LLVM | `https://github.com/llvm/llvm-project/releases/download/llvmorg-23.1.6/llvm-project-23.1.6.src.tar.xz` | SHA-256 `d3b86ab29cfb4445a6652e5c2642ccc75e04e38084dde3701d323320f35a31da` |
| win_flex_bison | `https://github.com/lexxmark/winflexbison/releases/download/v2.5.26/win_flex_bison-2.5.26.zip` | SHA-256 `d6b348e63ef2a1101298ace92f70db4ce917af9ac85afd4e822bea9aa7f9e18a` |
| glslang | `https://github.com/KhronosGroup/glslang/releases/download/16.7.0/glslang-16.7.0-windows-x86_64-release.zip` | SHA-256 `33ac52645145fe2f31f4d7bd451d9b5b8843a38d43efb8945aab49cc9fe28ae1` |

Copy `glslang.exe` to `glslangValidator.exe` beside it: this Mesa looks for the older name. Meson fetches
DirectX-Headers v1.619.1 (commit `9e393d6d8a3b30dcc6f2806ef604ec16a27b0d7e`) and zlib 1.3.1 (source SHA-256
`9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23`) through its wraps. The recipe follows
[pal1000/mesa-dist-win](https://github.com/pal1000/mesa-dist-win) at `3af7e917ceceddc272aac81e9eac359b66af14d3`
(static LLVM, static CRT, Vulkan driver `swrast`) without its Mesa patches.

1. LLVM, X86 only, static, Release:

   ```bat
   cmake -S llvm-project-23.1.6.src\llvm -B llvm-build -G Ninja ^
     -DCMAKE_BUILD_TYPE=Release -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded -DCMAKE_CXX_FLAGS=/utf-8 ^
     -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_ENABLE_PROJECTS= -DLLVM_ENABLE_RUNTIMES= ^
     -DLLVM_INCLUDE_UTILS=OFF -DLLVM_INCLUDE_RUNTIMES=OFF -DLLVM_INCLUDE_TESTS=OFF ^
     -DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_BUILD_LLVM_C_DYLIB=OFF ^
     -DLLVM_BUILD_TOOLS=OFF -DLLVM_ENABLE_DIA_SDK=OFF -DLLVM_ENABLE_RTTI=ON -DLLVM_ENABLE_ZLIB=OFF ^
     -DLLVM_ENABLE_ZSTD=OFF -DLLVM_ENABLE_LIBXML2=OFF -DLLVM_ENABLE_ASSERTIONS=OFF ^
     -DCMAKE_INSTALL_PREFIX=%CD%\llvm-install
   cmake --build llvm-build --target install llvm-config -j 12
   copy llvm-build\bin\llvm-config.exe llvm-install\bin\
   ```

2. Mesa, from the Mesa root after `git apply mesa-stretchdibits.patch`, with the virtual environment's
   `Scripts`, win_flex_bison, glslang's `bin` and `llvm-install\bin` on `PATH`:

   ```bat
   meson setup mesa-build mesa --buildtype=release -Ddebug=true -Db_ndebug=false -Db_vscrt=mt ^
     -Dplatforms=windows -Dgallium-drivers=llvmpipe -Dvulkan-drivers=swrast -Dllvm=enabled ^
     -Dshared-llvm=disabled -Dllvm-orcjit=false -Dopengl=false -Degl=disabled -Dgles1=disabled ^
     -Dgles2=disabled -Dglx=disabled -Dzstd=disabled -Dspirv-tools=disabled -Dzlib:default_library=static ^
     -Dbuild-tests=false -Dcmake_prefix_path=%CD%\llvm-install
   ninja -C mesa-build -j 12 src/gallium/targets/lavapipe/vulkan_lvp.dll
   ```

   `debug=true` only adds PDB information (`/Z7`); the build stays `/O2 /MT` with `MESA_DEBUG=0`.
   `b_ndebug=false` is Meson's default; `true` trips an upstream C4189 in `vk_frame_pacer.c`.

The DLL and PDB are `mesa-build\src\gallium\targets\lavapipe\vulkan_lvp.{dll,pdb}`. The DLL imports only system
DLLs (`KERNEL32`, `USER32`, `GDI32`, `ADVAPI32`, `SHELL32`, `ole32`, `ntdll`, `api-ms-win-core-synch-l1-2-0`), and
`StretchDIBits`, `GetDC` and `ReleaseDC` but no `StretchBlt` or `CreateDIBSection`.

## Publishing a new revision

Build as above, zip the files listed under [The archive](#the-archive) at the archive's root, publish the zip as a
new release of `iphid/vibe-mesa-lavapipe` (unarchive it for the upload, archive it again after), copy it to the
NAS mirror at its URL path, and move the `mesa-lavapipe` entry of `tools/dependencies/dependency_lock.json` to the
new URL, version and SHA-256. Run the `*Vulkan*` cases of `graphics_backend_sync_tests` on the software adapter
before landing it.
