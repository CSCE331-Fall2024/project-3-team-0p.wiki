# Welcome to the project-3-team-0p wiki!
This wiki exists to explain the more technical low-level details of our project. This project is a web-app designed for Panda Express that facilitates digital records of orders, employees, inventory, and menu contents. The three main parts of this project are the front-end, back-end, and database. This repository holds the code for both the front end and the back end, but the database is handled through AWS. The project is also broken down into three interfaces: customer, cashier, and manager. The customer and cashier interfaces are focused on placing orders while the manager interface allows managers to see statistics, change menu contents, and manage employees.
# Front-End
## Page Structure and Styling
The pages of our web-app are built with HTML with CSS for styling. All three of our interfaces have several pages linked together. For styling we use a framework called Tailwind CSS which allows us to write all of our CSS code within the HTML files. Tailwind takes key phrases put into the class names of anything in the HTML and compiles one compact CSS file which only has the minimum required "utility classes" from Tailwind to fill out the styling for all of our pages. Manual CSS can still be done on top of this if desired.
## Scripts
Our project has three main scripts: the main script (script.js), the api script (api.js), and the manager script (manager.js). The main script handles the functionality for ordering which is the main purpose of both the customer and cashier interfaces
# Back-End
## Server
## Database