# Step 37: Student Opportunities, one "Workshops" tab (Dr. Chunara's Dec 3 request)

Right now the page has 6 tabs. The last three are "Workshop: GenAI & HPC", "Workshop: Assessing climate impacts on population health" and "Flyers". She asked for the workshop info and flyers to be one tab called "Workshops", with no flyer repeated.

After this step the page has 4 tabs: NYU Students, External Students, Prospective PhD Students, Workshops. The internship and thesis flyers stay where they already are (NYU Students tab). No new uploads.

## 37a. Turn the GenAI tab into "Workshops"

1. Pages > All Pages > "Student Opportunities" (slug student-focused-initiatives-2) > Edit with Elementor.
2. Click the Tabs widget. In the left panel you see the 6 tab items.
3. Open the 4th item, "Workshop: GenAI & HPC".
4. Title: change it to `Workshops`
5. Content: switch the editor to the **Text** tab. Click at the very start (before the flyer `[caption ...]`) and paste:

```
<h2>Generative AI and High-Performance Computing</h2>
```

6. Switch to **Visual**. Click into each of these three headings and change the dropdown from "Heading 2" to **Heading 3**:
   - What Participants Loved
   - Suggestions for Future Workshops
   - Looking Ahead

   (They now sit under the workshop name, so they are one level smaller.)

7. Switch back to **Text**, click at the very end of the content (after "we can't wait to see you at the next one!"), press Enter, and paste this whole block:

```
<h2>Assessing Climate Impacts on Population Health</h2>
<p>The workshop provided an overview of existing climatic data and its application in analyzing the impact of environmental exposures on population health. It was divided into two parts. The first part focused on key concepts in geospatial analysis, major sources of climatic data, and the challenges of using such data in population health research. In the second part, participants had the opportunity to gain hands-on experience working with open-access meteorological data using the statistical software R.</p>
<h2>CHDS Symposium</h2>
<p>The Center’s symposium ran on Friday, September 15, from 9:00 AM to 5:00 PM in room 802 of the Kimmel Center. The full agenda is below.</p>
[caption id="attachment_2612" align="aligncenter" width="612"]<a href="https://healthdatasci.org/wp-content/uploads/2025/05/NYU-CHDS-Symposium-Agenda.png"><img class="size-full wp-image-2612" src="https://healthdatasci.org/wp-content/uploads/2025/05/NYU-CHDS-Symposium-Agenda.png" alt="CHDS symposium agenda: Friday, September 15, Kimmel Center 802, 9:00 AM to 5:00 PM" width="612" height="791" /></a> Symposium agenda[/caption]
```

   The climate text is the same text that is in the 5th tab now. The agenda uses the full-size image (612 px wide) so it stays sharp, centred like the GenAI flyer.

## 37b. Delete the two old tabs

8. Still in the Tabs widget's item list, hover "Workshop: Assessing climate impacts on population health" and click the trash icon.
9. Hover "Flyers" and click the trash icon.
10. Check the list now shows exactly 4 items: NYU Students & Potential Trainees, External Students & Potential Trainees, Prospective PhD Students, Workshops.

## 37c. Save and check

11. Click **Update**.
12. Purge the SG cache.
13. Say "check" and I'll verify on desktop and phone: 4 tabs, both workshop flyers once each, the internship and thesis flyers still only on the NYU tab, nothing running off the side.

Sample to compare: https://muzammilkhan2784.github.io/chds-sample-site/students.html (click the Workshops tab).
