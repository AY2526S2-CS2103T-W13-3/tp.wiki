# Dealing with Upstream-Fork-Clone

## Relationship
<img width="600" alt="Image" src="https://github.com/user-attachments/assets/0f5a1429-c00a-4786-a049-d780f954e579" />

## Set-up Required
You need to first set up your clone to recognise the organisation repo `https://github.com/AY2526S2-CS2103T-W13-3/tp.git` as an **upstream**. 
```
git remote add upstream https://github.com/AY2526S2-CS2103T-W13-3/tp.git
```

Verify that the `upstream` has been set up correctly
Run:
```
git remote -v
```

You should see:
```
origin  https://github.com/henghengyh/tp.git (fetch)
origin  https://github.com/henghengyh/tp.git (push)
upstream        https://github.com/AY2526S2-CS2103T-W13-3/tp.git (fetch)
upstream        https://github.com/AY2526S2-CS2103T-W13-3/tp.git (push)
```

## Workflow Recommended
### 1. Fetch & merge the latest changes from the upstream's `master` to your clone's `master`:
Run the following commands:
```
git checkout master
git fetch upstream
git merge upstream/master
```

* Explanation: 
  * `git checkout master` points your current `HEAD` to your clone's `master` branch so that master syncs with master. 
  * `fetch` and `merge` basically updates your local `master` (which you have checkout-ed to) with the latest changes in the upstream's `master`.

### 2. Verify that the changes are updated
Compare edits from `https://github.com/AY2526S2-CS2103T-W13-3/tp` and your local clone.
There is a chance you will face a **merge conflict** here, please refer to `<additional wiki-page to be done>` on how to deal with it.

### 3. Proceed with edits, and push to your fork
_This section is omitted as it represents your personal workflow._
But you should (likely) run this at the end:
```
git push origin <feature-xyz>
```

### 4. PR from your fork to the upstream
Remember to tag the relevant **reviewers, assignees, tags, milestones**. We require at least 2 reviewers per PR, for safety issues.

### 5. Repeat steps 1-4
This is because there may be parallel edits, which is what we experienced in _Week 7 tP parallel workflow practice_.