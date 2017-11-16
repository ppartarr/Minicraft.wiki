### October 19th
* First meet-up
* Threw out some ideas for the project

### October 23rd
* More brainstorming
* Set up a vote to select the final idea

### October 26th
* Decide to create/extend a game
* One member already found a game - Minicraft
* Decided to implement distributed control over the character
* Familiarized with the code and the game itself
* Drew a diagram of the system structure

### November 1st
* Split the codebase into server and client parts (clones at this point)
* Looked at Java RMI and tried to incorporate it in the code

### November 15
* Split into two teams: initialization and input handling.
* Input was sent correctly over the network. The major problem was that we accidentally created two input handlers on the server.
* We discussed alternatives for sending initialization.

### November 16
* Input team added a fix for when the client loses focus while holding a key.