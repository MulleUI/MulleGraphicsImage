### 0.0.4









* **BREAKING**: ``_MulleGraphicsImage-provide.h`` no longer re-exports `nanosvg.h` and `nanosvgrast.h`; consumers that relied on the umbrella header to obtain them must include the nanosvg headers directly
* nanosvg headers are removed from the public header and include-directory lists, so the library no longer exposes them transitively



* Replace the verbose CMake FetchContent subproject section with concise
  mulle-sde and clib add instructions
* Fix mulle-sde links to point to https://mulle-sde.github.io/
* Add MulleUI introductory line and tidy the install/build prose


* add BRAIN.md manifest and TOC for the MulleGraphicsImage howto corpus
* add one-line summaries to the coder, debugger, and verifier howtos
* point howto local references to `asset/dox/api/toc/index.md`



* UIBitmapImage+CGImage now converts arbitrary bitmap encodings to the required RGBA layout instead of aborting
* premultiplied alpha state of the bitmap and the CGImageFlagPremultiplied texture flag are kept in sync, premultiplying straight input on upload
* converted bitmap memory is released after texture creation

### 0.0.3







* nanosvg.h and nanosvgrast.h are no longer re-exported through ``_MulleGraphicsImage-provide.h`;` include them directly when needed
* **BREAKING**: consumers that relied on the umbrella header to transitively obtain the nanosvg headers must add an explicit include
* remove the nanosvg headers from the public headers and include directories

### 0.0.2





* document UIImage as a CGDrawable usable with CAImageLayer
* add PNG/BMP/GIF writer usage examples to the README
