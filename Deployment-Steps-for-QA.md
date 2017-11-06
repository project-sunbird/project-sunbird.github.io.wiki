Once the documentation task is completed , so as to review the changes on QA site, Following steps will be required -

1) Go to Repo <a href="https://github.com/project-sunbird/project-sunbird.github.io/releases" target="_blank">Releases Section </a>
2) **Check the old dev releases & tags** created to get the idea of previous created.
3) Click on **"Draft a new release"**.
4) Add a Tag version with prefix **"dev."** like - dev.x.y.z (Note - x, y and z are numbers and represents Major, Minor and Patch Release. Please Refer - <a href="http://semver.org" target="_blank">Semantic Versioning</a> )
5) Please keep **Target branch - "dev"**
6) **Add Release Title & Description** for letting others know what was added / updated in this release.This will also help in roll back situations.
7) Check the checkbox - "This is a pre-release"
8) Click "Publish release" button. Once this button is clicked, the QA Build Job will get triggered and the updated site will be deployed to <a href="http://sunbird-docs-qa.s3-website.ap-south-1.amazonaws.com/" target="_blank">QA Site</a> after 2-3 mins.
9) Post QA Build Job is completed, An status update notification will be sent on Slack Channel & via email to the Project members of CircleCI.

Once the site changes seems okay - you may proceed to <a href ="https://github.com/project-sunbird/project-sunbird.github.io/wiki/Deployment-Steps-for-Prod">Prod Deployment Section </a>