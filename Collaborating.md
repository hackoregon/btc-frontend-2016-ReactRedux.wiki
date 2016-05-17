#### Comms
---

* Trello + Slack via invites
* [Waffle.io](https://waffle.io/hackoregon/btc-frontend-2016-ReactRedux) - issue tracker and frontend work

#### Workflow
---
As of 4/19/16 we're switching our default branch on Github to `dev`. We are using a simplified version of Gitflow Workflow. Your pull requests should come into the `dev` branch which will serve as a staging environment for releases. When a release is ready we'll be merging into master.


###### Git cheatsheet for workflow:

1. `$ git clone [repo]` or `$ git pull origin dev` - always pull before you start working
2. `$ git checkout -b [issue#]-[feature name or bug] dev` - will create a branch based off the working dev branch
3. `$ git status` - track often since we're working on same remote
4. `$ git add [file]` or `$ git add .` for all
5. `$ git commit -m [description of what you did]` - if you add closes
6. `$ git push -u origin [issue#]-feature` - will also move the card in on waffle to in progress
7.  Submit a new pull request via GitHub - *_tip: use hub cli - read more below_*
8.  `$ git branch -d [issue#]-feature` - Once your feature is merged you can delete your branch like so 

##### Waffle tips
>Just put the issue number at the beginning of the branch name with a '-' or '_' behind it or anywhere else in the branch name with a '#' in front of it.

Here are some example branch names:
```
123-fix-bug
bug-fix#123
bug-fix-username/repo#123  (issue in another repo)
```

##### Github/Terminal tips
> I recommend installing [Github's command line interface](https://hub.github.com/) to make your lives' easier.

`$ hub browse` - will open up your browser to the Github page for that repo at which point you just click submit pull request and let us merge it once we've reviewed the code.