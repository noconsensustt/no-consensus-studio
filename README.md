# No Consensus Studio legal site

This directory contains the public-facing website required for the TikTok
developer application.

## Public routes

- `/` — application description and visible legal navigation
- `/privacy.html` — privacy policy
- `/terms.html` — terms of service

The site deliberately contains no character packs, production media, access
tokens, client secrets or other private repository material.

## TikTok URL verification

When TikTok supplies its URL-prefix signature file, add the received file to
this directory without renaming or editing it, republish the site, and then
complete verification in the TikTok developer portal.
