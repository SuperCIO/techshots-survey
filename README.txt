TECHSHOTS SURVEY - WHAT TO DO
=============================

FILES IN THIS FOLDER
- index.html        The page. Shows the banner. Clicking it opens your form.
- survey_banner.jpg The banner image (keep it in the SAME folder as index.html).
- TechShots.pdf     Ready-made PDF version. Attach it to an email if you prefer.
- robots.txt        Asks Google not to list your site.

TO TEST ON YOUR COMPUTER
1. Open this folder in VS Code.
2. Double-click index.html (or right-click > Open with Live Server).
3. You should see the banner. Click it: your form opens.

TO PUT IT ON THE INTERNET (GitHub + Vercel)
1. Create a new repository on GitHub and push everything in this folder.
2. In Vercel, click "Add New > Project", pick that repository, click Deploy.
3. Vercel gives you an address like https://techshots-survey.vercel.app
   Open it. Share that address with anyone.

TO CHANGE THE LINK LATER
Open index.html, search for  forms.gle  and replace the address
between the quotation marks. Save, push to GitHub, Vercel updates itself.

IF YOU WANT TO USE THE HTML AS AN EMAIL BODY
Emails need the full image address. In index.html change
   src="survey_banner.jpg"
to
   src="https://YOUR-VERCEL-ADDRESS/survey_banner.jpg"
