## Supervisor Meeting 6 -- November 05, 2020
### Patrick Devanney, Dr. Jessica Enright

### Meeting Summary
##### Discuss what has been done this week
1.    Began to Implement the Optimal Movement Function
> Walked through my current implementation of the Movement script including the implementation of the Tree-Lib package (used to create a Tree of all given paths). Highlighted what had been added and how the code works. Also highlighted areas of work that will be added in future. This led to a discussion on how these next features will work and be introduced. I.e. adapting the graph to contain only "un-found paths" and ways of doing this.

##### Plan of Work
1.    Finish Optimal Movement Feature
> Complete function that will build a tree of un-found paths. This will require an Update to existing code to include a drive function. Then return the longest path. 
> Following this, we discussed about how to adapt and expand the codebase so that we can use the code to Find the Optimal Path / Positions of Towers. Using a MinMax approach. The best path node would be for a set of towers check the maximum path for each node in the graph.