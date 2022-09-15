
# Algorithm

We will make use of the original slimstampen activation-based algorithm shown below to select the next item to learn.

![](https://github.com/UserModels2223/group-project-team-edluma/blob/master/docs/graphs-slimstampen%20activation.png)

After the item has been selected, it will be decided if it will be presented in its normal configuration as _question_ - _answer_ or if it will be flipped, so that the original answer will be provided as a question and the user will have to type in the original question as a solution.

![](https://github.com/UserModels2223/group-project-team-edluma/blob/master/docs/graphs-flipping%20activation.png)

As it can be seen in the figure above, it will first be checked, if the item is a new item, in which case it will not get flipped, since it can be assumed, that it will be easier for the user to learn it in its original configuration first. 

Afterwards, it will be checked, when the item was last flipped. If it was flipped within the last _n_ appearances, it would not immediately get flipped again to allow the user to see the item repeatedly in the same configuration and memorize it when getting presented the item initially. This number of stable turns is not fixed and could either be configurable per dataset or item or decrease over time as the item gets shown in larger periods as the user manages to retain it.

If the first two conditions are false, it will be checked if the flipping activation of the _A_ f of the item is above a certain configurable threshold, after which the item will get flipped and the threshold is reset. 

# Interface

Since our idea does not depend on a specific interface implementation and should in theory work with most flashcard-based interfaces, we will reuse the provided OpenSesame template. It might be good for testing to see if the user is seeing a flipped flashcard at the moment so we might add this as additional (configurable) information to the interface. It could also be interesting to see if having this information has any effect on the learning success of the user.