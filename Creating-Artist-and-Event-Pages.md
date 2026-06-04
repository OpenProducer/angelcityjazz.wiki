This guide covers how to create new artist and event pages for the 2026
Angel City Jazz season using the built-in block patterns.

---

## Creating an Artist Page

1. In the WordPress admin, go to **Artists > Add New Artist**
2. The `acj/artist-page` pattern loads automatically -- you'll see the orange hero and content sections pre-populated with placeholder content
3. **Add a title** -- this is the artist or ensemble name
4. **Set a featured image** -- keep dimensions consistent with other artist pages
5. **Hero right column: "Appearing On" block** -- click the Content Loop block. It defaults to Static mode. Type the event name in the Content field and select it from the autocomplete. The event date and venue will populate automatically.
6. **More Info button** -- update the `href="#"` placeholder URL to the actual event page URL (same event you selected in the Content Loop above). This is a manual step.
7. **Buy Tickets button** -- once the event is on Eventbrite, click the Eventbrite block and replace the placeholder URL and Event ID with the correct values for this event.
8. **Featuring list** -- replace the placeholder list items with the actual performer lineup, one musician per line, name bolded followed by instrument
9. **About section** -- replace placeholder bio text with the artist/ensemble bio and update the pull quote and attribution
10. **Social links** -- click the Instagram and website icons and add the correct URLs in the block sidebar; both open in a new tab by default
11. **Watch and Listen** -- click each embed placeholder and paste a YouTube URL; click Embed to load the video
12. **Related Artists** -- this block auto-populates dynamically; no action needed
13. Publish when ready

## Creating an Event Page

1. In the WordPress admin, go to **Events > Add New Event**
2. The `acj/event-page` pattern loads automatically
3. **Add a title** -- the event name (e.g. "DoYeon Kim's Wellspring + Fremakajo")
4. **Set a featured image** -- use a wide/landscape composite of artist photos; keep dimensions consistent with other event pages
5. **TEC fields** -- set the date, time, and venue using the blocks in the hero right column
6. **Buy Tickets** -- once the event is on Eventbrite, click the Eventbrite block and replace the placeholder URL and Event ID with the correct values
7. **Schedule section** -- replace the "Set Time – Artist Name" placeholder list items with the actual set times and artist names. Add or remove list items as needed.
8. **Lineup section: Content Loop block** -- click the Content Loop block. It's already in Static mode. Type each performing artist's name in the Content field and select from autocomplete. Add the artist performing first before others -- there's no sort control, so display order is determined by the order you add them.
9. **Related Events** -- this block auto-populates dynamically; no action needed
10. Publish when ready

## Notes

- Both patterns are unsynced -- changes to the pattern won't affect pages you've already created. Each page is independent once created.
- The Eventbrite block is included in both patterns with a placeholder URL. You must update the URL and Event ID per event/artist page -- do not leave the placeholder values on published pages.
- The More Info button on artist pages must be manually updated to the correct event URL each time -- it cannot auto-populate from the Content Loop.
- The Lineup Content Loop on event pages and the Appearing On Content Loop on artist pages are independent blocks. If the same artist appears on multiple events, each artist page needs its own Content Loop updated separately.