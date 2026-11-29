# Rebang

This is a (WIP) matching decompilation of ProjectG, client version 645, build type ReleaseQA. This project is intended primarily for educational purposes.

## Progress

[![Decompilation progress](./docs/progress.svg)](./docs/progress.md)

## Getting Started

### Prerequisites

This project contains a Nix flake and direnv setup pointing to it. If you have both Nix and direnv configured and installed, all of the dependencies will automatically be injected into the environment whenever a shell enters the directory, after running `direnv allow` once inside of it.

Nix is *not* required to build. However, for practical reasons, Linux _is_ required to build, at least for now. A Linux VM or container setup like WSL2 should work perfectly fine. Inside your Linux environment, the following is required:

- Python 3.10 or newer
- Wine
- GNU Make
- GNU Patch
- Ruff + Ty, for `make check`
- Clang Format, for `make format`
- Git

For linting the GitHub Actions workflows,

- Actionlint
- Zizmor
- Shellcheck

### Vendored Software

- **Visual C++ 2003 SP1** (`tools/VC7.1`).
  [Professional disc 1](https://archive.org/download/X09-46364/2003-05_X09-46364_X09-17449_VSPROD1.7z),
  [Service Pack 1](https://ftp.zx.net.nz/pub/dev/microsoft-updates/vc71/VS7.1sp1-KB918007-X86.exe).

- **DirectX SDK, October 2006, build 9.15.779** (`tools/DirectX9`).
  [Microsoft installer via Internet Archive](https://archive.org/download/dxsdk_oct2006/dxsdk_oct2006.exe).

- **August 2002 Platform SDK, build 3672.1** (`tools/PlatformSDK-Aug2002`).
  - [PSDK-FULL.1.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.1.cab)
  - [PSDK-FULL.2.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.2.cab)
  - [PSDK-FULL.3.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.3.cab)
  - [PSDK-FULL.4.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.4.cab)
  - [PSDK-FULL.5.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.5.cab)
  - [PSDK-FULL.6.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.6.cab)
  - [PSDK-FULL.7.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.7.cab)
  - [PSDK-FULL.8.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.8.cab)
  - [PSDK-FULL.9.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.9.cab)
  - [PSDK-FULL.10.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.10.cab)
  - [PSDK-FULL.11.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.11.cab)
  - [PSDK-FULL.12.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.12.cab)
  - [PSDK-FULL.13.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.13.cab)
  - [PSDK-FULL.14.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.14.cab)
  - [PSDK-FULL.15.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.15.cab)
  - [PSDK-FULL.16.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.16.cab)
  - [PSDK-FULL.17.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.17.cab)
  - [PSDK-FULL.18.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.18.cab)
  - [PSDK-FULL.19.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.19.cab)
  - [PSDK-FULL.20.cab](https://download.microsoft.com/download/platformsdk/sdk/update/win98mexp/en-us/3672.1/FULL/PSDK-FULL.20.cab)

- **Windows Driver Kit 7.1.0, build 7600.16385.1** (`tools/WDK7600/lib/dbghelp.lib`).
  [Microsoft WDK ISO](https://download.microsoft.com/download/4/A/2/4A25C7D5-EFBE-4182-B6A9-AE6850409A78/GRMWDK_EN_7600_1.ISO).

- **Windows Template Library 7.5 Final, build 5333** (`tools/WTL75/include/`).
  [WTL75_5333_Final.zip](https://downloads.sourceforge.net/project/wtl/WTL%207.5/WTL%207.5%20Final/WTL75_5333_Final.zip).

- **Microsoft cvdump** (`tools/cvdump/cvdump.exe` and `tools/cvdump/LICENSE`).
  [cvdump.exe](https://raw.githubusercontent.com/microsoft/microsoft-pdb/805655a28bd8198004be2ac27e6e0290121a5e89/cvdump/cvdump.exe),
  [LICENSE](https://raw.githubusercontent.com/microsoft/microsoft-pdb/805655a28bd8198004be2ac27e6e0290121a5e89/LICENSE).

#### Source archives

| Archive | Download |
| --- | --- |
| `source/client/Fresh/third_party/libpng-1.2.8.tar.gz` | [libpng 1.2.8](https://downloads.sourceforge.net/project/libpng/libpng12/older-releases/1.2.8/libpng-1.2.8.tar.gz) |
| `source/client/Fresh/third_party/zlib-1.2.2.tar.gz` | [zlib 1.2.2](https://zlib.net/fossils/zlib-1.2.2.tar.gz) |
| `source/client/Wangreal/lib/freetype-2.2.1.zip` | [FreeType 2.2.1 (ft221.zip)](https://downloads.sourceforge.net/project/freetype/freetype2/2.2.1/ft221.zip) |
| `source/shared/LuaSystem/lua-5.1.tar.gz` | [Lua 5.1](https://www.lua.org/ftp/lua-5.1.tar.gz) |
| `source/shared/minilzo-2.02.tar.gz` | [miniLZO 2.02](https://www.oberhumer.com/opensource/lzo/download/minilzo-2.02.tar.gz) |

#### Adapted source

Some source is adapted, to varying degrees, from existing source code.

- `source/client/ProjectG/tinystr.{cpp,h}`, `tinyxml.{cpp,h}`, `tinyxmlparser.cpp`: [TinyXML 2.2.1](https://downloads.sourceforge.net/project/tinyxml/tinyxml/2.2.1/tinyxml_2_2_1.tar.gz).
- `source/shared/LuaSystem/lua_tinker/lua_tinker.{cpp,h}`: [Kwon-il Lee's LuaTinker](https://github.com/zupet/LuaTinker).
- `source/shared/mtrand1p1.h`: [Richard J. Wagner's MersenneTwister.h v1.1](https://github.com/shhyang/simbats/blob/master/MersenneTwister.h).
- `source/client/Wangreal/{source,include}/xzip` and `xunzip`: [Lucian Wischik's Zip Utils 1.3](https://wischik.com/lu/programmer/zip_utils.html).
- `source/client/ProjectG/md5.{cpp,h}`: [Colin Plumb's MD5 implementation](https://github.com/openssh/openssh-portable/blob/master/openbsd-compat/md5.c).
- `source/client/ProjectG/blowfish.{cpp,h,h2}`: [Blowfish reference implementations](https://www.schneier.com/academic/blowfish/download/).
- `source/shared/thirties/gamath.cpp`: [Dave Eberly's Wild Magic](https://www.geometrictools.com/Downloads/Downloads.html).

### Building

Whatever your local setup may be, `make` is used for most things.

```
# Build the project.
make -j"$(nproc)"

# Check the C++ formatting.
make format-check

# Fix the C++ formatting.
make format

# Check the Python build script with Ruff + Ty.
make check

# Run the verify step explicitly.
make verify

# Clean up build artifacts.
make clean
```

### How do I decompile?

There is no specific approach to decompilation. Delinked objects are lossy and do not represent the original compiler output, which also is quite lossy from the original source code. The goal is to find *a* source code that matches, ideally a *clean* source code that matches, but you can only ask for so much. A lot of the job is trial and error, ideally automated where possible.

Some documentation is available in the [docs](./docs) folder; of particular interest is probably the [troubleshooting document](./docs/troubleshooting.md).
