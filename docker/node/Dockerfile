# syntax=docker/dockerfile:1
FROM node:26.15.0-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e

ARG UID=1000
ARG GID=1000

# Ensure non-root node user directory and npm cache exist with correct ownership
RUN mkdir -p /home/node/.npm /var/www/html \
    && chown -R ${UID}:${GID} /home/node/.npm /var/www/html

USER ${UID}:${GID}
