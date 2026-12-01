# Step 36: DSSD About and Leadership, NYU CDS logo link

The NYU Center for Data Science logo (Partners row) links to `https://cds.nyu.edu/bulletin/`. That page no longer exists and just bounces to the CDS homepage, so link the homepage directly.

1. Pages > All Pages > "About and Leadership" (under Our Work > DSSD) > Edit with Elementor.
2. Click the HTML widget that holds the page content.
3. In the HTML box, press Ctrl+F and search for `cds.nyu.edu/bulletin`.
4. Find:
   ```
   <a href="https://cds.nyu.edu/bulletin/">
   ```
   Replace with:
   ```
   <a href="https://cds.nyu.edu/">
   ```
   Change only the link. Leave the logo image and everything else as it is.
5. Update.
6. Purge the SG cache, then say "check".

No alignment or sizing changes: the logo stays where it is.
