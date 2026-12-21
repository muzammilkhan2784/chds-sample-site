# Step 42: Project pages polish (centred column, funders, titles)

## Update Dec 22: centre everything, take the box off Funders
You already did 42a to 42c, so only the CSS changes. Nothing to redo in the posts.

1. Go to **Appearance > Customize > Additional CSS**.
2. Find the block that starts with `/* Step 42: project pages polish` and delete it, down to the last line of that block (the `}` after the `max-height: 54px` line).
3. Paste the new block from **42b** below in its place, then click **Publish**.
4. Purge the SiteGround cache and tell me "check".

What it does, on all 9 project pages:
- **Text column centred:** the text, Key people and papers now sit in the middle of the page (about 750px wide), with the same space on both sides, instead of hugging the left.
- **Funders:** no box and no tiles. The heading and logos are centred, and every logo sits in the same 200 x 80 space so they look the same size (two per row on phones).
- Titles stay as they were in Step 42 (42px, 34px for the two long ones).

See `step-42-funders-preview.png` for a full page with the new look.


## 42a. Upload two logos
Go to **Media > Add New** and upload:
- `funder-facebook.png`
- `funder-bcbs-louisiana.png`

These are the same logos with their extra white space trimmed, so they appear the same size as the others.

The blocks below expect them at `/wp-content/uploads/2026/12/`. If WordPress gives a different address (for example, a `-1` at the end of the name, or a `2027/01` folder), open the image in Media, copy its **File URL**, and use that in the block instead.

The NIH, NSF, Gates and Optum logos are already in Media, so there's nothing to upload for those.

## 42b. Add the CSS (once)
Go to **Appearance > Customize > Additional CSS**, paste this at the very end (under the Step 41 block), then click **Publish**:

```
/* Step 42 (v2): project pages polish (centred text column, plain centred funders, long titles) */

/* Text column: about 85 characters wide, centred on the page */
html body.single-post .elementor-element-281b168 > .elementor-widget-container { max-width: 70ch !important; margin: 0 auto !important; }

/* Project titles: a little smaller on desktop, lines balanced so no single word sits alone */
html body.single-post .elementor-element-3254e27 .elementor-heading-title { text-wrap: balance; }
@media (min-width: 1025px) {
  html body.single-post .elementor-element-3254e27 .elementor-heading-title { font-size: 42px !important; line-height: 1.15 !important; }
  html body.single-post.postid-2077 .elementor-element-3254e27 .elementor-heading-title,
  html body.single-post.postid-2092 .elementor-element-3254e27 .elementor-heading-title { font-size: 34px !important; }
}
@media (max-width: 600px) {
  html body.single-post:is(.postid-2077, .postid-2092) .elementor-element-3254e27 .elementor-heading-title { font-size: 26px !important; line-height: 1.2 !important; }
}

/* Funders: no box, heading and logos centred, every logo in the same size slot */
html body.single-post .funders-band { margin: 2.6em 0 0.5em; padding: 0; background: none; border: 0; border-radius: 0; text-align: center; }
html body.single-post .elementor-element-281b168 .funders-band h2 { margin: 0 0 22px !important; text-align: center !important; }
html body.single-post .funder-logos { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 24px 48px; margin: 0; padding: 0; }
html body.single-post .funder-logos > a { display: flex; align-items: center; justify-content: center; width: 200px; height: 80px; padding: 0; background: none; border: 0; border-radius: 0; box-shadow: none; transition: opacity .15s; }
html body.single-post .funder-logos > a:hover, html body.single-post .funder-logos > a:focus-visible { opacity: .75; border: 0; box-shadow: none; }
html body.single-post .elementor-element-281b168 .funder-logos img { display: block !important; width: auto !important; height: auto !important; max-width: 100% !important; max-height: 72px !important; margin: 0 !important; object-fit: contain; border-radius: 0 !important; }
html body.single-post .elementor-element-281b168 .funders-band .funder-note { margin: 18px 0 0 !important; font-size: 15px !important; text-align: center !important; }
@media (max-width: 600px) {
  html body.single-post .funder-logos { gap: 16px 24px; }
  html body.single-post .funder-logos > a { width: calc(50% - 12px); height: 64px; }
  html body.single-post .elementor-element-281b168 .funder-logos img { max-height: 56px !important; }
}
```

## 42c. Replace the Funders section on six posts
Alignment and sizing: nothing to set in the editor. The CSS centres the heading and logos and sizes them.

For each post, open it the way shown, remove the old Funders heading and logos, and paste the block in the same place. Then click **Update**.

### 1. Using Data To Capture and Change Structural Factors
**Editor:** Elementor. **Funders:** National Institutes of Health

**Now:** **Funders** is its own heading widget, and the NIH logo sits in a separate section below it.

1. Right-click the **Funders** heading widget > **Delete**.
2. Drag an **HTML** widget into the same spot and paste the block.
3. Delete the whole section under it that holds only the NIH logo (hover it, click the section handle at its top, then **Delete**).

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.nih.gov/"><img src="/wp-content/uploads/2022/08/NIH_Master_Logo_Vertical_2Color.png" alt="National Institutes of Health"></a></div></section>
```

### 2. New data in public health
**Editor:** Elementor. **Funders:** National Science Foundation, Facebook

**Now:** **Funders** sits inside the long text block, with the NSF and Facebook logos and an **Award Page** button under it.

1. Click the text block, switch to the **Text** tab (not Visual).
2. Select everything from `<h2` ... `Funders` down to the end of the **Award Page** button (the last `</div>` before the block ends), and delete it.
3. Paste the block in its place. (The award link is kept as a small link under the logos.)

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.nsf.gov/"><img src="/wp-content/uploads/2022/08/nsflogo-e1659365451642-1024x997.jpg" alt="National Science Foundation"></a><a href="https://www.meta.com/about/"><img src="/wp-content/uploads/2026/12/funder-facebook.png" alt="Facebook"></a></div><p class="funder-note"><a href="https://research.facebook.com/blog/2019/05/announcing-the-winners-of-the-content-policy-research-on-social-media-platforms-research-awards/">Facebook research award announcement</a></p></section>
```

### 3. Smart Community-level Targeting by Combining Artificial Intelligence and Mobile Tools
**Editor:** Block editor. **Funders:** Bill & Melinda Gates Foundation

**Now:** **Funders** is a heading block with a plain text line under it ("Bill & Melinda Gates Foundation"), so there is no logo yet.

1. Click the **Funders** heading, then shift-click the Gates text line under it, and delete both.
2. Press **+** in that spot, choose **Custom HTML**, and paste the block.

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.gatesfoundation.org/"><img src="/wp-content/uploads/2022/08/Bill__Melinda_Gates_Foundation_logo.svg-1024x207.png" alt="Bill &amp; Melinda Gates Foundation"></a></div></section>
```

### 4. NSF CAREER: Learning from when, where and by whom data is generated (2019-2024)
**Editor:** Elementor. **Funders:** National Science Foundation

**Now:** **Funders** sits inside the text block, with a few empty lines and the NSF logo under it.

1. Click the text block, switch to the **Text** tab.
2. Select everything from `<h2` ... `Funders` down to the end of the text (the NSF logo and the empty lines after it), and delete it.
3. Paste the block in its place.

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.nsf.gov/"><img src="/wp-content/uploads/2022/08/nsflogo-e1659365451642-1024x997.jpg" alt="National Science Foundation"></a></div></section>
```

### 5. Social Determinants and Risk Prediction
**Editor:** Elementor. **Funders:** Blue Cross Blue Shield of Louisiana, Optum

**Now:** **Funders** sits at the end of the text block, and the BCBS and Optum logos are in a separate two-column section below it.

1. Click the text block, switch to the **Text** tab.
2. Select everything from `<h2` ... `Funders` to the end of the text (the empty lines after it too), and delete it.
3. Paste the block in its place.
4. Delete the section under it that holds only the two logos (section handle > **Delete**).

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.bcbsla.com/"><img src="/wp-content/uploads/2026/12/funder-bcbs-louisiana.png" alt="Blue Cross Blue Shield of Louisiana"></a><a href="https://www.optum.com/"><img src="/wp-content/uploads/2024/09/Optum-Health.png" alt="Optum"></a></div></section>
```

### 6. NYU-Moi Data Science for Social Determinants
**Editor:** Elementor. **Funders:** National Institutes of Health

**Now:** **Funders** sits inside the text block, with the NIH logo under it, then **Related links**.

1. Click the text block, switch to the **Text** tab.
2. Select from `<h2` ... `Funders` down to just before `<h2` ... `Related links`, and delete it (the NIH logo and the empty lines).
3. Paste the block in its place. Keep **Related links** as it is.

```
<section class="funders-band" aria-labelledby="funders-h"><h2 id="funders-h">Funders</h2><div class="funder-logos"><a href="https://www.nih.gov/"><img src="/wp-content/uploads/2022/08/NIH_Master_Logo_Vertical_2Color.png" alt="National Institutes of Health"></a></div></section>
```

## 42d. Purge and check
1. Purge the SiteGround cache (**SG Optimizer > Purge**).
2. Tell me "check". I'll look at all 9 project pages on desktop and phone.
