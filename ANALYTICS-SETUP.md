# How to see daily visitors

This file is not linked from the website. It is a note for the site owner only.

## Recommended: Cloudflare Web Analytics (free)

This is the simplest option. It is free, it does not need a cookie banner,
and it shows how many people visit each day.

1. Create a free account at cloudflare.com.
2. Add your site (bestportablepowerstation.com) to Cloudflare.
3. In Cloudflare, open Web Analytics and copy your site token.
4. Send the token to us. We will put it into the website where it currently
   says `REPLACE_WITH_CLOUDFLARE_TOKEN`, publish the change, and visitor
   counting will start. That takes about two minutes once we have the token.

## Alternative: Google Analytics 4 (free)

1. Create a free Google Analytics account and a property for the website.
2. Google will give you a measurement ID that starts with `G-`.
3. Send the `G-` ID to us. We will switch on the Google Analytics section
   in the website (it is already there, switched off) and publish the change.

Google Analytics shows more detail than Cloudflare, but it is more
complicated to set up, and in some countries it needs a cookie banner.

## Once the domain runs through Cloudflare

When bestportablepowerstation.com is pointed through Cloudflare (free),
Cloudflare's own dashboard also shows daily visitors automatically, with
no code needed on the website at all.

## What you will see

Either way, you will see a simple daily count: how many people visited,
which pages they read, and which countries they came from. New visitors
only start counting after the token or ID is switched on — past visits
cannot be recovered.
