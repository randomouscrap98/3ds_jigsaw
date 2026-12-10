# Confirm line truncation

Date: 2026-10-27
Type: discussion — deferred UI issue

The erase confirmation line was too long for the space:

> "Yes, erase it: new 500 pieces, Irregular, many whimsies, hologram"

That is about 65 characters against about 45 characters of room. The value column was
already at width 0, so it was not a padding bug — the text simply does not fit.

Options offered at the time:
- Shorten it to something like "Erase: 500 Irregular, many whimsies, hologram" (~45 chars).
- Put the settings summary on a separate, unselectable line above "Yes, erase it".

Decision at the time: leave it as is for 1.2. Later menu work added resolution and more
settings, making the line even longer, so this remains a possible UI cleanup.
