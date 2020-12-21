Welcome to the Pokemon-Game wiki!
# **Pokemon Game**
In the Pokemon game you need to manage a group of agents whose goal is to catch as many Pokemon as possible before time will run out. The more Pokemon you catch, the more points you earn. The game is played on a game board that is updated, depending on the stage you choose to play (there are 24 different stages, with increasing difficulty). The movement in the board is on a weighted directed graph, on the graph there are Pokemon randomly scattered that the gents can catch by moving close to them on the graph.

Game management will be conducted in the following steps:
 1. Phase selection. 
2. Location of agents to their origin points.
 3. Start of the game.
 4. Continuous management of the agents until the game is over.

![](https://github.com/GiladMoalem/Pokemon-Game/blob/main/wiki_images/%D7%9C%D7%9B%D7%99%D7%93%D7%942.PNG)

# **Speed**
Each edge has a variable called weight. The edge weight affects agent speed. In addition, the agent's speed depends on the value of the Pokemon he eats. That is, as the score he gains increases, his speed increases.
Grade
The game score is determined by the Pokemon values that the agents ate. The score appears on the game screen.
# **Algorithm**
We built an algorithm that we think will give us a good grade in the game. The algorithm has few steps:
1. first, we located the agents near the Pokemons that have the highest value. (it happens in init function).
2. we used "shortstPath" method (that we wrote in the api package) from each agent to every single Pokemon, and we sent the agent to the closest Pokemon. If there are more than one agent that is close to a specific Pokemon, we send one of the agents to this Pokemon, and the rest of them to a different Pokemon. 

**How It Works**
Details of how we built the game:
1.  Step Selection In order to get a reference to the game server, the following method must be run together with the game stage in which you want to play:
game_service game= Game_Server_Ex2.getServer(level_number);
 Following this action, the server builds within it the game board according to the requested step and returns reference to the server, a reference on which we will apply any method related to communication with the server. Then you can get information about the board, information like how many Pokemon and agents there are at that stage. You can also know how the graph looks like (information about the sides and vertices), and know where the Pokemon are located, what type are they and how much they are worth (the value of the Pokemon). To get this information we had to use in the various get methods offered by the server API as detailed in the image above. all the information the server comes in JSON format. when there are two vertices connected in a two-way it means there are two sides between them. The second side will not allow perception of the Pokemon, only the correct side between the two. We know which side of the Pokemon I associated with by the type of the Pokemon. Type with a value of "1" means that the Pokemon is on the side from the lower vertex for you the id value of the vertex.
2. Location of agents to their starting points: Thanks to the information we have from the previous step, we have made a strategic decision on where to place your agents. Positioning is done by use in startNode int (addAgent).
3.Start of the game: The start of the game is done by using the startGame () method the clock is ticking back. Once the time runs out, the game will end, and no more points can be scored. (You can check if the game is still active or check how much time is left).
4. Continuous management of the agents' targeting until the game is over: Each agent has current position values and destination to which of the Pokemon he plans to reach, defined as src and dest, which will contain id values of vertices on the graph. In order to update an agent's dest value, there is chooseNextEdge(int agentID, int nodeID) method. The game server can be told to move the agents on the graph by the move() method. when this method is running, the server will move each of the agents in the game, on the graph, from where the agent is currently positioned, towards the vertex of the target, according to the speed defined to the same agent and based on the time elapsed since the last time the move() method was run. we updated the dest according to the traffic strategy we chose. The movement of the agent will be directed according to the dest. while an agent is on an edge, it is not possible update his dest, as he is currently on his way to some dest. We can update renew the agent's dest only if the current dest is -1. 
After that Pokemon is caught - another will appear in its place at a random position on the graph.
The main methods Ex2 class are (the methods we wrote most of our algorithm on):
Public static void moveAgent (game_service game, directed_weighted_graph gg)- moves each of the agents along the edge, in case the agent is on a node the next destination is chosen (according to the algorithm we wrote).
private static int nextNode(directed_weighted_graph g, int src)- in this method we wrote most of our algorithm that helps us to get as many points as possible. This method is helping the agent to choose his next node smartly. 
private void init(game_service game)-this method initialize the game.

![](https://github.com/GiladMoalem/Pokemon-Game/blob/main/wiki_images/%E2%80%8F%E2%80%8F%D7%9C%D7%9B%D7%99%D7%93%D7%94.PNG)
