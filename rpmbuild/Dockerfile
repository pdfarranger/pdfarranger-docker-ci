FROM fedora:latest
RUN dnf -y install --setopt=install_weak_deps=False \
 'dnf-command(builddep)' rpm-build rpmdevtools \
 && dnf -y builddep --setopt=install_weak_deps=False pdfarranger \
 && dnf clean all
COPY ./pdfarranger-build /pdfarranger/
