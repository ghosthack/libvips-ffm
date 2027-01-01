# Building libvips-ffm

JDK 26 is required. The Maven wrapper pins Maven 3.9.16:

```sh
./build-natives/build-pdfium.sh macos-arm64
./build-natives/macos-arm64.sh
./mvnw clean verify
./integration-tests/verify-jpms.sh macos-arm64
```

Use the matching PDFium and platform scripts for `linux-x64` or `windows-x64`.
The scripts compile libvips, PDFium, and every distributed dependency from
checksum- or commit-pinned source. They stage the complete relocatable shared
library closure rather than using a host installation or repackaging a
prebuilt libvips distribution. `jextract/gen-bindings.sh` regenerates bindings
with OpenJDK jextract 25+ and preserves the portable 64-bit `size_t`
correction needed on Windows.

GitHub CI is the release builder and repeats the image-processing and JPMS
smoke tests on macOS ARM64, Windows x64, and Ubuntu 24.04 x64. The three LAN
nodes can run the same scripts for development verification. See
[PUBLISHING.md](../PUBLISHING.md) for the Maven Central release flow and
[ROADMAP.md](../ROADMAP.md) for the ordered next steps.
