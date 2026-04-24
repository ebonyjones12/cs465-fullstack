# CS 465 Full Stack Web Application - Travlr Getaways

## Architecture

For the frontend of this project I used three different approaches at different stages. Early on the customer facing side was built using Express with HTML templates and Handlebars, which rendered pages on the server and sent complete HTML to the browser. As the project moved forward I also worked with JavaScript to add dynamic behavior to those pages. The admin side was built as a single page application using Angular, which works very differently because the page loads once and then Angular handles all the updates in the browser without reloading. The SPA felt much faster and more responsive because it only fetches the data it needs instead of reloading the whole page every time.

The backend used a NoSQL MongoDB database because the trip data did not fit neatly into rows and columns like a relational database would require. MongoDB stores data as documents which are flexible and easy to change as the application grows. It also works really well with JavaScript and Node since the data format is basically JSON, which makes passing data between the database and the rest of the app very smooth.

## Functionality

JSON is a data format while JavaScript is a programming language. JavaScript can create and work with JSON but they are not the same thing. JSON is what ties the frontend and backend together because when the Angular SPA makes a request to the Express API, the API sends back JSON data and Angular uses that data to update what the user sees on the screen. It is the common language that both sides of the application understand.

One of the biggest refactors I did was converting the static HTML trip pages into Handlebars templates so the same layout could be reused across multiple pages without copying code. Later when I built the Angular admin side I created reusable components for things like the trip listing and trip edit form. The benefit of reusable components is that when something needs to change you only have to update it in one place instead of tracking down every place it was copied to.

## Testing

Testing a full stack app means making sure all the API endpoints are working correctly for GET, POST, PUT, and DELETE requests. I used tools to send requests to the API and check that the right data came back with the right status codes. Adding security made testing more involved because certain endpoints required a valid JWT token to access. That meant I had to first make a login request to get a token and then include that token in the header of any protected request. Without it the API would return a 401 unauthorized response. Understanding how the authentication layer sits in front of protected routes helped me see how security and API design work together in a real application.

## Reflection

This course helped me a lot in building toward my goal of working in software development and eventually applying these skills to my own business. Before this class I had never built a full stack application from scratch that had a real database, a REST API, and a separate frontend all working together. Now I understand how all those pieces connect. The skills I developed include building and consuming REST APIs, working with MongoDB and Mongoose, building an Angular SPA, implementing JWT authentication, and managing a project across multiple development iterations. These are skills that show up in real job descriptions and I feel a lot more confident talking about full stack development now than I did at the start of this course.
