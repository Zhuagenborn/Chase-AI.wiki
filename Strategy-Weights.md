A role can combine more than one strategy and the importance of each strategy is represented by its ***weight***. The role uses *weighted addition* to get the final action.

Assume:

![strategy-weight](https://github.com/czs108/Chase-AI/blob/main/docs/images/strategy-weight.png)

Then the final level of recommendation for each action is:

![weighted-addition](https://github.com/czs108/Chase-AI/blob/main/docs/images/weighted-addition.png)

The role will choose the action with the ***highest*** value.