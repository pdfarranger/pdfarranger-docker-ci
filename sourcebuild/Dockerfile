# Docker file for pdfarranger ci tests using pikepdf and qpdf built from source
FROM ubuntu:24.04

RUN apt-get update && apt-get -y install --no-install-recommends \
 ca-certificates git cmake g++ make zlib1g-dev libjpeg-dev libssl-dev \
 python3-dev python3-venv \
 gettext python3-gi python3-gi-cairo gir1.2-gtk-4.0 gir1.2-adw-1 gir1.2-poppler-0.18 \
 xvfb dbus python3-xlib \
 && rm -rf /var/lib/apt/lists/*
