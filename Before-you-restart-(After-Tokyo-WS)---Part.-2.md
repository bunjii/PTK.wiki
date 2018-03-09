this article follows the article below:
https://github.com/bunjii/PTK/wiki/Before-you-restart-(After-Tokyo-WS)

# 4. Branching Rules

I am trying to re-organize the branching rules, not by thinking alone from scratch but by introducing one of the best practices, which is [this](http://nvie.com/posts/a-successful-git-branching-model/) one made by Mr. Vincent Driessen back in 2010. there is an extension of git called "git-flow extension" implementing his concept, but my intension is not to introduce the extension but only the concepts, since the scale of our development is rather small (only five of us). 

I won't (be able to) repeat the contents here, but the key points are below:  
> * 2 "main branches" which are called "master" and "develop"  
> * 3 types of "supporting branches" called "Feature branches", "Release branches" and "Hotfix branches"  

In our case, "master" branch will be used when we finished developing of Ver. 0.5. Before that moment it stays as the record of Tokyo WS. "develop" was created, deriving from "master". "develop" will always be the main trunk of our development.  

We will use a lot of "Feature" branches when we need to develop/modify some part of the codes. we make for example "feature-change-class-properties" branch or "feature-change-component-X" branch. The lifetime of a "Feature" branch is just until the finish of that specific purpose. Once the develop/modify finishes, the "Feature" branch will be merged back to "develop" branch (please don't merge back to "master" ! ). Once it is merged to the "develop", the Feature branch should be deleted both from local and remote.

Since we will need to track the past changes in the future, please be specific to the kind of change purposed by each "Feature" branch. We might feel like changing / improving some parts which occasionally occur to the mind while working with tasks purposed by the "Feature", but please don't do that. Instead you could write down in the To-Do lists in "Project" in GitHub.

And since "develop" will merge other branches by somebody else's "Feature" branches while you work with your "Feature" branch, it should be desirable that you work with your Feature branch in a short time frame, or from time to time you pull the current "develop" to your feature so that there will be less conflict items when you merge back your Feature branch to "develop".

(update 9th Mar. below)

The naming rules of Feature/Release/Hotfix branches: (for the moment, only Feature matters..)

For those "Supporting Branches", the name of the branch should start with "Feature_" (or "Release_", "Hotfix_"), followed by the content of the change, such as "Feature_Change-X-Class", etc.




