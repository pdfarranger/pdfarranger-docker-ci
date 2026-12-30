# pdfarranger-docker-ci

This repository contains the Dockerfiles used to build docker images for pdfarranger:

* `ci`: https://hub.docker.com/r/jeromerobert/pdfarranger-docker-ci is used to [run the tests locally](https://github.com/pdfarranger/pdfarranger/blob/main/TESTING.md).
* `sourcebuild`: `ghcr.io/pdfarranger/pdfarranger-pikepdf-qpdf-dev-docker-ci` is used by the [manual workflow](https://github.com/pdfarranger/pdfarranger/blob/main/.github/workflows/manual.yml) which tests pdfarranger with pikepdf and qpdf built from source.
* `rpmbuild`: https://hub.docker.com/r/dreua/pdfarranger-docker-rpm is used by the `rpmbuild` job of [install.yml](https://github.com/pdfarranger/pdfarranger/blob/main/.github/workflows/install.yml).
* `win32`: https://github.com/orgs/pdfarranger/packages/container/package/wine-mingw64 can build the Windows .zip and .msi files with Wine. The `build-win32` job of install.yml currently uses MSYS2 on Windows instead.
