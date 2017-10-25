The figure blow illustrates the server side of the application:

![Back-End Architecture](https://github.com/collab-tools/collab/blob/master/wikiImages/back-end.png)

Some controllers are left out of the diagram for brevity as the general flow is the same.
* REST API routes: Directs the incoming API request to the appropriate controller.
* WebSockets Controller: Handles WebSocket connection of the client and server.
* Project, Milestone, Task, User and Newsfeed Controller: Handles CRUD actions related to projects, milestones, tasks, users and newsfeed respectively.
* Webhook Controller: Functions to setup webhooks with third party services like Google Drive and GitHub. Also responsible for receiving webhooks.
* Notification Controller: Updates like invitation to a project require the user to be informed through a notification system. Notification Controller provides CRUD actions for notifications, and is also responsible for broadcasting notifications to users/projects through the WebSockets Controller.
* Authentication Controller: Handles authentication functions like login and refreshing of tokens.
* Storage: Provides storage functionality by abstracting away the underlying storage technology(MySQL).