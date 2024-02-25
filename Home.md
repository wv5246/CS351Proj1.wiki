Welcome to the CS351Proj1 wiki!

Link to site: https://csweb01.csueastbay.edu/~wv5246/html/home.html

CSS:
3 css files were used for this project, some minor css was inline (such ass font set in self-created template body)
1. account.css (for account.html and createaccount.html)

three main components were:
* body (mainly just centered)
* wrapper (create account form; defined header, button and input fields using colors and spacing using width and padding;)
* links (forgot password/submit; underlines when hovered over; smaller font but heavier weight)

2. shop.css (for productX.html)

everything inside 1 grid style container that changes size based on screen size
* container itself (centered header, grey color, holds boxes)
* container boxes (autofit to screen size, images height, product name and price font size and color, button color and letters space when hovered over, product name underlined when hovered over)

3. try.css (home.html)
simple "about us" paragraph and pics
* text (heading and paragraph centered and stretched to justify width
* pictures are made same width for uniformity and use flex to fit to screen size and be side to side


JavaScript:
2 js files were used for this project

1. createaccount.js (for creating account validating input)

simple input validation for form and error messages
* passed in required email, name and password field ids along with form and error name
* if any blank, throw error saying fix

2. Navigation bar js files
* explained in templates section