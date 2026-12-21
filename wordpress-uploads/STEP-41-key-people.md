# Step 41: Key people on the project pages

Dr. Chunara approved the lists on Dec 20. Each project page gets a **Key people** heading with the names (linked to their websites) right above **Relevant Papers**, like the sample.

## 41a. Add the CSS (once)
Go to **Appearance > Customize > Additional CSS**, paste this at the very end, then click **Publish**:

```
/* Step 41: Key people list on project pages (like the sample) */
html body ul.key-people.key-people { list-style: none !important; padding: 0 !important; margin: 0.8em 0 1.6em !important; display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 14px 28px; }
html body ul.key-people.key-people li { list-style: none !important; margin: 0 !important; padding: 0 !important; line-height: 1.35 !important; }
html body ul.key-people.key-people li::before { content: none !important; }
ul.key-people a, ul.key-people .kp-name { font-weight: 600; }
ul.key-people .kp-role { display: block; font-size: 0.9rem; color: #6b6b6b; margin-top: 2px; }
.key-more { font-size: 0.95rem; }
```

## 41b. How to add a block to a post
Each post below says which editor it uses.

- **Block editor:** open the post (**Posts > Edit**). Click just above the **Relevant Papers** heading, press **+**, choose **Custom HTML**, paste the block, then click **Update**.
- **Elementor:** open the post with **Edit with Elementor**.
  - If **Relevant Papers** is its own heading widget, drag an **HTML** widget directly above it and paste the block.
  - If **Relevant Papers** is inside a text block, click that text block, switch its editor to the **Text** tab (not Visual), and paste the block on a new line just before the Relevant Papers heading.
  - Click **Update**.

Alignment and sizing: nothing to set. The CSS makes a grid with 3 columns on desktop and 1 on phones, lined up with the headings.

## 41c. The nine blocks

### 1. Using Data To Capture and Change Structural Factors
**Editor:** Elementor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Yuan Zhao, Miao Zhang, Vishwali Mhasawade, Nabeel Abdur Rehman, Yijun Tian

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><span class="kp-name">Yuan Zhao</span><span class="kp-role">Former PhD student</span></li><li><a href="https://miaozhng.github.io/">Miao Zhang</a><span class="kp-role">Former PhD student</span></li><li><a href="https://vishwali.github.io/">Vishwali Mhasawade</a><span class="kp-role">Former PhD student</span></li><li><a href="http://nabeelar.com/">Nabeel Abdur Rehman</a><span class="kp-role">Former PhD student</span></li><li><a href="https://www.yijuntian.com/">Yijun Tian</a><span class="kp-role">Former MSc student</span></li></ul>
```

### 2. New data in public health
**Editor:** Elementor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Miao Zhang, Vishwali Mhasawade, Harvineet Singh, Yuan Zhao, Nabeel Abdur Rehman, Yijun Tian, Mohammad Akbari, Jason Liu

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><a href="https://miaozhng.github.io/">Miao Zhang</a><span class="kp-role">Former PhD student</span></li><li><a href="https://vishwali.github.io/">Vishwali Mhasawade</a><span class="kp-role">Former PhD student</span></li><li><a href="https://harvineet.github.io/">Harvineet Singh</a><span class="kp-role">Former PhD student</span></li><li><span class="kp-name">Yuan Zhao</span><span class="kp-role">Former PhD student</span></li><li><a href="http://nabeelar.com/">Nabeel Abdur Rehman</a><span class="kp-role">Former PhD student</span></li><li><a href="https://www.yijuntian.com/">Yijun Tian</a><span class="kp-role">Former MSc student</span></li><li><a href="https://scholar.google.com/citations?user=JU344KEAAAAJ&amp;hl=en">Mohammad Akbari</a><span class="kp-role">Former postdoc</span></li><li><a href="https://jxnl.co/">Jason Liu</a><span class="kp-role">Former undergraduate researcher</span></li></ul>
```

### 3. Smart Community-level Targeting by Combining Artificial Intelligence and Mobile Tools
**Editor:** Block editor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Nabeel Abdur Rehman

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><a href="http://nabeelar.com/">Nabeel Abdur Rehman</a><span class="kp-role">Former PhD student</span></li></ul>
```

### 4. NSF CAREER: Learning from when, where and by whom data is generated (2019-2024)
**Editor:** Elementor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Vishwali Mhasawade, Harvineet Singh, Yuan Zhao, Miao Zhang, Rina Singh, Yijun Tian, Nabeel Abdur Rehman, Mohammad Akbari

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><a href="https://vishwali.github.io/">Vishwali Mhasawade</a><span class="kp-role">Former PhD student</span></li><li><a href="https://harvineet.github.io/">Harvineet Singh</a><span class="kp-role">Former PhD student</span></li><li><span class="kp-name">Yuan Zhao</span><span class="kp-role">Former PhD student</span></li><li><a href="https://miaozhng.github.io/">Miao Zhang</a><span class="kp-role">Former PhD student</span></li><li><a href="https://rsingh43.github.io/">Rina Singh</a><span class="kp-role">Former postdoc</span></li><li><a href="https://www.yijuntian.com/">Yijun Tian</a><span class="kp-role">Former MSc student</span></li><li><a href="http://nabeelar.com/">Nabeel Abdur Rehman</a><span class="kp-role">Former PhD student</span></li><li><a href="https://scholar.google.com/citations?user=JU344KEAAAAJ&amp;hl=en">Mohammad Akbari</a><span class="kp-role">Former postdoc</span></li></ul>
```

### 5. Social Determinants and Risk Prediction
**Editor:** Elementor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Vishwali Mhasawade, Yuan Zhao, Mohammad Akbari, Nabeel Abdur Rehman

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><a href="https://vishwali.github.io/">Vishwali Mhasawade</a><span class="kp-role">Former PhD student</span></li><li><span class="kp-name">Yuan Zhao</span><span class="kp-role">Former PhD student</span></li><li><a href="https://scholar.google.com/citations?user=JU344KEAAAAJ&amp;hl=en">Mohammad Akbari</a><span class="kp-role">Former postdoc</span></li><li><a href="http://nabeelar.com/">Nabeel Abdur Rehman</a><span class="kp-role">Former PhD student</span></li></ul>
```

### 6. NYU-Moi Data Science for Social Determinants
**Editor:** Elementor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li></ul><p class="key-more">The program is led jointly with Moi University and Brown University. See the <a href="/work/dssd/about-and-leadership/">full program leadership</a>.</p>
```

### 7. E-Bikes, Urban Mobility, and Health
**Editor:** Block editor. Put it right above the **Related links** heading (this post has no Relevant Papers).

**People:** Rumi Chunara

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li></ul>
```

### 8. Robust and Adaptive AI for Health
**Editor:** Block editor. Put it right above **Relevant Papers**.

**People:** Rumi Chunara, Dongkyu Cho, Miao Zhang

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><a href="https://sites.google.com/view/dongkyu-cho/home">Dongkyu Cho</a><span class="kp-role">PhD student</span></li><li><a href="https://miaozhng.github.io/">Miao Zhang</a><span class="kp-role">Former PhD student</span></li></ul>
```

### 9. Responsible AI for Safety-Net Health Systems
**Editor:** Block editor. Put it between the description and the small photo credit line (the post has no Relevant Papers heading).

**People:** Rumi Chunara, Sam Lake, Muzammilkhan Pathan

```
<h2>Key people</h2><ul class="key-people"><li><a href="https://rumichunara.github.io/">Rumi Chunara</a><span class="kp-role">Director</span></li><li><span class="kp-name">Sam Lake</span><span class="kp-role">Research team</span></li><li><span class="kp-name">Muzammilkhan Pathan</span><span class="kp-role">Research team</span></li></ul>
```

## 41d. Purge and check
Purge the SG cache, then tell me "check". I will look at all nine pages on desktop and phone.
