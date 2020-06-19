# Why Docker
Docker is not really needed for this project but it helps in easing the development process.For what is docker do a quick read up on this [article](https://opensource.com/resources/what-docker).
> Docker is basically a container runtime which helps to ship,package and deploy application easily with very little resources.

You can totally ignore docker which is not needed but since installing ruby in windows is a pain so using the docker route will help you to navigate that route. So use it if you think it helps you **don't use it because it is popular or cool** as this adds a level of overhead (footprint is small but still make a choice)

> We are using docker CE (community edition) this is the open source version of it most companies use this as it can do almost everything.
 
## Requirement for docker
There are certain requirement for running docker especially for [windows](https://docs.docker.com/docker-for-windows/install/) which basically requires a 64 bit Windows 10 pro,Enterprise. F.Y.I It's really easy to do a upgrade through cheap Ebay keys.



## Installation
Download and install the package from docker [site](https://docs.docker.com/get-docker/)

## Deployment

Docker is similar to a OS. So the way you install a OS in your computer is download the os image and then install it and make a running OS in your computer. So in a similar fashion for docker you will need a image and then you can use that image to create a docker container (similar to building your home computer).
> We are using **jekyll/jekyll** image

### Docker commands
```python
# download a docker image
docker pull jekyll/jekyll
# install the os/container for your use with the image
# dissecting the commnad
# -it run a shell like the bash shell, the type of shell to be used is specified at the end for this /bin/bash
# -d run in detached mode meaning create the os but i don't want to login now 
# jekyll/jekyll is the image that you want to build it with
docker run -it -d jekyll/jekyll /bin/bash
```
sometime you would want to build your own image for that have a Dockerfile than on the folder with docker file run
``` bash
docker build -t mero_image .
```
The above code will build your own image called mero_image which you can use instead of jekyll/jekyll

### Code deployment
Use the deployment branch for this task as the master branch has stripped down version and doesn't have the full code.
``` bash
git checkout -b deployment
git pull 
docker pull jekyll/jekyll
## for windows
docker run -it -v ${pwd}:/srv/jekyll --name mero_server -p 4000:4000 jekyll/jekyll /bin/bash
### for linux based
docker run -it -v $(pwd):/srv/jekyll --name mero_server -p 4000:4000 jekyll/jekyll /bin/bash
# you should get into a shell now which will look like bash-5.0#
bundle install
jekyll server --watch
```
Now go to your browser and put http://localhost:4000 you should have your site running changing any value to your code should reflect on the website.

### Review deployment
Can work on the new branch that has been checkout from the master branch. As per the developer mentality do check your code in your code before pushing to minimize the amount of bugs mainly because **AS WE ARE USING FREE TOOLS THE AMOUNT OF BUILD PER MONTH IS LIMITED**
``` bash
git checkout -b new_branch
git pull 
docker pull jekyll/jekyll
docker run -it -v $(pwd):/srv/jekyll --name mero_server -p 4000:4000 jekyll/jekyll /bin/bash
# you should get into a shell now which will look like bash-5.0#
bundle install
jekyll server --watch
```
