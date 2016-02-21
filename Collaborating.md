#### Comms
---

Trello + Slack via invites

#### Workflow
---
We'll be using the Feature Branch Workflow for the now but once everyone's comfortable and we have a stable version of the app, we'll be switching to Gitflow Workflow. We can discuss further on Tuesday (2/17/16). 

###### Git cheatsheet for Feature Branch workflow:

1. `$ git clone [repo]` or `$ git pull origin master` - always pull before you start working
2. `$ git checkout -b david-[feature name] master` - will create a branch based off master
3. `$ git status` - track often since we're working on same remote
4. `$ git add [file]` or `$ git add .` for all
5. `$ git commit -m [description of what you did]`
6. `$ git push -u origin david-feature`
7.  Submit a new pull request via GitHub - *_tip: use hub cli - read more below_*
8.  `$ git branch -d david-feature` - Once your feature is merged you can delete your branch like so 

> I recommend installing [Github's command line interface](https://hub.github.com/) to make your lives' easier.

`$ hub browse` - will open up your browser to the Github page for that repo at which point you just click submit pull request and let us merge it once we've reviewed the code