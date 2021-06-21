### Steps in making a new release

  1. Start a PR from _develop_ to _master_ with following messages

     - List PRs from the previous release until now in a descending order (latest PR first)
     - Specify the PR type (Features, Fixes, Style, or mixes) and associate with corresponding issue
     - Briefly describe the changes with enough detial informaiton

  2. Merge _develop_ into _master_ by accepting all changes using following commands:

     ​	_git checkout master_  
     ​	_git pull_  
     ​	_git merge -Xtheirs develop -m "Human 1.7"_ (replace 1.7 with the version that should be made)  
     ​	_git push_  

  3. Create new release after merging

     - Go to `Human-GEM` folder and change to *master* branch
     - Run `increaseHumanGEMVersion` function with agreed type (major, minor or patch)
     - Before running, better sync Cobra and Raven to the latest version
     - Modify the numbers of rxns, mets and genes in README.md
     - Commit the changes with message “chore: new version”
     - Usually eight files are updated in this commit: 5 model files + `dependencies.txt`, `README.md`, `version.txt`  
