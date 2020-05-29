# Pull Request
This is a guideline for managing PR request for our project. The project is a fun collaborative work where we encourage everyone to look, learn and work on the site/code as per their interest and understanding.As stated in our [System Architect document](https://github.com/jungeebah/herekochu/wiki/System-Architecture) we do protect our master by limiting everyone's ability to push changes directly. To publish our code to the master we do require a [Pull Request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) to be generated,reviewed and then merged. 

## PR request merge procedure
To merge the PR request we do have some requirement in place.
* Need to be approved by at least 1 reviewer.
* Need to pass the build phase
* Mergify approves the merge request once above two process is finalized 

## Things to watch
* Make a habit to go through what is change by looking through files changed tab. Do make a comment if something you don't understand. Codes are read more than written **this is how you learn coding**
[[images/item_changed.png]]
* Every PR request gets deployed to a new environment so do check the deployment before providing an approval. As per the image below
[[images/Screen Shot 2020-05-29 at 9.33.03 AM.png]]
* Once the deployment looks good than go through all the build check and see if almost all of them are passing
**Then only provide the approval**


## Responsibility
As the saying goes **With great power, comes great responsibility.** .Be responsible and check before you commit and approve.