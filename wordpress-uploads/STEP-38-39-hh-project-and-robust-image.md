# Step 38: Add the NYC Health + Hospitals project

The new project is a regular post, like the E-Bikes post. Once it's in the right categories, it appears on its own as the first card on Our Work and on the Stakeholders page (newest first).

## 38a. Upload the photo
1. Go to **Media > Add New Media File** and upload `nyc-hh-bellevue.jpg` (1200 × 800).
2. Click the uploaded image and fill in:
   - **Alternative Text:** `Bellevue Hospital in Manhattan, part of NYC Health + Hospitals, seen from across First Avenue`
   - **Title:** `NYC H+H Bellevue`
3. Close the panel. The image saves automatically.

## 38b. Create the post
1. Go to **Posts > Add New Post**.
2. **Title:** `Responsible AI for Safety-Net Health Systems`
3. Open the three-dot menu at the top right and choose **Code editor**. Paste:

```
<!-- wp:paragraph -->
<p>We work with NYC Health + Hospitals to advance the responsible use of AI in healthcare. Our research focuses on developing and evaluating AI approaches that support health system decision-making, advance health equity, and improve care for diverse patient populations. This work brings together technical innovation and the practical needs of safety-net health systems.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><small>Photo: Bellevue Hospital by <a href="https://commons.wikimedia.org/wiki/File:Bellevue_Hospital_-_NYC_(51709396411).jpg">Ajay Suresh</a>, <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a>, via Wikimedia Commons (cropped).</small></p>
<!-- /wp:paragraph -->
```

4. Click **Exit code editor**.
5. In the right sidebar (**Post** tab):
   - **Categories:** tick **Stakeholders** and **Developing Data Science Methods for Public Health**. Untick **Uncategorized** if it is ticked.
   - **Featured image:** click **Set featured image** and choose **NYC H+H Bellevue**.
   - **Slug:** WordPress fills in `responsible-ai-for-safety-net-health-systems`. Leave it as is.
6. Click **Publish**, then **Publish** again.

Sizing and alignment: nothing to set. The theme shows the featured image whole, at full card width (about 555 × 370 on desktop and 335 × 223 on a phone), and at the top of the project page.

# Step 39: Replace the Robust AI photo

Dr. Chunara asked for an image related to the work instead of the stock classroom photo. The new image is Figure 1 of the Center's own ACL 2026 paper (Miao Zhang, Kelly Chen, Md Mehrab Tanjim, Rumi Chunara). It shows the problem the project tackles: the same question gets a correct answer for one user and a misleading one for another, depending on the identity they mention. ACL papers are released under CC BY 4.0, so all it needs is a credit line.

## 39a. Upload the figure
1. Go to **Media > Add New Media File** and upload `robust-ai-identity-figure.png` (1200 × 800).
2. **Alternative Text:** `Diagram from the Center's ACL 2026 paper: the same question gets a correct answer for a full-time worker and a misleading one for an unemployed user, and a three-stage approach keeps answers accurate regardless of identity`
3. **Title:** `Robust AI identity figure`

## 39b. Swap it on the post
1. Go to **Posts**, open **Robust and Adaptive AI for Health** and click **Edit**.
2. In the right sidebar, click the current featured image (the classroom photo), then **Replace**, and choose **Robust AI identity figure**.
3. Scroll to the end of the post, below the last paper. Click **+**, add a **Paragraph** block, switch to the Code editor (three-dot menu > **Code editor**) and paste this as the last block:

```
<!-- wp:paragraph -->
<p><small>Figure: Zhang, Chen, Tanjim &amp; Chunara, <a href="https://aclanthology.org/2026.acl-long.884/">Identity-Robust Language Model Generation via Content Integrity Preservation</a> (ACL 2026), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</small></p>
<!-- /wp:paragraph -->
```

   Exit the code editor and click **Save** (or **Update**).

Do not delete the classroom photo from the Media Library. It is still used elsewhere on the site.

## 39c. Purge and check
1. Go to **SiteGround > Caching** (or the SG Optimizer bar) and click **Purge SG Cache**.
2. Tell me "check", and I will verify: H+H is the first card on Our Work and Stakeholders, its page has the photo and credit, the Robust AI card and page show the new figure, and nothing overflows on phones.
