## Supervisor Meeting 10 -- December 03, 2020
### Patrick Devanney, Dr. Jessica Enright

### Meeting Summary
##### Discuss what has been done this week
1.    Finished Optimal Tower Positioning
> At the beginning of the meeting the first thing I did was walk through with Jess  the code for the Exhaustive Optimal Tower Positioning. We discussed that I had incorrectly named the function "heuristic" so this will have to be changed. Other than that Jess seemed happy with the code and I discussed that this feels logically sound to me and makes use of the Optimal Target Path function.
2.    Made Minor Changes to Existing Code
> I briefly discussed changes made to existing code, mainly in regards to returning all Towers rather than one of the best Towers. Additionally, adapting Tracker() to make use of the search_driver function.
3.    Evaluated Test Cases to Test code on
Finally, I displayed to Jess the test cases I had created - these have not been implemented into Unit Tests yet but the code appears to be correct and produces the correct result.

##### Discussion
1.    A discussion regarding the evaluative process was held
> As both the Exhaustive algorithms for finding the best target paths and the best tower positions have now been created - that will always return the correct answer. The next stage will be to create heuristic versions of these functions.
> We discussed a Time vs. Accuracy approach. I.e. How long will the game last for a heuristic approach compared with an exhaustive. vs. the complexity. Jess suggested that one heuristic approach for the target movement could be to look two steps ahead. Ensure that the next two steps you won't be caught.
> We discussed 3 levels of algorithm; Random, Heuristic, and Exhaustive. 

##### Plan of Work
> Going into the next couple of weeks the project will become a full time effort and so great progress should be made. I will begin looking at Heuristic approaches for these algorithms and additionally setting up a driving suite to calculate the running time of these algorithms in comparison with the accuracy of their results. 
> Next meeting will take place 3pm on Monday 14th December 2020.
