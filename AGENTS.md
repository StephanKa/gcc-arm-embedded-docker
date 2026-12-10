# Repository instructions

When adding a toolchain release, always make all three changes:

1. Create a separate top-level folder named exactly for the release (for example, `16.2.rel1`) and put its version-specific `Dockerfile` there. Follow the existing release Dockerfile pattern and use the official Arm Linux x86_64 `arm-none-eabi` archive. Verify the archive's SHA-256 from Arm's published checksum; never guess or omit the checksum.
2. Add the release to the `Tag` section of `README.MD`, including the archive name, GCC version, platform, and verified SHA-256. Include a release date only when it is confirmed.
3. Add the exact folder/version name to the `compiler` list in `.github/workflows/docker_image.yml` so CI builds and tests it.

Do not treat a release as integrated until its folder, README entry, and CI matrix entry are all present. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist and validation commands.
