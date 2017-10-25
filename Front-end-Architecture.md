The front-end, or client side follows the Redux architecture, which has a strictly unidirectional data flow. The figure below illustrates the design :


![Front-end Architecture](https://github.com/collab-tools/collab/blob/master/wikiImages/front-end.png)


React components get their data from the Store, which is the single source of truth for the entire client side. Any changes to the store must be made through Action Creators (specifying something happened), which will emit Actions to the Reducers. Reducers are pure functions which compute the new state of the store, also known as state trees (analogous to SQL tables), given some inputs.

The client side can be broken down into the following three parts:

### 1. Rendering UI

Using React.js the application UI is split into components. Each component has its own skeleton that gives the basic HTML structure. Data flows down from its parent components in order to populate this template. Whenever there is a change in Data, any component using the changed data will be generated again.

### 2. Organizing Client Side Data

React solves our view-layer rendering problem, but we still need a way to manage the data on our client-side. We turn to another popular front-end framework, Redux. The whole state of our application is stored in an object tree. The only way to change this state tree is by emitting an Action. Action is an object that describes the event. To specify how these actions transform our state tree, we write pure JavaScript functions known as Reducers. 

### 3. Server Side Updates

Whenever data undergoes changes in the server-side it has to be reflected in the client side. For that, server-side changes should trigger client-side updates. We use WebSockets to address this problem. The WebSocket protocol allows for a persistent, bi-directional, full-duplex connection to be established between a client and a server using TCP. This is the preferred standard for most modern web applications requiring real-time updates.