#### Comms
---

Trello + Slack via invites

#### Workflow
---
As of 4/19/16 we're switching our default branch on Github to `dev`. We are using a simplified version of Gitflow Workflow. Your pull requests should come into the `dev` branch which will serve as a staging environment for releases. When a release is ready we'll be merging into master.

###### Git cheatsheet for workflow:

1. `$ git clone [repo]` or `$ git pull origin dev` - always pull before you start working
2. `$ git checkout -b david-[feature name] dev` - will create a branch based off master
3. `$ git status` - track often since we're working on same remote
4. `$ git add [file]` or `$ git add .` for all
5. `$ git commit -m [description of what you did]`
6. `$ git push -u origin david-feature`
7.  Submit a new pull request via GitHub - *_tip: use hub cli - read more below_*
8.  `$ git branch -d david-feature` - Once your feature is merged you can delete your branch like so 

> I recommend installing [Github's command line interface](https://hub.github.com/) to make your lives' easier.

`$ hub browse` - will open up your browser to the Github page for that repo at which point you just click submit pull request and let us merge it once we've reviewed the code.