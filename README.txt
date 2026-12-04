MDM WEB FUNDAMENTALS — EXAM-READY EASY-EDIT WEBSITES
====================================================

CONTENTS
- 10 separate HTML files (00 to 09), based on the 10 original website topics.
- Every file follows the same practical-exam structure.
- README explains where to edit each section.

IMPORTANT OFFLINE FILES
1. Keep the college-provided file named exactly: tailwind.min.css
2. Put tailwind.min.css in the same folder as all 10 HTML files.
3. Put the supplied images in a folder named images beside the HTML files.
4. Do not use CDN or internet. The HTML links to ./tailwind.min.css.
5. The ZIP does not contain the college's private Tailwind file or image package; copy those supplied resources from your exam package.

EXAM REQUIREMENTS INCLUDED
- Semantic HTML5: header, nav, main, section, article, form, footer.
- Responsive navigation and mobile-friendly layout.
- Hero section with local image reference.
- Three separate cards with local image references.
- Responsive grid: grid-cols-1 sm:grid-cols-2 lg:grid-cols-3.
- Name, email, select option and seats fields.
- JavaScript email validation.
- Seat validation: minimum 1 and maximum 15.
- Dynamic estimated total when option or seats change.
- preventDefault() on form submit.
- Inline success/error message using DOM textContent.
- No external JavaScript or internet dependency.

HOW TO EDIT QUICKLY
- Institute / website name: search for the brand name near the HEADER and FOOTER.
- Navbar: find "HEADER + NAVBAR".
- Main heading: find "HERO SECTION" and edit the <h1>.
- Hero image: edit the src in the HERO SECTION.
- Card 1, 2, 3: find "CARDS SECTION". Each card has its own comment.
- Card image: edit src="images/filename.jpg".
- Card title/description/price: edit inside that card's article.
- Form options and prices: find "FORM SECTION" and edit the <option> value.
- Footer: find "FOOTER".
- Colors, spacing and font: find the numbered CSS section near the top.
- JavaScript: find "JAVASCRIPT" at the bottom. Keep validation logic intact unless needed.

HOW THE ESTIMATE WORKS
- Each option has a numeric value in its option value attribute.
- Total = selected option price × number of seats.
- For categories where the price is not fixed (hospital / jobs), the page shows "Contact us for details". The sample numeric value is only a placeholder for the estimate logic and should be replaced with the actual fee if supplied by the examiner.
- Some topics use indicative demo amounts where the original page did not show a price. Replace them with the exact amount from your task sheet during the exam.

BEFORE SUBMISSION
- Confirm tailwind.min.css is in the same folder.
- Confirm all images exist in the images folder and filenames match src attributes.
- Open the HTML in browser and test mobile width.
- Test valid and invalid email.
- Test seats 0, 1, 15 and 16.
- Test each dropdown option and the estimate.
- Check browser console for errors.

NOTE
This is a front-end practical demo. It displays a success message but does not send data to a server.
