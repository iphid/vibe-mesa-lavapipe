# vibe-mesa-lavapipe

A Windows x64 build of Mesa 26.3.1's Lavapipe Vulkan driver (`vulkan_lvp.dll`) with one patch, used by
VibeEngine as its software Vulkan adapter on Windows CI runners without a GPU.

- **Source:** Mesa `mesa-26.3.1` (commit `fec8830e9c94b1d67f3d8469467d5529fb2978cd`) and LLVM 23.1.6, unmodified
  except for [`mesa-stretchdibits.patch`](mesa-stretchdibits.patch).
- **The patch** changes only `src/vulkan/wsi/wsi_common_win32.cpp`: the software swapchain presents its mapped image
  with `StretchDIBits` instead of copying it into a DIB section and `StretchBlt`ing that, which failed inside
  Windows containers.
- **The build:** static LLVM (X86 only) and static CRT, MSVC 19.51, Meson release build with PDB symbols.
  [`BUILD.md`](BUILD.md) has the full recipe and every pin.
- **Downloads:** each release holds one zip with `vulkan_lvp.dll`, `vulkan_lvp.pdb`, the patch, the recipe and the
  licenses. Release `mesa-26.3.1-stretchdibits-1`: zip SHA-256
  `d656e8d0df1ab29b6e057614a25526a229d9e8a88caca7749edad6e07d8c19d3`, DLL SHA-256
  `b13b16f97db133232e97e0b4c1b42c9be92b2735d36770cefe35e8e2857b2124`.

Mesa is under the MIT license ([`Mesa-license.rst`](Mesa-license.rst)); LLVM is under the Apache License v2.0 with
LLVM Exceptions ([`LLVM-LICENSE.TXT`](LLVM-LICENSE.TXT)). This repository is archived and accepts no issues or pull
requests.
