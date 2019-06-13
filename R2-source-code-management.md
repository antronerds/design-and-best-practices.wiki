This page describes the development model used by the development team at R2 using git as our version control system. This includes our branching strategy and release management. We use git and GitHub to help us manage development. It is based on [this wiki](http://wiki.wormbase.org/index.php/Development_workflow_-_webdev)

## Overview Diagram

![R2 git workflow](https://github.com/jankoster/playground/blob/develop/images/R2-SCM-Design.png)

## Developing

Whenever you begin work on a new issue you should create a new branch for it. Any new features should branch off <code>development</code>. Once the feature is ready for testing, you can submit a pull request to <code>development</code> for code review. 

Now you can make your changes and commit some code. Make sure to document these properly.
Keep your commit message as descriptive as possible, reference any issues affected by the issue number (#YYY):
This is a summary of my commit.
* here is a breakdown of the different changes
* mention github users (@tharris) when appropriate
* related to #529
* #945

When you're ready, you can push your branch to GitHub

Continue making changes until your code is ready for a code review. 
When your code is ready, go to GitHub and create a Pull Request.

Wait for another member of the web development team to review your pull request. If more changes are requested, you can push more commits to the same branch and it will be added to the pull request. After at least one reviewer has approved your PR you can merge the branche.
Once your pull request is merged, delete your issue branch

Go to the original github issue:
* Add the '''In review''' label to your issue
* Comment on the issue to notify all involved that it is ready for testing. Add links for testing for the ease of testers.

Before you send a Pull Request, please make sure you have completed the following:

* Written tests (API tests or REST tests) demonstrating the new feature or the problem in the issue. 
* Fixed the problem (ie pass the tests)
* Code style meeting the R2 coding standards (indentation, comments, no debug statements)

To help your reviewer understand your code, please try to include the following in the Pull Request description

* A link to the issue being addressed
* Short summary of the problem
* Some links to use for testing
* Any other information that may be needed to testing (ie wormbase_local.conf changes, extra files needed, etc)

## Code Review

All changes must go through a code review before being merged to the development branch. At R2, this is done using Pull Requests. All members of the development team are expected to keep an eye on the open Pull Requests and reviewing the ones they are assigned.

* Test out the pull request (check out the branch)
* Take a quick look at the code (are there comments? anything obvious missing)
* Run the tests written for this issue
* If all is right approve
* Leave a comment on the PR if you notice anything that needs to be fixed
** If there are conflicts, ask the owner of the PR to help resolve them.

## Testing
All issues need to be tested and closed by at least one person who is not the developer who made the change. 

## Branch Strategy
We use branches to help with our release management, testing strategy, and helping with parallel development among the team.

### Main branches
Inside the <code>R2</code> repository, there are three main branches: <code>development</code>, <code>staging</code> and <code>master</code>.

* <code>master</code>: current, stable code, in production. All new changes brought into master have been tested on the staging server at hgserver2. In the future this will be a load balanced set of servers.

* <code>staging</code>: This code gets pushed to hgserver2 after having been tested on development. This is our in house server that is used by our group and also serves as a staging ground for new features.

* <code>development</code>: All changes get pushed to the <code>development</code> branch after code review.

### Feature branches
Any new features should branch off <code>development</code>. 

### Hotfixes
If a major bugfix is needed in production, create a hotfix branch from master. When finished, the branch needs to be merged (via PR/code review) back into <code>master</code> and <code>development</code>

#### Closing the fix
To close the fix, send a Pull Request to both the <code>master</code> and <code>development</code> for code review.

### Release Management
When production is ready to updated for release WSXXX:

1. Create a new pull request from development to staging. 
1. Review all changes going into new release. Merge in the pull request. 
1. Create a new pull request from staging to master. 
1. Review all changes going into new release. Merge in the pull request. 
1. Tag master branch with appropriate release name.

## Deployment
We use Jenkins for our deployment strategy. Currently this runs on hgserver2-test and has to be started manually.
There are five separate jobs concerning the three branches 
1. **Development** 
   * _r2_pull_development_: pulls the current version from the development branch after each commit to the test website directories. These are under git control. This is available at https://hgserver2-test/development/cgi-bin/main.cgi It uses the test-r2 databases.  
1. **Staging**
   * _r2_pull_staging_: pulls the current version from the staging branch after each commit to the staging dirs and runs on https://hgserver2-test/staging/cgi-bin/main.cgi Uses the test-r2 databases
   * _r2_ssh_copy_staging_: after manual start copies the files in the staging directory to the web dirs on hgserver2 
1. **Master**
   * _r2_pull_master_: pulls the current version from the master branch after each commit to the acceptance dirs and runs on https://hgserver2-test/production/cgi-bin/main.cgi Uses the r2 databases on hgserver2_test
   * _r2_ssh_copy_master_: after manual start copies the files in the prod directory to the web dirs on hgserver1 

### Setting up Jenkins
* Create credentials for use with git: https://jenkins.io/doc/book/using/using-credentials/
* Create a free style project with name r2_pull_development
  * Discard old builds, keep last 5 has been chosen
  * Under tab general, click advanced and change the workspace directory to /data/websites/ux-p-hg-2/development/
  * Tick github project property and paste url
  * Under Source Code Management tab tick the Git radio button and add repo; give credentials as created above and specify the branch to */develop
 
### Configuring Apache
* Add directories and their ScriptAliases to httpd.conf; so in <IfModule alias_module> add

```
    ScriptAlias /dev-cgi-bin/ "/data/websites/ux-p-hg-2/development/cgi-bin/"
    ScriptAlias /stag-cgi-bin/ "/data/websites/ux-p-hg-2/staging/cgi-bin/"
    ScriptAlias /prod-cgi-bin/ "/data/websites/ux-p-hg-2/production/cgi-bin/"
```
and add the dirs also

```
<Directory "/data/websites/ux-p-hg-2/development/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>
<Directory "/data/websites/ux-p-hg-2/staging/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>
<Directory "/data/websites/ux-p-hg-2/production/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>
```


And add the aliases to the conf
```
Alias /dev-r2 "/data/websites/ux-p-hg-2/development/html/"
Alias /stag-r2 "/data/websites/ux-p-hg-2/staging/html/"
Alias /prod-r2 "/data/websites/ux-p-hg-2/production/html/"

<Directory "/data/websites/ux-p-hg-2/development/html/">
  Options Indexes FollowSymLinks MultiViews
  AllowOverride all
  <ifDefine APACHE24>
     Require local
  </ifDefine>
  <ifDefine !APACHE24>
     Order Deny,Allow
     Deny from all
     Allow from localhost ::1 127.0.0.1
 </ifDefine>
</Directory>
<Directory "d:/wamp64/apps/stag-r2/">
  Options Indexes FollowSymLinks MultiViews
  AllowOverride all
  <ifDefine APACHE24>
     Require local
  </ifDefine>
  <ifDefine !APACHE24>
     Order Deny,Allow
     Deny from all
     Allow from localhost ::1 127.0.0.1
 </ifDefine>
</Directory>
<Directory "d:/wamp64/apps/dev-r2/">
  Options Indexes FollowSymLinks MultiViews
  AllowOverride all
  <ifDefine APACHE24>
     Require local
  </ifDefine>
  <ifDefine !APACHE24>
     Order Deny,Allow
     Deny from all
     Allow from localhost ::1 127.0.0.1
 </ifDefine>
</Directory>
```

Still to do
* Setup as a service on hgserver2-test
* Allow for updates of jenkins
* Configure apache to allow for multiple cgi-bins
* Setup ssh connection to hgserver1, 2 and 3
* Copy over all data tables to test_r2 and r2
* Check proper names of servers in r2_core


