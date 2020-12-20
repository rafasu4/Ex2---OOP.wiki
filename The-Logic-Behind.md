At the start of the game, the server will provide the number of agents and pokemon, according to the current scenario,  
While the pokemon will appear on random edges, the starting position of the agents is for the player choosing.  
For maximize score, we chose to place the agents near the highest value pokemon.  
From this point, the game will run.  
The algorithm we chose is for each agent to calculate the distance between its location, to all the given pokemon's.  
The agent will choose a the pokemon to chase by the shortest path algorithm - that way we make sure the number of caught  
pokemon is the highest.