Collab follows the Model-View-Controller Architecture, and the project folders and resources are organized as follows:

1. collab/config : contains all files that specify the configurations to be used in test, development and production environments.
2. collab/server : contains all the server side components
3. collab/assets : contains all the client side components
4. collab/tests : contains all the scripts for testing collab

The client and server side of collab are organized as explained below:

### Client side (collab/assets)

The client-side or front-end follows the Redux architecture. It is a popular client-side architecture for web applications built using React.js. It ensures that the data flow is unidirectional. Let's take a look at the compoents in client side:

	a. collab/assets/app/css : CSS for client side pages
	b. collab/assets/app/js : JavaScript for client side
	c. collab/assets/app/test & test_e2e : test scripts

The client side scripts contained in collab/assets/app/js implement the design illustrated in Front-End Architecture. 

a.  Views : Following folders contain the scripts to generate views for the client side :
collab/assets/app/js/containers : The containers for the different views like Projcet Milestones view, projcet Dastboard, News feed etc are placed in this directory.

Jsx scripts in collab/assets/app/js/components populate the view containers in the above folder with various componets of the respective views.

b. Reducers : pure functions which compute the new state tree whenver an action gets trigered by some change in data, are placed in collab/assets/app/js/reducers.

c. Action Creators : The actions mentioned above are emitted by action creators in response to change in data. These action creators can be found in collab/assets/app/js/actions

d. Common utility scripts : collab/assets/app/js/utils contain some utility scripts used in client side.

### Server side (collab/server)

All server side scripts and resources are kept in the collab/server folder. The entry point to the web application/ server start is from the server.js file. Following components make up the collab server:

a. Controller : collab/server/controller contains all the controllers of the MVC architecture. Controller functions for all components of collab are placed in this directory.

b. Models : Contains the script to interact with the database, and provides all the other scripts the  interface to preform any data changes. This can be thought of as the Model part of MVC. All files are contained in collab/server/data/models

c. Utils : Contains some server side helper scripts. (collab/server/utils)

d. REST API Routes : collab/server/routes.js directs the incoming API requests to appropriate controller.