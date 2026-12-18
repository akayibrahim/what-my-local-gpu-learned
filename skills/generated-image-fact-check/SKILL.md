---
name: generated-image-fact-check
description: Use when AI-generated or stock images illustrate factual content (science, space, health, news, education) before it is published, when a vision-review step dropped or flagged images, or when an item was held by an image safety gate. Covers what a reviewer must reject, real-photo rules, what to do when every candidate image fails, and how to release a fixed item safely.
---

# Fact-checking images for factual content

A narrated explainer is only as honest as its pictures. Viewers read an image shown under a sentence as **"this is
the thing being described."** Every rule below follows from that.

## 1. Real objects and the photo rule

- **A real, named object** (a planet, a named star or galaxy, a spacecraft, a building, a person) gets a real photo
  of **that** object or nothing. Verify the archive's title *and* description. Searches return near-misses: a
  search for one star cluster returned a photo of a different cluster.
- **An unnamed or generic object** ("a faint red dwarf", "six candidate black holes") gets a generic illustration,
  labelled as one. **Never a real photo of some other named object.** A telescope photo of a different, named star
  system under "this star may be very young" tells the viewer that is the star.
- **A named spacecraft or instrument** must look like itself. A generic gold-foil satellite captioned with a mission
  name is wrong. If no image with a usable licence exists, show the *result* (the data, the effect) instead of the
  instrument.
- Check the licence before reuse. Public-domain agency archives are easy; other agencies and journals often need
  attribution or forbid commercial use. Adding a new source is a licence decision for the owner, not for an agent at
  3 a.m.
- Crop real photos to the output aspect ratio *before* the renderer gets them (e.g. 9:16 for vertical video), or
  bars or strips appear.

## 2. What the vision reviewer must reject

Give the reviewer the image **and the exact narration it plays under**, and have it judge meaning, not detail. Reject
when the image is:

- **factually wrong**: wrong count ("six" with seven drawn), impossible physics presented as real, or a scene that
  contradicts the narration;
- **a known model failure for the subject.** Keep a list per domain. Ours, for space: a single star drawn as a
  **spiral galaxy**; stars drawn as **five-pointed cartoon icons**; a dormant black hole drawn with a glowing
  accretion disk; a planet drawn when the narration says star;
- **unrelated**, so a viewer would be confused;
- showing **readable text**, fake words, logos or watermarks;
- showing **deformed people, faces or hands**;
- **too dark or empty** to read on a phone.

For each rejection the reviewer writes a new prompt. After N rounds (we use 3), **drop** the shot instead of blocking
the item, and let its screen time go to the other shots of the same scene.

## 3. Gate: too many drops means a human looks

Hold the item, so it is not sent for approval, when any shot is flagged, any shot was never reviewed, or **more than a
third** of generated shots were dropped. A scene with every shot dropped is the common case. The renderer needs a
rule for it: hold the previous image, or borrow the next one if it is the first scene. Without one it divides by zero.

## 4. Fixing a held item by hand

1. List every scene: narration, kept shots, dropped shots and the drop reason.
2. **Look at every candidate image yourself**, dropped ones included, on a contact sheet. Reviewers over-reject: an
   image dropped as "too dark" may show a dim star correctly, and one dropped for a minor reason may fit the line
   exactly. Never mark a shot reviewed without looking at it.
3. When the model cannot draw the subject (round 3 still has galaxies), stop prompting. **Use a graphic built from
   the source's own numbers** instead: a two-bar chart such as "Normal 100% / At its darkest 10%", or "The Sun 1 /
   Hidden companion (at least) 7". Check each number against the abstract or primary source before it goes on screen.
4. A simple, honest edit of a kept image can show an effect: the same star image at 45% brightness to show
   "faded". Do not fake data.
5. Re-render, extract a frame at each scene with `ffmpeg -ss <t> -i out.mp4 -frames:v 1`, and look at them. Animated
   charts need a frame after the animation ends, or you will read a half-counted value.

## 5. Release only after the re-render

Keep an explicit **held** marker on the item and release it only by removing that marker after the re-render. Do not
let "the script now passes the gate" release it. In our pipeline, editing the shot list made the item pass the gate,
and the approval bot sent the **old, unfixed video** to the owner before the re-render finished. Gate state belongs
to the rendered file, not to the script.

## 6. Record new failure modes

When you meet a new systematic failure (a subject the model keeps drawing wrong, or an archive that returns the
wrong object), add it to the reviewer's rule list and to your decisions log. The list in section 2 grew this way, one
incident at a time.
