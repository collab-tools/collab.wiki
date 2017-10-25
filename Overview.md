Collab is a web application that focuses on providing the students, as well as the teachers a common platform to integrate the various resources they may make use of while doing thier projects. 

Students often use a varied mix of tools like GitHub, Google Docs, Emails, Messaging applications to organize and communicate while working on the project. A single point of monitoring the activites will help them save time and track their activities more efficiently. Collab caters to this requirement by seamlessly syncing with the popular tools like Google Drive, GitHub etc used by students. It acts as a project management tool, providing several handpicked functionalities that are featured in tools like Asna, Trello etc.

### Technical Overview

Collab uses JavaScript for both client and server side. JavaScript offers serveral scalable and light weight packages for developing both client side and server side applications.

For server side we use Node.js, which is an open source, cross-platform built on Chrome’s JavaScript runtime for fast and scalable server-side and networking applications. Being an interface to the V8 JavaScript runtime, it enables event-driven programming to the web servers. Also, Node.js comes with npm, the largest package ecosystem of open source libraries in the world.

On the client side we make use of React, Redux and React-routers. Collab being a collaboration tool, would require many real-time changes in data displayed on UI. Rendering the UI every time a data object undergoes change would make the application slow and inefficient. React, a JavaScript Library built by Facebook, helps to create interactive UIs, which operate by creating virtual DOMs. These virtual DOMs, are reloaded whenever an associated data object undergoes change, instead of reloading the entire page. Redux, a predictable state container for JavaScript applications helps to organize the client side data. 

Webpack is used to bundles all of Collab's assets and Babel transpiles it to the current version of JavaScript.