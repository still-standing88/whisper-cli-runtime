# PlayForm Whisper CLI Runtime

Small, CPU-only `whisper-cli` builds for PlayForm. The binaries are compiled from the pinned upstream [whisper.cpp](https://github.com/ggml-org/whisper.cpp) source. No Python runtime, NumPy, model weights, or upstream test utilities are included.

## Downloads

Download the archive matching the computer from the [Releases](https://github.com/still-standing88/whisper-cli-runtime/releases) page.

| Archive | Included platform |
| --- | --- |
| `whisper-cli-v1.8.3-windows-x64.zip` | Windows x64 |
| `whisper-cli-v1.8.3-linux-x64.tar.gz` | Linux x64, built on Ubuntu 22.04 |
| `whisper-cli-v1.8.3-linux-arm64.tar.gz` | Linux arm64, built on Ubuntu 22.04 |
| `whisper-cli-v1.8.3-macos-x64.tar.gz` | macOS Intel |
| `whisper-cli-v1.8.3-macos-arm64.tar.gz` | macOS Apple Silicon |

Each archive contains the `whisper-cli` executable and the upstream MIT license. The executable accepts the command-line options used by PlayForm, including `-m`, `-f`, `-l`, `-oj`, `-ojf`, `-tr`, and `-ng`.

Model weights are downloaded separately by PlayForm. They are not part of these runtime archives.

## Rebuilding

The GitHub Actions workflow builds all five targets when a `v*` tag is pushed. It checks out upstream whisper.cpp at v1.8.3, builds the CPU CLI with static whisper.cpp libraries, verifies `whisper-cli --help`, and attaches the platform archives and SHA-256 checksums to the GitHub Release.

The workflow can also be started manually from the Actions tab. Release assets are only uploaded for a tag build.

## License

whisper.cpp and its distributed executable are licensed under the MIT License. See [LICENSE](LICENSE). PlayForm and the model weights are distributed separately under their own terms.
