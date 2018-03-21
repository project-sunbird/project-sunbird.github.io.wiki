## Use Cases 
Following are the expectations  -

* ### Contributor - 
  * contribute in Documentation.
* ### Docs Team - 
  * contribute in docs & marketing landing pages
  * Do build promotions 
  * PR reviews

## Repositories
The Current Docs site building repo will be divided into 2 repos
### Docs Repo 
This contains docs content source code ( .md files) Eg - https://github.com/dev-sunbird/docs . This repo will have multiple branches where each branch will represent a product version. Master branch is the default branch and represent the upcoming / draft version. To release a version one will have to create a version branch from the master branch.
Each branch will contain a version.yaml file which will store the information like - 
* Landing Pages Sections / blocks - Section / blocks title , image src, URL
* Sidebar data
* Link to version.yaml file - https://github.com/dev-sunbird/docs/blob/master/version.yaml

### Site Repo 
contains site building code (Jekyll and Marketing Landing Pages)  Eg - https://github.com/dev-sunbird/dev-sunbird.github.io . Along with Jekyll Code this will contain -
* Branches.yaml  - This yaml file works like a controlling unit of versions. This stores information such as - 
  * what all branches / version are to be included in the build
  * Which version is the latest version, published and are allowed to index in search engines.
  * Link to branch.yaml file - https://github.com/dev-sunbird/dev-sunbird.github.io/blob/dev/_data/branches.yaml
* Some shell scripts - to make docs repo code ready for Jekyll builds based on information provided in branches.yaml file. Basically fetching those version branches and placing them at right place to make Jekyll builds feasible.

## Processes 

Processes are same as the current prod has
### Edit a page 
1. Contributor Clicks on edit page link
1. does modifications on github
1. sends pr
1. modified pages urls  is added in pr comments
1. Reviewer and contributor can reviews the output of pr 
1. Reviewer does necessary changes if any issues found or changes requested by reviewer
1. Pr is merged by reviewer
1. builds are promoted by docs team
### Add a page
1. Contributor requests for new page by adding issue on github
1. Docs team creates a new md file at appropriate place and share link to contributor
1. Contributor contributes content
1. Sends pr
1. added pages urls is added in pr comments
1. Reviewer and contributor can reviews the output of pr 
1. Reviewer does necessary changes if any issues found or changes requested by reviewer
1. Pr is merged by reviewer
1. Reviewer or docs team adds link in sidebar if required
1. Builds are promoted by docs team
### Version Creation and Publishing
1. Docs team works on master branch for upcoming versions. Necessary information is updated in md files and version.yaml file
1. Once the version is ready, a new branch is created from the master branch.
1. Version specific details are added in branches.yaml file of site repo
1. Review site is generated . Site is reviewed
1. Builds are promoted after reviewing

### Build Promotions
1. Docs team creates a tag with prefix “releases-” on site repo
1. Release site is created
1. Release site is reviewed 
1. If release site is good to go on prod then, the CircleCI workflow is approved to deploy on prod
1. Artifacts from release site is promoted to the prod
1. If release site was not good to go prod then necessary changes are done in docs or site repo until the release is good to go.

## CI / CD

### Triggers
This is same as current prod 

**Docs Repo**
* PR raised - For each pr raised a pr preview site will be created Eg -  pr-19.sunbird.org
* PR merged - If PR is merged it will trigger the review build of site repo and deploy to dev instance dev.sunbird.org

**Site Repo**
* Commits - it will trigger the review build and deploy to dev.sunbird.org
* Release tag - this will create a site Eg - release-1.2.0.sunbird.org for each releases

### Build & Deploy Steps 
* Fetch site repo code 
* Run script to fetch docs repo code based on info provided in branches.yaml
* Process fetched docs repo code to make them feasible for Jekyll builds
* Build Site
* Deploy - This will move the build site to the dev server in their respective folders. like
  * For PR the folder will be pr-<pr-id> Eg : pr-21 
  * For release the folder will be release tag Eg:  release-1.2.5
  * Dev folder will keep updated from the review trigger of site repo.

## Development Server 
Nginx of development server needs to be configured such that each subdomain request should be served from their respective folders. So subdomain request should be handled such that it looks for the folder if available with the subdomain name in var/www/ directory. If available then point the the directory else redirect to the dev.sunbird.org . Eg - 

* pr-19.sunbird.org should point to var/www/pr-19 folder
* pr-20.sunbird.org should point to var/www/pr-20 folder
* release-1.4.5.sunbird.org should point to the var/www/release-1.4.5 folder


