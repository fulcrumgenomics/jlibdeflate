[![Build](https://github.com/fulcrumgenomics/jlibdeflate/actions/workflows/ci.yml/badge.svg)](https://github.com/fulcrumgenomics/jlibdeflate/actions/workflows/ci.yml)
[![License](http://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/fulcrumgenomics/jlibdeflate/blob/main/LICENSE)
[![Maven Central](https://img.shields.io/maven-central/v/com.fulcrumgenomics/jlibdeflate)](https://central.sonatype.com/artifact/com.fulcrumgenomics/jlibdeflate)
[![Language](https://img.shields.io/badge/language-java-brightgreen.svg)](https://github.com/fulcrumgenomics/jlibdeflate)
[![Javadoc](https://javadoc.io/badge/com.fulcrumgenomics/jlibdeflate.svg)](https://javadoc.io/doc/com.fulcrumgenomics/jlibdeflate)

# jlibdeflate

High-performance Java JNI bindings for [libdeflate](https://github.com/ebiggers/libdeflate), a heavily optimized library for DEFLATE, zlib, and gzip compression and decompression.

<p>
<a href="https://fulcrumgenomics.com">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logos/fulcrumgenomics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/logos/fulcrumgenomics-light.svg">
  <img alt="Fulcrum Genomics" src=".github/logos/fulcrumgenomics-light.svg" height="100">
</picture>
</a>
</p>

[Fulcrum Genomics](https://www.fulcrumgenomics.com) - supporting the bioinformatics and computational biology community.

<a href="mailto:contact@fulcrumgenomics.com?subject=[GitHub inquiry]"><img src="https://img.shields.io/badge/Email_us-%2338b44a.svg?&style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://www.fulcrumgenomics.com"><img src="https://img.shields.io/badge/Visit_Us-%2326a8e0.svg?&style=for-the-badge&logo=wordpress&logoColor=white"/></a>

## Features

- **Fast**: libdeflate is significantly faster than `java.util.zip` for both compression and decompression, using hardware-accelerated SIMD instructions (SSE/AVX2/AVX-512 on x86_64, NEON on ARM)
- **Full format support**: raw DEFLATE (RFC 1951), zlib (RFC 1950), and gzip (RFC 1952)
- **Hardware-accelerated checksums**: CRC-32 and Adler-32 using PCLMUL/SIMD instructions
- **Zero-copy JNI**: uses `GetPrimitiveArrayCritical` for `byte[]` and `GetDirectBufferAddress` for direct `ByteBuffer` to minimize memory copies
- **Compression levels 0–12**: more granularity than zlib's 0–9 range; level 12 uses optimal parsing for best compression ratios
- **Clean resource management**: `AutoCloseable` with `Cleaner` safety net
- **Self-contained**: native libraries for all supported platforms are bundled in the JAR — no system installation required
- **Java 11+**: no preview features, no JDK 17+ dependencies

## Supported Platforms

| OS | Architecture | Status |
|----|-------------|--------|
| Linux | x86_64 | Supported |
| Linux | aarch64 | Supported |
| macOS | x86_64 | Supported |
| macOS | aarch64 (Apple Silicon) | Supported |
| Windows | x86_64 | Supported |

libdeflate automatically detects and uses the best available SIMD instructions at runtime.  A single binary per (OS, architecture) pair handles all CPU variants.

## Installation

### Gradle

```kotlin
dependencies {
    implementation("com.fulcrumgenomics:jlibdeflate:1.27.0")
}
```

### Maven

```xml
<dependency>
    <groupId>com.fulcrumgenomics</groupId>
    <artifactId>jlibdeflate</artifactId>
    <version>1.27.0</version>
</dependency>
```

## Benchmarking

`libdeflate` is significantly faster than the JDK's zlib based compression, but how much faster can vary significantly by platform.  To test on your platform of choice prepare an _uncompressed_ input file representative of the data you'll be working with, then:

```shell
wget https://github.com/fulcrumgenomics/jlibdeflate/releases/download/v1.27.0/jlibdeflate-1.27.0.jar
java -Xmx8g -jar jlibdeflate-1.27.0.jar benchmark --input <your input> --level 6 --iterations 3
```

The following shows the output of benchmarking with a 2.5G input file of genomic data on an Amazon EC2 `M6i.large` instance with `AVX-512` support and an EBS volume with provisioned throughput:

<img alt="Benchmarking results on an M6i.large EC2 instance" src=".github/assets/benchmark-output.png">

The I/O modes represent:

- In-Memory: Compression or decompression is purely in memory and timing does not include any disk IO
- Read: Timing includes reading the source data from disk prior to compression/decompression
- Read + Write: Timing includes reading the source data, and writing the result data back to disk

## Usage

### Compression

```java
try (var compressor = new LibdeflateCompressor(6)) {
    // Compress to a new byte[]
    byte[] compressed = compressor.deflateCompress(data);

    // Or compress into a pre-allocated buffer
    int bound = compressor.deflateCompressBound(data.length);
    byte[] output = new byte[bound];
    int written = compressor.deflateCompress(data, 0, data.length, output, 0, output.length);
    // written == -1 if output buffer is too small

    // zlib and gzip formats are also supported
    byte[] zlibData = compressor.zlibCompress(data);
    byte[] gzipData = compressor.gzipCompress(data);
}
```

### Decompression

```java
try (var decompressor = new LibdeflateDecompressor()) {
    // Decompress when you know the exact uncompressed size
    byte[] original = decompressor.deflateDecompress(compressed, originalSize);

    // Extended decompression reports bytes consumed and produced
    byte[] output = new byte[maxSize];
    DecompressionResult result = decompressor.deflateDecompressEx(
        compressed, 0, compressed.length, output, 0, output.length);
    int bytesConsumed = result.inputBytesConsumed();
    int bytesProduced = result.outputBytesProduced();
}
```

### ByteBuffer Support

For high-throughput or parallel workloads, prefer direct `ByteBuffer`s.  Direct buffers use `GetDirectBufferAddress` internally, which avoids array pinning and imposes zero GC pauses.

```java
try (var compressor = new LibdeflateCompressor()) {
    ByteBuffer input = ByteBuffer.allocateDirect(data.length);
    input.put(data).flip();

    ByteBuffer output = ByteBuffer.allocateDirect(compressor.deflateCompressBound(data.length));
    int written = compressor.deflateCompress(input, output);
    output.flip();
}
```

### Checksums

```java
// One-shot computation
int crc = LibdeflateChecksum.crc32(data);
int adler = LibdeflateChecksum.adler32(data);

// Incremental (streaming) via java.util.zip.Checksum interface
Checksum crc32 = LibdeflateChecksum.newCrc32();
crc32.update(chunk1, 0, chunk1.length);
crc32.update(chunk2, 0, chunk2.length);
long value = crc32.getValue();
```

## Thread Safety

`LibdeflateCompressor` and `LibdeflateDecompressor` instances are **not** thread-safe.  Each thread should use its own instance.  Different threads may safely use different instances concurrently.

`LibdeflateChecksum` static methods and `Checksum` instances follow the same model — static methods are inherently thread-safe, but individual `Checksum` instances are not.

## Performance Notes

- **Buffer pinning**: `byte[]` and heap `ByteBuffer` methods use `GetPrimitiveArrayCritical`, which pins the array in the JVM heap for the duration of the libdeflate call (microseconds for typical 64KB blocks).  How the JVM handles this depends on the GC and JDK: G1 before JDK 22 delays a pending GC until the call returns, while G1 on JDK 22+ ([JEP 423](https://openjdk.org/jeps/423)) instead pins the array's region, which is then retained and collected in a later GC.  The cost is usually negligible; to avoid it entirely, use direct buffers.
- **Direct ByteBuffer**: For applications that process many buffers in parallel, direct `ByteBuffer` methods are preferable because they use `GetDirectBufferAddress`, which involves no pinning and no GC interaction at all.  Both the input and output buffers must be direct; if only one is, the call falls back to temporary heap arrays and `GetPrimitiveArrayCritical`.
- **Reuse instances**: Allocating a compressor or decompressor has modest overhead.  For best performance, create one per thread and reuse it across many operations.

## Development

To build from source you need JDK 11+, CMake 3.14+, and a C compiler (GCC, Clang, or MSVC).

```bash
./gradlew clean build      # compile, build native library, run tests
./gradlew spotlessApply     # auto-format Java code
```

The Gradle build automatically compiles the JNI native library for your current platform via CMake.  No separate native build step is required.

See [CONTRIBUTING.md](CONTRIBUTING.md) for full build instructions, how to bump the bundled libdeflate version, and testing guidelines.

## libdeflate Version

This release bundles **libdeflate v1.27**.

jlibdeflate's version tracks the bundled libdeflate: the first two components are the libdeflate version, and the last numbers jlibdeflate's own releases against it. For example, `1.27.0` is the first release bundling libdeflate v1.27, and `1.27.1` would be a later release still bundling v1.27. The last component is therefore not a semver patch number: a jlibdeflate-only release may add features, and any breaking API change will be called out in the release notes. Releases before `1.27.0` (`0.1.0`, `0.2.0`) used independent version numbers.

## License

MIT License.  See [LICENSE](LICENSE) for details.

libdeflate itself is also MIT licensed.
