# Step 35: Final tidy-up (from the full site check on Nov 30)

No new files to upload. Five small edits on five pages. Purge the SG cache once, at the end.

## 35a. Team page: add the master's students sentence

Dr. Chunara asked for this in her first email, and the sample has it under the three PhD students. The live page is missing it.

1. Go to Pages > Team > Edit with Elementor.
2. Scroll to the partners intro paragraph ("The Center for Health Data Science brings together expertise across New York University..."). Right-click that Text Editor widget > Duplicate, so the copy keeps the same centred style and font size.
3. Drag the copy up so it sits directly under the three Core Team cards (Dongkyu, Jonghwan, Aditya), above the Alumni section.
4. Replace its text with this (Text tab):

```
We also work with many master’s students who make important contributions across our research projects. Their involvement is highlighted through our <a href="/work/">project pages</a>, publications and <a href="/news/">news</a>.
```

5. Alignment: Centre (same as the copy you made). If the gap above it looks tight, set Advanced > Margin top to 32px.
6. Update.

## 35b. Home page: left-align the hero on phones

On phones the big title and the paragraph under it are centred, but the button and the green line are on the left. The sample keeps everything left-aligned on phones.

1. Pages > Home > Edit with Elementor.
2. Click the title "Data science for improving health."
3. Switch to Mobile view (device icon at the bottom left, or the responsive icon next to Alignment).
4. Content > Alignment: choose Left (in Mobile view only).
5. Do the same for the paragraph under it ("The Center for Health Data Science leverages data..."): Mobile > Alignment > Left.
6. Switch back to Desktop and check nothing changed there (desktop is already left). Update.

## 35c. DSSD About and leadership: two dead profile links

Moi University's profile pages for Ann Mwangi and Winstone Nyandiko now return "404 Not Found".

1. Pages > DSSD About and Leadership (under Our Work > DSSD) > Edit with Elementor > click the HTML widget.
2. Press Ctrl+F in the HTML box (or scroll) and make these two swaps:

Find:
```
<h3><a href="https://profiles.mu.ac.ke/annmwangi/biocv">Ann Mwangi, PhD</a></h3>
```
Replace with:
```
<h3><a href="https://dsi-africa.org/consortium-meetings/6th/biography/14">Ann Mwangi, PhD</a></h3>
```

Find:
```
<h3><a href="https://profiles.mu.ac.ke/wnyandiko/biocv">Winstone Nyandiko, MBChB, MMED, MPH</a></h3>
```
Replace with (no link; there is no working profile page for him right now):
```
<h3>Winstone Nyandiko, MBChB, MMED, MPH</h3>
```

3. Update.

## 35d. New data in public health: NSF logo link

At the bottom of this post, under Funders, the NSF logo links to `http://nsf.gov` (not secure), and the image itself loads over `http://`.

1. Posts > New data in public health > Edit (block editor).
2. Click the NSF logo under Funders > Link icon > change the link to `https://www.nsf.gov/` > Apply.
3. If the image block shows a "not secure" warning or you prefer: top-right ⋮ menu > Code editor > Ctrl+F `http://healthdatasci.org` > change each one to `https://healthdatasci.org`. Then ⋮ > Visual editor.
4. Update.

## 35e. Hide the empty old "Workshops" page

https://healthdatasci.org/workshops/ is an old page from May 2025. It shows only "Sorry, we couldn't find any posts" and nothing on the site links to it. The DSSD workshops now live at /work/dssd/workshops/.

1. Pages > All Pages > hover "Workshops" (the one NOT under DSSD) > Quick Edit.
2. Status: Draft > Update.

This only hides it; it can be published again any time. Don't delete it.

## 35f. Purge and check

Purge the SG cache once, then say "check" and I'll verify all five live.
