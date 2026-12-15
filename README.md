# The invite page

Published at https://aaronzaro.github.io (the public repository AaronZaro/AaronZaro.github.io holds a copy of this folder with the
LICENSE; change both together). What is behind an invite link (`https://<host>/play/#PBH1...` or `#PBH2...`, the one that names a message server other than ntfy.sh). The invite is the part after `#`, which browsers do not send to
the web server, and the page loads nothing from anywhere. No build step: publish this folder as it is.

1. Put the contents of this folder (with the hidden `.well-known` and `.nojekyll`) at the top level of a web site, for example a
   public GitHub repository named `<account>.github.io` with GitHub Pages on. `assetlinks.json` only counts at the top level of a host.
2. Build the app with `-PinviteHost=<host>`, or put `inviteHost=<host>` into `gradle.properties`. Without it invites are messages to copy.

`.well-known/assetlinks.json` lets Android open the links in PipBox180 without the browser in between. It names the key the app is signed
with (`apksigner verify --print-certs`): an app built with another key needs its own line there. Without a match the page opens, with a button.
