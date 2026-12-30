FROM alpine:3.23.4
RUN apk add --no-cache pacman-makepkg curl libgcc py3-setuptools gettext wine
RUN mkdir -p /etc/pacman.d \
 && curl https://raw.githubusercontent.com/msys2/MSYS2-packages/master/pacman-mirrors/mirrorlist.mingw > /etc/pacman.d/mirrorlist.mingw \
 && echo -e '[ucrt64]\nInclude = /etc/pacman.d/mirrorlist.mingw' >> /etc/pacman.conf \
 && curl -O https://repo.msys2.org/msys/x86_64/msys2-keyring-1~20260214-1-any.pkg.tar.zst \
 && echo -e "[options]\nSigLevel = PackageOptional Never\n[msys]\nServer = https://msys2.org" > /tmp/temp_pacman.conf \
 && pacman -U --noconfirm --config /tmp/temp_pacman.conf msys2-keyring-*.pkg.tar.zst \
 && rm /tmp/temp_pacman.conf msys2-keyring-*.pkg.tar.zst \
 && pacman-key --init \
 && pacman-key --populate msys2
# Dependencies which are pulled in by these packages are not listed:
# - libadwaita: gtk4 (with adwaita-icon-theme and librsvg)
# - img2pdf: python-pikepdf, python-pillow, python-lxml, python-packaging, qpdf, gnutls
# - python-gobject: python-cairo
# - poppler: poppler-data
# - python-cx-freeze: python-setuptools, python-msilib
RUN pacman -Sy --noconfirm \
 mingw-w64-ucrt-x86_64-libadwaita \
 mingw-w64-ucrt-x86_64-python-gobject \
 mingw-w64-ucrt-x86_64-poppler \
 mingw-w64-ucrt-x86_64-img2pdf \
 mingw-w64-ucrt-x86_64-python-dateutil \
 mingw-w64-ucrt-x86_64-python-cx-freeze \
 && rm -rf /var/cache/pacman/pkg/*

ENV XDG_RUNTIME_DIR=/tmp
ENV WINEDEBUG=-all
ENV DISPLAY=
RUN wine /ucrt64/bin/gdk-pixbuf-query-loaders.exe --update-cache \
 && wineserver --wait
RUN wine reg add "HKLM\\System\\CurrentControlSet\\Control\\Session Manager\\Environment" /f /v PATH /t REG_SZ /d "z:\\ucrt64\\bin;c:\\windows\\system32" \
 && wineserver --wait
RUN cd /ucrt64/share/glib-2.0/schemas \
 && wine cmd /c /ucrt64/bin/glib-compile-schemas.exe . \
 && wineserver --wait
# python-msilib has a new compression type which does not work in
# this environment. Revert to the old compression tcompTYPE_MSZIP
# The compiler, pip and git are only needed here, so they are removed in the same layer.
RUN apk add --no-cache --virtual .msilib-build git \
 && pacman -S --noconfirm mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-python-pip \
 && git clone https://github.com/marcelotduarte/python-msilib.git /python-msilib \
 && cd /python-msilib \
 && git checkout 0.6.0 \
 && git revert --no-commit 181b5a0 \
 && wine python3.exe -m pip install --no-cache-dir --break-system-packages /python-msilib \
 && wineserver --wait \
 && cd / \
 && rm -rf /python-msilib /var/cache/pacman/pkg/* \
 && pacman -Rs --noconfirm mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-python-pip \
 && apk del .msilib-build
