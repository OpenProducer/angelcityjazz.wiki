# Creating Artist and Event Pages

This guide covers how to create new artist and event pages for the 2026
Angel City Jazz season using the built-in block patterns.

---

## Creating an Artist Page

1. In the WordPress admin, go to **Artists > Add New Artist**
2. The `acj/artist-page` pattern loads automatically -- you'll see the
   orange hero and content sections pre-populated with placeholder content
3. **Add a title** -- this is the artist or ensemble name
4. **Set a featured image** -- keep dimensions consistent with other artist
   pages
5. **Hero right column** -- find the Content Loop block ("PERFORMING ON")
   and type the event name to search for and select the linked event
6. **Lineup section** (rust/orange column) -- replace placeholder text with
   the actual lineup, one musician per line, name bolded followed by instrument
7. **Bio/description** (dark column) -- replace with a performance description
   and a pull quote from the artist, with attribution
8. **About section** (media-text at bottom) -- add the artist bio and a
   secondary photo; the image goes on the right by default
9. **YouTube embeds** (light gray section) -- paste YouTube URLs for two
   representative videos; replace either embed with a different block type
   if needed (e.g. Spotify, Vimeo)
10. Publish when ready

---

## Creating an Event Page

1. In the WordPress admin, go to **Events > Add New Event**
2. The `acj/event-page` pattern loads automatically
3. **Add a title** -- the event name (e.g. "DoYeon Kim's Wellspring + Fremakajo")
4. **Set a featured image** -- use a wide/landscape image or a composite of
   artist photos; keep dimensions consistent with other event pages and use
   previous programs as a guide
5. **TEC fields (right sidebar)** -- set the date, time, and venue
6. **Event Price block** -- enter the ticket price, or type "Free" (or enter 0)
   for free events
7. **Schedule bar** -- update the three columns with actual set times and
   artist names, linking each artist name to their artist page
8. **Eventbrite Checkout** -- once you've created the event on Eventbrite,
   add the Eventbrite Checkout block manually (from the block inserter, search
   "Eventbrite"), paste the Eventbrite URL, and click Embed. In the block
   settings sidebar, change the Embed Type to "Button & Modal", then select
   the inner button and set the Style to "Outline"
9. **Sponsor logo** (select events only) -- add a Paragraph block with
   "presented in partnership with", followed by a Shortcode block with the
   Logo Carousel Pro shortcode for that sponsor
10. Publish when ready

---

## Notes

- Both patterns are **unsynced** -- changes to the pattern won't affect
  pages you've already created. Each page is independent once created.
- The Eventbrite Checkout block must be added manually per event -- it
  can't be included in the pattern due to a Jetpack limitation with empty URLs.
