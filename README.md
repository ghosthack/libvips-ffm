# libvips-ffm

libvips 8.18 for Java, with the native libraries (8.18.3) included. Nothing to install and no JNI: the bindings
use Panama FFM. Needs JDK 26.

## Use

```xml
<dependency>
  <groupId>io.github.ghosthack</groupId>
  <artifactId>libvips-ffm</artifactId>
  <version>8.18.3-0.1.4</version>
</dependency>
<dependency>
  <groupId>io.github.ghosthack</groupId>
  <artifactId>libvips-ffm-natives</artifactId>
  <version>8.18.3-0.1.4</version>
  <classifier>macos-arm64</classifier>
  <scope>runtime</scope>
</dependency>
```

Classifiers: `macos-arm64`, `windows-x64` and `linux-x64` (glibc).

Run with `--enable-native-access=ALL-UNNAMED`. On the module path, run with
`--enable-native-access=libvips.ffm` and declare both modules:

```java
module your.application {
    requires libvips.ffm;
    requires libvips.ffm.natives;
}
```

Close every `VipsImage`. Nothing is computed until a result is written.

```java
import io.github.ghosthack.libvipsffm.VipsImage;

try (VipsImage source = VipsImage.fromFile(input);
     VipsImage thumbnail = source.thumbnail(400).autorotate()) {
    thumbnail.writeToFile(output);
}
```

`VipsImage` covers load, save, thumbnail, resize, crop, autorotate, invert and raw pixels, and also reads and
writes encoded bytes (`fromBytes`, `writeToBuffer`). Input bytes stay in memory until every image made from them
is closed. For the C functions, use `io.github.ghosthack.libvipsffm.libvips.Vips`.

## Formats

JPEG, UltraHDR, PNG, TIFF, WebP, JPEG XL, JPEG 2000, SVG and PDF. SVG, PDF, GIF, AVIF and HEIC are read only.
ImageMagick, Poppler and dynamic libvips modules are left out. Full list:
[LIBVIPS-INTEGRATIONS.md](LIBVIPS-INTEGRATIONS.md).

## Where the libraries come from

1. `-Dlibvipsffm.libdir=<directory>` or `LIBVIPS_FFM_LIBDIR`: your own libvips. This is also how to replace it
   under the LGPL.
2. The natives jar, extracted to the user cache and checked against its SHA-256 manifest. Move the cache with
   `-Dlibvipsffm.cachedir=<directory>`.
3. A libvips found through `java.library.path`.

## More

[Building](docs/building.md), [publishing](PUBLISHING.md), [roadmap](ROADMAP.md).

The Java code is MIT. The natives jars carry libvips (LGPL-2.1) and its dependencies, with their license texts,
versions, hashes and build information. See [THIRD-PARTY.md](THIRD-PARTY.md).
