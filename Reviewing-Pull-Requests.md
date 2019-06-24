1. Create a branch that points to the state of the pull request
  git checkout nameofbranchtocopy
  git checkout -b newcopyofbranch

2. Merge master into this branch (keep in mind this is local)
  git merge master 

3. Review this new branch...
  in unity you would open this and make sure everything works properly
  the requested feature should come with instructions.

4. Once everything is approved. 
you now have a successful merge of master and the pull request as newcopyofbranch

5. Checkout master
    merge newcopyofbranch into this branch


![Alt Text](docs/images/pullrequest.gif)

![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)





