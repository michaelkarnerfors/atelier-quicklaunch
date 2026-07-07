# ──────────────────────────────────────────────────────────────────
# Books devcontainer image
#
# Layers on top of the published Atelier image, swapping in the
# books-entrypoint so the workspace is scaffolded at container start
# rather than via postCreateCommand.
# ──────────────────────────────────────────────────────────────────
FROM ghcr.io/michaelkarnerfors/atelier:latest

ENTRYPOINT ["/usr/local/share/atelier/scripts/books-entrypoint.sh"]

# Show the welcome banner on the first terminal opened each session.
# /tmp/ is cleared on container restart, so the banner reappears each time.
RUN echo '[ -f /tmp/.atelier-welcomed ] || { bash /usr/local/share/atelier/scripts/welcome-book.sh; touch /tmp/.atelier-welcomed; }' \
    >> /root/.bashrc
