
# Algorithm

We will use the original slimstampen activation-based algorithm shown below to select the next item to learn.

![](https://github.com/UserModels2223/group-project-team-edluma/blob/master/docs/graphs-slimstampen%20activation.png)

After the item has been selected, it will be decided if it will be presented in its standard configuration as _question_ - _answer_ or if it will be flipped so that the original answer will be provided as a question, and the user will have to type in the original question in response.

![](https://github.com/UserModels2223/group-project-team-edluma/blob/master/docs/graphs-flipping%20activation.png)

As seen in the figure above, it will first be checked if the item is a new item, in which case it will not get flipped since it can be assumed that it will be easier for the user to learn it in its original configuration first. 

Originally we planned to then check if the item has already been flipped in the last *n* number of appearances to provide a lower bound for flipping, but decided against implementing this in the end, as we assume that a dynamic flipping rate will have greater benefit for the learner so that an item might be flipped less in the beginning, while the participant is still learning it and the flipping rate increases when the participant knows the item better. Ideally, this dynamic flipping rate should be achievable through the activation parameter explained below alone.

If the first two conditions are false, it will be checked if the flipping activation of the _A<sub>f</sub>_ of the item is above a certain configurable threshold, after which the item will get flipped, and the threshold will be updated. _A<sub>f</sub>_ behaves similarly to the normal activation of the base slimstampen model, as it is influenced by both the number of previous occurrences of the item and the reaction time at each previous occurrence, with the influence of each occurrence decaying over time. Currently, the flipping threshold is set to -0.75 and the initial learning rate parameter $\alpha$ to 0.3.

# Interface

Since our idea does not depend on a specific interface implementation and should, in theory, work with most flashcard-based interfaces, we will reuse the provided OpenSesame template. It might be good for testing to check if the user is seeing a flipped flashcard at the moment, so we might add this as additional (configurable) information to the interface. It could also be interesting to see if having this information has any effect on the learning success of the user.