>  **Warning** -   _Prod Jobs has no relation with the tag versions. Which means Prod Job deploys the current QA site to the prod. So what you see on QA site will be deployed to Prod. So in case if you want to roll back you should first fix QA with correct version and then run Prod Job. Prod tag is just a trigger.prod versioning is done to refer which dev tag was deployed on prod._


>  **Warning** -   _Before triggering prod task make sure site is perfect on QA. What you see on QA is what it will deploy on Prod._