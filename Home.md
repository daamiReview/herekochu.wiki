Welcome to the herekochu wiki!

## How to add document to this wiki.

This can be done easily by adding new pages. A new page button option is present at the top right side.Click it and a option to edit the new page opens. The body is in markdown format. 

### How to add image
To add images to the wiki you need to clone the wiki in your computer same way as the git repo. The address to this wiki is **git@github.com/jungeebah/herekochu.wiki.git**. After the clone is done add your images to the images folder in the repo and then do 
```bash
git add .
git commit -m 'added my image'
git push
```
call the image in your page as 
```bash
[[images/the_image_name_with_extension]]
```

to update the link
```
 git remote rm origin
 git remote add origin git@github.com:daamiReview/herekochu.git
 git remote -v
```
[Article to help](https://mikehadlow.blogspot.com/2014/03/how-to-add-images-to-github-wiki.html)
