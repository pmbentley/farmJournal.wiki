Welcome to the farmJournal wiki!
<!-- toc -->
## 1. Requirements
* The website follows one season of my farm journal.
* The journal tells a story of gardening and living, through four vignettes that show aspects of the experience of living on a farm in the North American Northeast.
* The user encounters the story visually and associatively, free to choose which vignette - including maps of the area - to explore.
## 2. Design
![wireframe](https://github.com/pmbentley/farmJournal/blob/main/page_screenshots/Wireframe.png)
## 3. Features
* The project uses standard features of a main page and links to four pages showing phases of the farm year.
* The software tools are HTML, CSS, JavaScript, PHP, MySQL, and an API link to Open Street Maps.
* The order in which the user reads and clicks is implied - planting comes before harvesting, after all - but it is optional.
## 4. User experience
* The website is easy to use, with obvious prompts like a brightening when an image is rolled over, indicating its function.
* A single click on an image takes the user to another page, and another click takes them back to the Home page. 
* The website is welcoming and warm with rich image content and a soft patterned background on the home page. This sets the tone for the experience.
* As mentioned, there is no strict rule for "reading" the content, but there is a sequence because there is a story which unfolds experientially through interaction with the site. A user can learn about planting and harvesting a Northeastern garden, can follow a recipe to cook a vegetable pasta meal, and can use the maps to plan a trip to the Beaver Valley region.
* A footer invites the user to enter their information to receive a newsletter. This element is still in development but a screenshot in the main branch shows that the submit button successfully triggers a thank you message.  
## 5. Evaluation
* My interest in programming arose from my early textile education; as a student at art college I discovered computer programming for weave design. This led to an interest in - and a desire to learn - mathematics, specifically algebra and geometry. Weaving is at heart mathematical and so is programming.
* Much later, as I was writing my dissertation investigating patterns on made objects, I decided to try to learn coding so I could write knowledgeably about it. This adventure started with Khan Academy's Summer of Code, which is based on Processing, a JavaScript library. I had no idea what HTML and CSS were, and that I should learn them first!
* This current course started right with a review of the basics. I see, for example, the importance of logic in programming; I had found that part of my first year Philosophy course challenging and still struggle with the concepts. An iPad game that teaches Swift for iOS helped because it is all logic and practicing logic. After all, logic gates are fundamental to the operation of computers: true/false, on/off, open/closed; and they are fundamental to weaving too (up/down, over/under).
* In this course, I have learned how to program with these basics and then have been introduced to many new server-side languages and implementations. The pace has been fierce and I feel myself to be still in the early stages of proficiency or even comfort with these new programming skills. The work continues but at least I am (slightly) past the elementary level in my learning all about this fascinating field.
* ## 6. Tech Specs (information architecture)
* The 5 linked webpages are built with HTML.
* For CSS styling there is both a .css page and a link to a w3schools CSS framework.
* JavaScript is used to display the current date and time on the home page and also to show the current month on the "Cooking" page.
* A PHP linked file responds to the submit button in the feedback form on the home page. This PHP file, "process_form.php," is copied from the example in the PHP exercise doc supplied by the course.
* A "farmJournal" MySQL database has two tables, set up in phpMyAdmin, which populate the tables on the "Cooking" and "Harvesting" pages. The links are in the corresponding php files.
* There is no React code on the webpages. I have included the code for a "Todo" exercise that I completed ("App.js" and "Todo.js" plus a screenshot showing how it appears on localhost) on the main branch.
* As an example of an API I put a link to Open Street Map on the Home page.
* I have not yet deployed the website to a public server. I have a Vercel account but I am unclear how to connect the php code to run on the server. Therefore, the main branch includes screenshots of how the pages look on localhost.
* To track development, the branches show the stages of my web project, starting with the HTML exercise branch. The main branch has the summative code along with the screenshots.



