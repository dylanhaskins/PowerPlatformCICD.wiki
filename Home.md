## Getting started with our Power Platform DevOps tool

## Provisioning Steps
>Before you start ensure you have the following set up:
>1. You will also need to have an Azure DevOps organisation to use, if you don't have one, please create one at https://dev.azure.com
>1. You will need a Power Platform tenant, if you don't have one, please create one at https://powerapps.microsoft.com/


### Start
To kick start this process, just run the Provision.ps1 script

`PS C:\dev> .\Provision.ps1`

Which will start the process as below:

![step1](https://user-images.githubusercontent.com/16320095/73050525-0c1ecf00-3ee5-11ea-8f88-6d45dd91e570.png)


### Configure Azure DevOps
The script will first install all the Pre-Requisites (git and Azure CLI) and once this is done you need to add the name of your Azure DevOps instance which will force you to log in.

`Enter the name of your Azure DevOps Organization (https://dev.azure.com/<Name>):  `

![login](https://user-images.githubusercontent.com/16320095/73050540-15a83700-3ee5-11ea-9195-d99a554cff1f.png)

After logging in and the script picks up your details you can select or create a new project. We will create a new one called **demo1**


`Would you like to [C]reate a new Project or [S]elect and existing one (Default [S]): C`

which is followed by:

`Please enter the Name of the Project you wish to Create: demo1   `

### Create new Repo
Our project has been created in the Azure DevOps instance and the next step in the script will set the name of our new repo, which we will call **demorepo**

`Enter the name for the Repository you wish to Create: demorepo` 

The script creates the new repo and clone the latest version of this template

![project](https://user-images.githubusercontent.com/16320095/73050543-1640cd80-3ee5-11ea-95fb-4b59e088a005.png)


![repo](https://user-images.githubusercontent.com/16320095/73050545-1640cd80-3ee5-11ea-8daa-6250f37578f0.png)


### Configure your CDS/Dynamics CE 365 Instance
Now this is where things gets exciting. In the next step we will connect to our CDS/365 instance:

`Press Enter to Connect to your CDS / D365 Tenant or [Q]uit:`

![login-d365](https://user-images.githubusercontent.com/16320095/73050541-15a83700-3ee5-11ea-9e1a-83c684c130e0.png)

Once connected you need to select youe instance:

`Select CRM Organization by index number:`

And now you can select either an existing solution in this instance, or create a new one. We will now create a new one called **Demo1**

`---- Please Select you Development Environment ------ `

![dev-instance](https://user-images.githubusercontent.com/16320095/73050548-16d96400-3ee5-11ea-96f3-cc5214b4f5bc.png)

Then select your staging environment:

`---- Please Select your Deployment Staging (CI/CD) Environment ------`

### Final part of setting up
>*we are working on a feature will have the option to create a new instances for both a dev and the staging environments*

1. The new solution gets created in your dev environment
1. This solution is extracted into your local source and a commit is made to your repo
1. A default build definition gets created

![build](https://user-images.githubusercontent.com/16320095/73050546-1640cd80-3ee5-11ea-9543-30a96a331353.png)

1. A default release definition gets created
1. Library set per environment, Dev and Staging gets created

![library](https://user-images.githubusercontent.com/16320095/73050539-15a83700-3ee5-11ea-9be3-f74889efcb1f.png)

### Work in progress
For more details check out [Dylan Haskins](https://dylanhaskins.com/) where we will be documenting this approach in detail.

1. ALM Fundamentals and Maturity
2. Solution Management, Versions and Source Control
3. Data and Configuration Management
4. Package Deployment
5. Configuring Azure DevOps for Continuous Deployment
6. PowerApps Portal Deployment
7. Azure Companion Apps
8. Solution Checker Integration
9. Automated Testing of Code
10. Automated Testing of UI

And listen to the chat between Eugene, Colin and Nick where they discuss building a set of ALM/DevOps tools for [PowerApps Portals deployments](https://crm.audio/power-apps-portal-alm-with-eugene-van-staden/)

### Tools used
1. [spkl task runner](https://github.com/scottdurow/SparkleXrm/wiki/spkl) - just becasue its the best thing to have in a project 
1. [XrmContext](https://github.com/delegateas/XrmContext) for earlybound -.net classes  
1. [XrmDefinitelyTypes](https://github.com/delegateas/XrmDefinitelyTyped) to generate TypeScript declaration files 
1. [Microsoft.Xrm.DevOps.Data](https://github.com/abvogel/Microsoft.Xrm.DevOps.Data) - generate filtered data compatible with the Configuration Data Migration Tool and perfect to automate your Power Apps Portals deployments
