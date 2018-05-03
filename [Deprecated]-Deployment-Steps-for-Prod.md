Link for - [Steps to Deploy on QA](https://github.com/project-sunbird/project-sunbird.github.io/wiki/Deployment-Steps-for-Dev-QA)

>  **Warning** -   _Prod Jobs has no relation with the tag versions. Which means Prod Job deploys the current QA site to the prod. So what you see on QA site will be deployed to Prod. So in case if you want to roll back you should first fix QA with correct version and then run Prod Job. Prod tag is just a trigger.prod versioning is done to refer which dev tag was deployed on prod._

>  **Warning** -   _Before triggering prod task make sure site is perfect on QA. What you see on QA is what it will deploy on Prod._

1) Go to Repo <a href="https://github.com/project-sunbird/project-sunbird.github.io/releases" target="_blank">Releases Section </a>
2) **Check the old  releases & tags** created to get the idea of previous created.
3) Click on **"Draft a new release"**.
4) Add a Tag version with prefix **"prod."** like - prod.x.y.z (tag no. i.e. x.y.z is just for refering which dev tag has been deployed to production)
5) Please keep **Target branch - "dev"**
6) **Add Release Title & Description** for let others know what was added / updated in this release. This will also help in roll back situations.
7) Do not Check the checkbox - "This is a pre-release"
8) Click "Publish release" button. Once this button is clicked, the prod Build Job will get triggered and the updated site will be deployed to <a href="http://www.sunbird.org/" target="_blank">Prod Site</a> after 2-3 mins.
9) Post Prod Build Job is completed, An status update notification will be sent on Slack Channel & via email to the Project members of CircleCI.
