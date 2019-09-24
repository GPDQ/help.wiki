# Prerequisites
Currently, the backend deployments are executed through Beanstalk Application deployment (more AWS documentation here: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html). Therefore following prerequisites are necessary:
- user needs access to GitHub
- user needs to have the full backend code of their application cloned locally
- user needs AWS access to the GPDQ account

# Deployment process
## Deployment to staging
After a code change, firstly it should be deployed to staging. After it is tested on staging, it can be promoted to production environment. 
Not even a smallest upgrade should be deployed directly to production as it can be disruptive in unpredictable ways

## Deployment to production