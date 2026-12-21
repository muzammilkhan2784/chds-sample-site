# Step 40: Dr. Chunara's Dec 20 answers

These changes cover:
- her new title (Tandon only)
- her new headshot
- "NYU School of Global Public Health" on the Team page
- the symposium year
- removing the 2026 DSSD workshop

She also approved the H+H title and the Key people lists. The H+H title is already live. Key people is not on the live site yet, so its steps come next as Step 41.

## 40a. Team page: new title and headshot
1. Go to **Media > Add New Media File** and upload `rumi-chunara-headshot.jpg` (480 x 480, already cropped like the old one).
   - **Alternative Text:** `Photo of Rumi Chunara`
2. Go to **Pages > Team & Partners > Edit with Elementor**.
3. Click Rumi's card (the Team Member widget at the top).
4. **Image:** click the photo, then choose `rumi-chunara-headshot`. Keep the image size the same as before.
5. Leave **Name** (`Rumi Chunara, PhD`) and **Designation** (`Director`) as they are.
6. **Description:** replace the two lines with:

```
Associate Professor, Computer Science &amp; Engineering<br>NYU Tandon School of Engineering
```

   If the Description box is a visual editor, type the two lines with a line break (Shift + Enter) between them:
   - Associate Professor, Computer Science & Engineering
   - NYU Tandon School of Engineering

## 40b. Team page: Across NYU
Stay in the same Elementor page.
1. In **Across NYU**, click the NYU School of Global Public Health logo (the Image widget).
   - **Link:** change `https://publichealth.nyu.edu/department/biostatistics` to `https://publichealth.nyu.edu/`
   - **Alt text** (on the image in the Media panel, or the widget's alt field): `NYU School of Global Public Health`
2. Click the text under that logo (Text Editor widget) and change `NYU School of Global Public Health, Biostatistics` to:

```
NYU School of Global Public Health
```

3. Click **Update**.

Leave Prince Amegbor's card alone. His own role is at the School of Global Public Health, so it stays as it is.

## 40c. Student Opportunities: symposium year
1. Go to **Pages > Student Opportunities > Edit with Elementor**, then click the Tabs widget and open the **Workshops** tab.
2. In the CHDS Symposium sentence, change `Friday, September 15, from 9:00 AM` to:

```
Friday, September 15, 2023, from 9:00 AM
```

3. Optional: open the agenda image in the Media Library (`NYU-CHDS-Symposium-Agenda`) and set its **Alternative Text** to `CHDS symposium agenda: Friday, September 15, 2023, Kimmel Center 802, 9:00 AM to 5:00 PM`.
4. Click **Update**.

## 40d. Remove the 2026 DSSD workshop
She confirmed it is not happening.

1. **Workshops listing.** Go to **Pages > DSSD Workshops > Edit with Elementor**, then click the HTML widget. Find this card and delete it (from `<article` to `</article>`). It is the first card in the list:

```
<article class="card"><img src="/wp-content/uploads/2026/11/dssd-w26-plan.jpg" alt="Large group photo of workshop participants on a rooftop terrace beside program banners" class="cover" loading="lazy"><h3><a href="/work/dssd/workshop-2026/">2026 workshop</a></h3><p><strong>Dates to be announced</strong><br>Causal Modeling &amp; Machine Learning with Applications to Social Determinants of Health</p><a class="learn" href="/work/dssd/workshop-2026/">Read more<span class="sr-only"> about the 2026 workshop</span></a></article>
```

   Click **Update**. Four cards stay: 2025, 2024, 2023 and 2022.

2. **DSSD overview card.** Go to **Pages > DSSD Program Archive > Edit with Elementor**, then click the HTML widget. Change `with slides and photos, and the planned 2026 workshop.` to:

```
with slides and photos.
```

   Click **Update**.

3. **Our Work DSSD card.** Go to **Pages > Our Work > Edit with Elementor**, then open the DSSD archive card (an HTML widget). Change `the 2022&ndash;2025 workshops and the planned 2026 workshop, the Social` to:

```
the 2022&ndash;2025 workshops, the Social
```

   Click **Update**.

4. **The 2026 page itself.** Go to **Pages**, hover over **DSSD 2026 Workshop** and click **Trash**. Trash can be undone for 30 days. Leave the photo `dssd-w26-plan.jpg` in the Media Library.

## 40e. DSSD leadership: her link
Her old School of Global Public Health profile link no longer fits, so point it to her own site.
1. Go to **Pages > DSSD About and Leadership > Edit with Elementor**, then click the HTML widget.
2. Change `https://publichealth.nyu.edu/faculty/rumi-chunara` to:

```
https://rumichunara.github.io/
```

3. Click **Update**.

Leave the past workshop pages (2024 and 2025) as they are. Their instructor bios describe her title at the time of each workshop.

## 40f. Purge and check
Purge the SG cache, then tell me "check".
