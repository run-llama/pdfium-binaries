# Pre-compiled binaries of PDFium (LlamaIndex fork)

This repository is a fork of [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) that adds extra PDFium API functions useful for advanced PDF text extraction and analysis.

All additional patches live in `patches/llamaparse/`. The patches expose functions for:
- Font type detection (`FPDFFont_GetType`)
- Charcode-based glyph width and path retrieval (`FPDFFont_GetGlyphWidthFromCharCode`, `FPDFFont_GetGlyphPathFromCharCode`)
- Original character code access (`FPDFText_GetCharCode`)
- Batched per-character info retrieval (`FPDFText_GetCharInfoBatch`) — one call fills unicode, char code, char type, render mode, font size, and strict/loose char boxes for a whole index range, replacing several FFI round-trips per character
- Per-object glyph access (`FPDFTextObj_CountGlyphs`, `FPDFTextObj_GetGlyphs`): every glyph a text object draws, with its char code and text-space origin, including the repeated spaces and overstrikes a text page drops
- Annotation object numbers (`FPDFAnnot_GetObjNum`)
- Structure element child object numbers (`FPDF_StructElement_GetChildObjNum`)

The patches also speed up text extraction without changing its output: CID
font widths are flattened into a per-CID table, `ToUnicode` lookups and the
per-font space charcode are memoized, `Tf` font resolution is cached per
content parser, and bidi segmentation short-circuits strings with no
right-to-left code points.

On linux, mac and win the build also routes PDFium's own allocation funnels
(fxcrt's `FX_Alloc` family and the module's global C++ `operator new`/`delete`)
through a vendored [mimalloc](https://github.com/microsoft/mimalloc) v3.1.5
(`third_party/mimalloc/`, GN arg `pdf_use_mimalloc`, default set per OS in
`steps/05-configure.sh`, 64-bit targets only; `PDFium_USE_MIMALLOC=false` builds without it). This is
not a malloc override: libc `malloc` is untouched, nothing allocator-related is
exported, and the host process keeps its own allocator. `steps/07-stage.sh` fails
the build if any allocator symbol leaks into the export table. Measured on
multi-page text extraction: ~10-15% on top of the parser changes above, ~20-25%
combined, with byte-identical output.

The patches also trim `CPDF_TextPage` memory: the temp char-list capacity is
released and `char_list_` growth slack is reserved/shrunk away, which cuts
peak and steady-state textpage memory by roughly half on dense pages
(millions of characters).

## Download

Here are the download links for the latest release:

<table>
  <tr>
    <th>OS</th>
    <th>Env</th>
    <th>CPU</th>
    <th>PDFium</th>
    <th>PDFium V8</th>
  </tr>

  <tr>
    <td rowspan="5">Linux</td>
    <td rowspan="5">glibc</td>
    <td>arm</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-linux-arm.tgz">pdfium-linux-arm.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-linux-arm.tgz">pdfium-v8-linux-arm.tgz</a></td>
  </tr>
  <tr>
    <td>arm64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-linux-arm64.tgz">pdfium-linux-arm64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-linux-arm64.tgz">pdfium-v8-linux-arm64.tgz</a></td>
  </tr>
  <tr>
    <td>ppc64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-linux-ppc64.tgz">pdfium-linux-ppc64.tgz</a></td>
    <td>not available</td>
  </tr>
  <tr>
    <td>x64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-linux-x64.tgz">pdfium-linux-x64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-linux-x64.tgz">pdfium-v8-linux-x64.tgz</a></td>
  </tr>
  <tr>
    <td>x86</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-linux-x86.tgz">pdfium-linux-x86.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-linux-x86.tgz">pdfium-v8-linux-x86.tgz</a></td>
  </tr>

  <tr>
    <td rowspan="3" colspan="2">macOS</td>
    <td>arm64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-mac-arm64.tgz">pdfium-mac-arm64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-mac-arm64.tgz">pdfium-v8-mac-arm64.tgz</a></td>
  </tr>
  <tr>
    <td>x64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-mac-x64.tgz">pdfium-mac-x64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-mac-x64.tgz">pdfium-v8-mac-x64.tgz</a></td>
  </tr>
  <tr>
    <td>univ</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-mac-univ.tgz">pdfium-mac-univ.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-mac-univ.tgz">pdfium-v8-mac-univ.tgz</a></td>
  </tr>

  <tr>
    <td rowspan="3" colspan="2">Windows</td>
    <td>arm64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-win-arm64.tgz">pdfium-win-arm64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-win-arm64.tgz">pdfium-v8-win-arm64.tgz</a></td>
  </tr>
  <tr>
    <td>x64</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-win-x64.tgz">pdfium-win-x64.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-win-x64.tgz">pdfium-v8-win-x64.tgz</a></td>
  </tr>
  <tr>
    <td>x86</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-win-x86.tgz">pdfium-win-x86.tgz</a></td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-v8-win-x86.tgz">pdfium-v8-win-x86.tgz</a></td>
  </tr>

  <tr>
    <td colspan="3">WebAssembly</td>
    <td><a href="https://github.com/run-llama/pdfium-binaries/releases/latest/download/pdfium-wasm.tgz">pdfium-wasm.tgz</a></td>
    <td>not supported</td>
  </tr>
</table>

See the [Releases page](https://github.com/run-llama/pdfium-binaries/releases) to download older versions.

## How to use PDFium in a CMake project

1. Unzip the downloaded package in a folder (e.g., `C:\Libraries\pdfium`)
2. Set the environment variable `PDFium_DIR` to this folder (e.g., `C:\Libraries\pdfium`)
3. In your `CMakeLists.txt`, add

        find_package(PDFium)

4. Then link your executable with PDFium:

        target_link_libraries(my_exe pdfium)

5. On Windows, make sure that `pdfium.dll` can be found by your executable (copy it to the same folder, or add it to the `PATH`).

## Contributing patches to PDFium

1. Obtain PDFium source from https://pdfium.googlesource.com/pdfium/ (requires using Google's toolchain for configuring/building Chromium)
2. Apply the current patchset to PDFium source (from pdfium repo):
   ```
   patch --verbose -p1 <path-to-pdfium-binaries>/patches/llamaparse/pdfium.patch
   ```
3. Make additional changes
    - To test changes, build locally using `build.sh`:
      ```
      PDFium_URL=~/git/my-pdfium-fork/pdfium ./build.sh mac arm64
      ```
      On x64 Linux, replace `mac arm64` with `linux x64`.
4. Generate a new patch with your changes relative to PDFium `main` (from pdfium repo):
   ```
   git diff origin/main > <path-to-pdfium-binaries>/patches/llamaparse/pdfium.patch
   ```
   New files must be registered first (`git add -N <file>`) or `git diff` will
   not include them. `third_party/mimalloc` is copied in by `steps/03-patch.sh`,
   not patched, so leave it out of the diff.
5. Commit and push your new patch in this repository
   - If your patch is large enough to warrant its own patch file, you will also need to add a corresponding `apply_patch` call in `steps/03-patch.sh`

### macOS local development

By default, the build scripts look for Xcode where it is installed on GitHub Actions (`/Applications/Xcode_26.0.app`).
If you have only one Xcode version installed, you may need to edit `steps/01-install.sh` to point to your local Xcode (i.e. `/Applications/Xcode.app`).

## PDFium API documentation

See the [PDFium API documentation on developers.foxit.com](https://developers.foxit.com/resources/pdf-sdk/c_api_reference_pdfium/index.html).

## Acknowledgments

This fork is based on [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries). Additional patches by [@pmrowla](https://github.com/pmrowla).

**Disclaimer**: This project isn't affiliated with Google or Foxit.

## License

See [LICENSE](LICENSE).
