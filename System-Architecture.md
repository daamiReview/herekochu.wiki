# System Design of daamireview

Our platform is based on the free tools available in the market. So all our platform resources are free and the code is public.

## Resources Used
* Github (For Continous Integration,project management and documentation)
* [Netlify](https://www.netlify.com/) and [Vercel](https://vercel.com) for Continuous Deployment  
* [Zenhub](https://www.zenhub.com/) for project management

## Design
### Code
The code is published in [Github](https://github.com/jungeebah/herekochu). Our code has three main branches 
* master --> this is the production branch
* development ---> this is the dev branch 
* Documents ----> this is the document branch 
>All of the above branches are protected from deletion

The **master** branch of the repo is our production branch. This is protected and nobody can push their changes to the master branch automatically. Use the [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) mechanism to add your changes to the master. Once done the PR request is up for a review. It has to have atleast one reviewer(any collaborator except you can be the reviewer). Then the code passes through the build phase on github integration. Once it's done the code is merged and the branch is deleted.Our production site is [daamireview](https://herekochu.netlify.app)

The **development** branch is the dev environment of our code. This is protected from deletion but everyone(everyone here means collaborators) can push to this branch. The code is not build checked or peer reviewed since this is a dev branch and we do expect it to fail. The dev branch is published [here](https://herekochu.now.sh/)

The **document** branch holds any documents that we may have that is not in the wiki. Its delete protected but anybody can push it.

### Continuous Integration

Once the Pull Request is opened for a branch. The changes are up for review. 
>> Review guidelines
* Has to be someone beside the author.
* Do take a time to check, proof read the code before you approve it. Ask and comment if your confused and hold the approval part.Be bold to point mistakes as it helps the author to be better coder or writer. Do Not just approve it.

While the approve process is going on Github Action will pull the code and pass it through Integration pipeline. There are 9 steps out of which only **build** process has to pass for the code to be merged.
>> The build process consist of docker build of our code on **jekyll/jekyll** [image](https://github.com/jungeebah/herekochu/wiki/Building-your-env-with-Docker). IF for any reason the build process fails than the code cannot be merged. So the merge request has to be deleted and a new Pull request with required changes to fix that bug should be created.

Once reviewed and build process is complete. The code is ready to be merged. This process is automated with [mergify](https://mergify.io/) tool. This should auto merge the Pull request and delete the branch.

### Continous deploy
Once the code is merged to the **master** branch netlify picks up the code and builds it to publish it to our [production website](https://herekochau.netlify.app/)

For the development branch vercel picks up the code and publishes it to the [development website](https://herekochu.now.sh/)