[**HOME**](Home) > [**PROJECT & COMMUNITY**](ConGaLi-project-and-community) > [**ABOUT**](ConGaLi-overview) > [**TODO**](.)

This are the tasks to be completed as we advance on the project:

##&nbsp;<img src="./images/checkmark.png" alt="Open source projects" width="20px"> Originally requested
- [x] The game should tick automatically at a predefined interval, at say, 1 step per second.
- [x] This server allows multiple clients to share the same, synchronized world view.
- [x] Each client is assigned a random color on initialization.
- [x] Creating a point on any grid will create a live cell on that grid with the client’s color. This change should be synchronized across all connected clients. (Using any mechanism to achieve this, such as polling, comet or WebSocket).
- [x] When a dead cell revives by rule #4 , it will be given a color that is the average of its neighbors (that revive it).

##&nbsp;<img src="./images/checkmark.png" alt="Open source projects" width="20px"> Requirement enhancement
- [x]  _Give the creator of the Grid Cell to config the tick interval upon creation._
- [x]  _Implement some kind of users authentication._
- [ ]  _Implement some kind of storage for users data._
- [ ]  _Implement an acceptable Application Error handling mechanism Across the App._
- [ ]  _Implement an acceptable logging mechanism across the App._
- [x]  _Implement unit tests for Models._
- [ ]  _Implement unit test for WebSockets endpoints._
- [ ]  _Implement integration tests for the whole backend services._
- [ ]  _Get to a coverage of at least 70%._
- [ ]  _Add more automates taken from places like [Eric Weisstein's treasure trove](http://www.ericweisstein.com/encyclopedias/life/)_
