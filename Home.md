### How to use from terminal : 
* clone the repo on your local PC - it's just html/css img at the moment so nothing else needs to be set-up :
```git clone https://github.com/GadagoNPO/website.git```
* cd website
* ```git checkout -b dev-staging```
* ```git pull origin dev-staging```
* ```git checkout -b _name-of-your-branch```_ where name-of-your-branch is gad-xxx where xxx is a simple title or a feature code or issue number for example
* do your changes
* ```git add your_changed_file```
* ```git commit your_changed_file -m "gad-xxx your clever comment"```
* ```git push origin gad-xxx```
* On github : create new pull-request with base : dev-staging, compare : gad-xxx
* if you are confident :  merge the pull-request or ask review to Jerome who will merge
* => automatically dev/staging site is updated/deployed so you can confirm your changes there too.
* you can delete the remote branch gad-xxx if no more changes
* if it looks ok on staging you can create a new pull-request with base : master, compare: dev-staging and wether you are confident and you merge the pr or you ask Jerome to review the pr. Once the pr is merged by yourself or Jerome the prod site is automatically deployed.
* on local you can : ```git checkout dev-staging```
* ```git pull origin dev-staging```
* ```git branch -d gad-xxx``` to delete the previous branch
* ```git checkout -b gad-new-xxx``` :for the next task
etc...