FROM alpine:edge

RUN apk add --no-cache \
 gtk4.0 libadwaita poppler-glib py3-gobject3 py3-cairo \
 py3-pikepdf py3-img2pdf py3-dateutil py3-packaging \
 py3-pip gettext \
 xvfb dbus py3-xlib py3-coverage

# Alpine marks its Python as externally managed. Allow "pip install ." in the container.
ENV PIP_BREAK_SYSTEM_PACKAGES=1
