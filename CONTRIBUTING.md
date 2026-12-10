# Contributing

## Adding an Arm GNU Toolchain release

Every new release must be integrated in its own version folder, documented in `README.MD`, and included in CI. Complete all steps below:

1. Confirm the release, Linux x86_64 `arm-none-eabi` archive, and SHA-256 using Arm's official release page and published checksum.
2. Create a top-level folder named exactly after the release, such as `16.2.rel1`, and add a `Dockerfile` based on the closest existing release Dockerfile. Keep the shared base image and checksum verification pattern.
3. Add the release near the top of the `Tag` section in `README.MD`. Record the archive filename, GCC version, Linux x86_64 platform, and verified SHA-256. Do not invent a release date.
4. Add the exact folder name to the `compiler` list in `.github/workflows/docker_image.yml`. CI runs both `debug` and `release` example builds for every matrix entry.
5. Validate locally when Docker is available:

   ```bash
   docker build . --file base/Dockerfile -t gcc-arm-embedded-base:latest
   docker build . --file <version>/Dockerfile -t gcc-arm-embedded:<version>
   docker run --rm -u $(id -u):$(id -g) -v "$PWD/example:/builds" gcc-arm-embedded:<version> cmake --preset debug
   docker run --rm -u $(id -u):$(id -g) -v "$PWD/example:/builds" gcc-arm-embedded:<version> cmake --build --preset debug
   docker run --rm -u $(id -u):$(id -g) -v "$PWD/example:/builds" gcc-arm-embedded:<version> cmake --preset release
   docker run --rm -u $(id -u):$(id -g) -v "$PWD/example:/builds" gcc-arm-embedded:<version> cmake --build --preset release
   ```

   Replace `<version>` with the release folder name. If Docker is unavailable, ensure the GitHub Actions workflow includes the version so CI can validate it.
6. Run `git diff --check` and verify the release folder, README entry, and CI matrix entry are all included in the change.
