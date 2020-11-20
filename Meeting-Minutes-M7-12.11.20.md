## Supervisor Meeting 7 -- November 12, 2020
### Patrick Devanney, Dr. Jessica Enright

### Meeting Summary
##### Discuss what has been done this week
1.    Worked on Converting prior code
> Throughout the week I spent time changing the Distance function from using a Dictionary to using Numpy Arrays. However, this proved to be challenging and made the code base confusing so we discussed the decision to convert this back with the possibility of implementing Numpy arrays further down the line. 
2.    Created a Search Driver function that will call all the required functions and output whether the Target node has been found or not.
> Discussed the completion of the Search Driver function that has now allowed the Optimal Movement function to be completed. This function can now be used that when Given a Graph, Target Node, and Tower will output the Longest paths for the user.

##### Discussion
1.    Due to confusion regarding the MinMax a discussion was held to alleviate my concerns
> Jess talked me through her thought process in regards to this approach to find the optimal tower positions. Where we discussed the different scenarios of Smart vs. Dumb towers. This process will iterate through every possible position of Tower and calculate the Longest path available when these towers are placed, this process will be repeated and output the best tower positions. 
> Complete the work left outstanding from the last week - the search driver and implementation of the Optimal target movement script.

##### Plan of Work
1.    Conclude work for Optimal Movement Paths
> Update current code base to perform minor fixes to the code base 
2.    Begin/Complete Implementation of the Optimal Tower positioning.
> Use the MinMax strategy to output the optimum tower positioning for a given Graph and Tower Count.
 

Meeting Plan

As per prior meetings, my plan is to discuss What I have done this week. What my plan is. And any questions I have.

•	Discuss my next steps 
o	Unlike prior weeks.  I have quite a discussion (that I’ll outline below) so I’m going to leave this section blank as what I do next may change dependent on the outcome of that.

•	Questions
o	We discussed the process of using this optimal movement for the heuristic optimal placement of the Towers. Which I have a good idea of how to go about implementing. However, the idea we discussed of using the optimal Movement and optimal Tower Positions in the “game” you proposed I don’t understand. The concept of a MinMax approach doesn’t make sense to me. In order to gather the optimal position of the Towers or the Target you must know the other as the optimal position is dependent on the other. So, one has always got to give. I’m not sure if I’ve been overthinking what we discussed last week but in this situation I’m unsure of how to implement two heuristic approaches together to find the optimal Tower and Target. If I have misinterpreted what you have said, I do apologise.
