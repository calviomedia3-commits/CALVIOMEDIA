CALVIO WEBSITE — FINAL STATIC VERSION
====================================

FILES
-----
index.html            Main website
portfolio-data.js     YouTube and Behance portfolio links
thank-you.html        Contact-form confirmation page
assets/               CALVIO logo, favicon and original logo image

OPEN ON YOUR MAC
----------------
1. Download and extract the ZIP file.
2. Open the extracted folder.
3. Double-click index.html to preview in Safari or Chrome.
4. Keep index.html, portfolio-data.js, thank-you.html and the assets folder together.

ADD PORTFOLIO LINKS
-------------------
Open portfolio-data.js with a text editor (Visual Studio Code is recommended).
Add YouTube items to the videos array, Behance photo grading projects to
photoGrading, and Behance album projects to albumDesign. Examples are included
inside the file. Save and redeploy the whole folder after editing.

PUBLISH ONLINE (NETLIFY DROP)
-----------------------------
1. Create/sign in to a Netlify account at https://app.netlify.com/.
2. Open https://app.netlify.com/drop.
3. Drag the extracted calvio-final-website folder to the drop area.
4. Netlify will publish it and show a temporary *.netlify.app address.
5. In your Netlify site dashboard, open Forms and enable form detection.
   Redeploy the site after enabling it if required. The contact form is a
   Netlify Forms form; it does not use a custom backend or database.
6. In Forms, confirm that the form named "calvio-enquiry" is detected. Submit
   a test enquiry and check the submissions list.
7. Set an email notification in the Netlify dashboard if you want submissions
   forwarded to your inbox.

BUY A DOMAIN
------------
1. Open a domain registrar such as https://www.godaddy.com/en-in/domains or
   https://www.hostinger.com/in/domain-name-search.
2. Search for calvio.com first. If unavailable or priced as a premium domain,
   check calvio.in as an alternative.
3. At checkout, review the TOTAL amount, registration term, renewal price,
   taxes and optional add-ons. Introductory offers can require multi-year
   purchases and renew at a higher price.
4. Buy the domain in your own account using your own email and phone number.
   Enable two-step verification and auto-renewal; do not share your password.
5. In Netlify, open Domain management / Domains and add the domain you bought.
6. Follow the DNS instructions shown by Netlify at your domain registrar.
   Do not copy DNS values from another site or guess them.
7. Wait for DNS and HTTPS provisioning to finish, then test both the root
   domain and www version.

IMPORTANT NOTES
---------------
- This is a static portfolio website. It has no custom admin dashboard,
  user login, database or video hosting. YouTube is used for video embeds;
  Behance links are used for Photo Grading and Album Design projects.
- Portfolio data is currently empty by design. Add your own public YouTube and
  Behance URLs in portfolio-data.js before or after publishing.
- Netlify Forms only works after this site is deployed on Netlify and form
  detection is enabled in the Netlify dashboard.
- The exact domain availability and price must be confirmed at checkout.
- No domain has been purchased and the website has not been published online.

BRAND / DOMAIN CHECK NOTICE
---------------------------
A web check on 18 Dec 2026 found an active creator-tool website using the exact
name CALVIO at calvio.in. That domain is already in use. Before spending on the
brand or registering a different CALVIO domain, run an Indian trademark search
for the word and similar-sounding marks in relevant classes:
https://tmrsearch.ipindia.gov.in/tmrpublicsearch/
This is not legal clearance. Consider professional trademark advice if you plan
to build the brand long-term. calvio.com availability was not confirmed; only
the registrar's live checkout can confirm it.
