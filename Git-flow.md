# BASIC GIT FLOW USAGE

Create a feature branch from `dev` branch 

`git checkout -b myFeature dev`


When working commit often to your branch 

`git commit -am "Your message"`


When you are done with feature **Merge your changes** into `dev`

`git checkout dev`

`git pull dev` (resolve conflicts if any)

`git commit -am "Your message"` (if resolved conflicts commit)

`git merge myFeature`

`git push origin dev`


