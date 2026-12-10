# MulleGraphicsImage

#### Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.

This library ties `UIImage` to the layer system and provides image file
formats. A `UIImage` becomes a `CGDrawable` and can be drawn by a
`CAImageLayer`, and `CGImage` as well as `UIBitmapImage` can be written out
as PNG, BMP or GIF.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleUI/MulleGraphicsImage.svg) [![Build Status](https://github.com/MulleUI/MulleGraphicsImage/workflows/CI/badge.svg)](//github.com/MulleUI/MulleGraphicsImage/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleGraphicsImage](https://deepwiki.com/MulleUI/MulleGraphicsImage)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-graphics-image)
* [Debugger Guide](asset/howto/debugger/mulle-graphics-image)
* [Verifier Guide](asset/howto/verifier/mulle-graphics-image)

## Usage

Load an image from disk and draw it in a `CAImageLayer`. Because MulleGraphicsImage
makes `UIImage` a `CGDrawable`, the layer renders it with its normal drawing
pipeline:

``` objc
#import <MulleGraphicsImage/MulleGraphicsImage.h>

static void   setupSceneInWindow( UIWindow *window)
{
   UIImage        *image;
   CAImageLayer   *layer;

   image = [UIImage imageWithContentsOfFileUTF8String:"parrot.png"];
   if( ! image)
      return;

   layer = [CAImageLayer layerWithFrame:[[window contentView] contentRect]];
   [layer setImage:image];

   [[window contentView] addSubview:[UIView viewWithLayer:layer]];
}
```

The concrete bitmap classes can also be written out in other formats:

``` objc
UIBitmapImage   *bitmap;

bitmap = (UIBitmapImage *) [UIImage imageWithContentsOfFileUTF8String:"parrot.png"];
[bitmap writeToBMPUTF8String:"parrot.bmp"];
[bitmap writeToGIFUTF8String:"parrot.gif"];
```

## Build the demo

The `demo/` folder is a [mulle-sde](https://mulle-sde.github.io/) project:

``` sh
cd demo
mulle-sde craft
```


### You are here

![Overview](overview.dot.svg)





## Add





### Add MulleGraphicsImage as a cmake subproject

In your code include its header:

``` c
#include <MulleGraphicsImage/MulleGraphicsImage.h>
```

Add MulleGraphicsImage and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( STDTHREADS_TAG "master" CACHE STRING "branch or tag to fetch stdthreads from")

FetchContent_Declare( STDTHREADS
   GIT_REPOSITORY 
   GIT_TAG        "${STDTHREADS_TAG}")
FetchContent_MakeAvailable( STDTHREADS)

set( PTHREAD_TAG "master" CACHE STRING "branch or tag to fetch pthread from")

FetchContent_Declare( PTHREAD
   GIT_REPOSITORY 
   GIT_TAG        "${PTHREAD_TAG}")
FetchContent_MakeAvailable( PTHREAD)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

set( ZLIB_TAG "master" CACHE STRING "branch or tag to fetch zlib from")

FetchContent_Declare( ZLIB
   GIT_REPOSITORY https://github.com/madler/zlib.git
   GIT_TAG        "${ZLIB_TAG}")
FetchContent_MakeAvailable( ZLIB)

set( MULLE__GFX_TAG "master" CACHE STRING "branch or tag to fetch mulle-gfx from")

FetchContent_Declare( MULLE__GFX
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-gfx.git
   GIT_TAG        "${MULLE__GFX_TAG}")
FetchContent_MakeAvailable( MULLE__GFX)

set( MULLE__CORE__ALL__LOAD_TAG "master" CACHE STRING "branch or tag to fetch mulle-core-all-load from")

FetchContent_Declare( MULLE__CORE__ALL__LOAD
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core-all-load.git
   GIT_TAG        "${MULLE__CORE__ALL__LOAD_TAG}")
FetchContent_MakeAvailable( MULLE__CORE__ALL__LOAD)

set( MULLE__OBJC__RUNTIME_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-runtime from")

FetchContent_Declare( MULLE__OBJC__RUNTIME
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-runtime.git
   GIT_TAG        "${MULLE__OBJC__RUNTIME_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__RUNTIME)

set( MULLE__OBJC__DEBUG_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-debug from")

FetchContent_Declare( MULLE__OBJC__DEBUG
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-debug.git
   GIT_TAG        "${MULLE__OBJC__DEBUG_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__DEBUG)

set( MULLE__OBJC__CC_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-cc from")

FetchContent_Declare( MULLE__OBJC__CC
   GIT_REPOSITORY https://github.com/mulle-cc/mulle-objc-cc.git
   GIT_TAG        "${MULLE__OBJC__CC_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__CC)

set( MULLEOBJC_TAG "master" CACHE STRING "branch or tag to fetch MulleObjC from")

FetchContent_Declare( MULLEOBJC
   GIT_REPOSITORY https://github.com/mulle-objc/MulleObjC.git
   GIT_TAG        "${MULLEOBJC_TAG}")
FetchContent_MakeAvailable( MULLEOBJC)

set( MULLEUIBASE_TAG "master" CACHE STRING "branch or tag to fetch MulleUIBase from")

FetchContent_Declare( MULLEUIBASE
   GIT_REPOSITORY https://github.com/MulleUI/MulleUIBase.git
   GIT_TAG        "${MULLEUIBASE_TAG}")
FetchContent_MakeAvailable( MULLEUIBASE)

set( M_TAG "master" CACHE STRING "branch or tag to fetch m from")

FetchContent_Declare( M
   GIT_REPOSITORY m
   GIT_TAG        "${M_TAG}")
FetchContent_MakeAvailable( M)

set( MULLECG_TAG "master" CACHE STRING "branch or tag to fetch MulleCG from")

FetchContent_Declare( MULLECG
   GIT_REPOSITORY https://github.com/MulleUI/MulleCG.git
   GIT_TAG        "${MULLECG_TAG}")
FetchContent_MakeAvailable( MULLECG)

set( MULLECA_TAG "master" CACHE STRING "branch or tag to fetch MulleCA from")

FetchContent_Declare( MULLECA
   GIT_REPOSITORY https://github.com/MulleUI/MulleCA.git
   GIT_TAG        "${MULLECA_TAG}")
FetchContent_MakeAvailable( MULLECA)

set( MULLEGRAPHICS_TAG "master" CACHE STRING "branch or tag to fetch MulleGraphics from")

FetchContent_Declare( MULLEGRAPHICS
   GIT_REPOSITORY https://github.com/MulleUI/MulleGraphics.git
   GIT_TAG        "${MULLEGRAPHICS_TAG}")
FetchContent_MakeAvailable( MULLEGRAPHICS)

set( MULLEIMAGE_TAG "master" CACHE STRING "branch or tag to fetch MulleImage from")

FetchContent_Declare( MULLEIMAGE
   GIT_REPOSITORY https://github.com/MulleUI/MulleImage.git
   GIT_TAG        "${MULLEIMAGE_TAG}")
FetchContent_MakeAvailable( MULLEIMAGE)

set( MULLE__OBJC__TOOLS_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-tools from")

FetchContent_Declare( MULLE__OBJC__TOOLS
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-tools.git
   GIT_TAG        "${MULLE__OBJC__TOOLS_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__TOOLS)

set( MULLEGRAPHICSIMAGE_TAG "master" CACHE STRING "branch or tag to fetch MulleGraphicsImage from")

FetchContent_Declare( MULLEGRAPHICSIMAGE
   GIT_REPOSITORY https://github.com/MulleUI/MulleGraphicsImage.git
   GIT_TAG        "${MULLEGRAPHICSIMAGE_TAG}")
FetchContent_MakeAvailable( MULLEGRAPHICSIMAGE)

target_link_libraries( ${PROJECT_NAME} PUBLIC MulleGraphicsImage)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:MulleUI/MulleGraphicsImage
```

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install MulleGraphicsImage and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/MulleUI/MulleGraphicsImage/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleGraphics](https://github.com/MulleUI/MulleGraphics)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [MulleImage](https://github.com/MulleUI/MulleImage)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleUI/MulleGraphicsImage/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleUI/MulleGraphicsImage/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleGraphicsImage** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



