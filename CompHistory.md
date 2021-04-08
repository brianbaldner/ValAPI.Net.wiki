CompHistory.GetCompHistory gets your comp games through the startindex and endindex. Endindex has a max of 20, and startindex has to be less than endindex. Can also pass through a custom queue and player Id.

`CompHistory his = CompHistory.GetCompHistory(auth, 0, 20, “competitive”, playerid);`