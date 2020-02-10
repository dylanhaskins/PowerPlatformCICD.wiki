In this article we will showcase a possible approach and tool-set that a Functional Consultant could use to take part in our ALM process and ensure their work is committed to source control and automatically and continuously deployed.

_Note: There are several tools available that could be used, so feel free to use those with which you are most familiar, just ensure you follow the sequence correctly to minimise the potential for errors and conflicts. **No tool-set is foolproof so you should always ensure a robust communication plan is used between all the members of your delivery team**_

We will cover the following day-to-day activities that a Functional Consultant might perform :

*   Connect your workstation to the Git source control repository created in [Part 2 : Our ALM Framework and Provisioning Tool](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/)
*   Customise a PowerApp / Dynamics 365 solution
*   Set up configuration data for Export
*   Export your Solution and configuration data
*   Commit your changes to source control
*   Sync your changes AND
*   Watch the automated build and deploy !!

**Connect your workstation to the Git source control repo**

The tool we are recommending for use to manage source control for Functional Consultants is [GitHub Desktop](https://desktop.github.com/), this is a free, simple and easy to use tool that makes it easy to perform commit and sync tasks with your source control repository.

Some other tools you could use (but we won’t cover them here) are [Visual Studio Code](https://code.visualstudio.com/), [Git GUI for Windows](https://gitforwindows.org/) or the [Git command line](https://git-scm.com/docs)

Once you have downloaded and installed [GitHub Desktop](https://desktop.github.com/), you can launch it from your Desktop or Start Menu

Select _File_ -> _Add local repository_ (the repository would have been downloaded when you ran Provision.ps1 in [Part 2 : Our ALM Framework and Provisioning Tool](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/), if you didn’t perform that step you will need to choose _“Clone repository”_)



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-26.png)



Enter the local path for the repository (the default location will be _“c:\Dev\Repos\<name of your repo>”_) and click “Add repository”



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-27.png)



Your GitHub desktop environment should now look like this :



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-28-1024x716.png)



To connect to the Azure DevOps repository for the first time, click _“Publish branch”_

As this is the first time we are connecting to Azure DevOps (via GitHub Desktop) it will ask you for credentials. To get the credentials open your browser and go to the Repos tab (this should have been opened for you at the end of the Provisioning script, to access it again click on Repos in your project at [https://dev.azure.com](https://dev.azure.com))

In the top right hand corner of the Repos page click on _“Clone”_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-30.png)



From the Clone window click _“Generate Git Credentials”_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-31.png)



This will provide you with a username and a _one-time password_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-32.png)



Copy and paste the Username and the Password into GitHub Desktop and click _“Save and retry”_

Everything should now be in sync and ready to go



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-33-1024x66.png)



Now let’s go and build some PowerApps

**Customise a PowerApp / Dynamics 365 solution**

Navigate to [https://make.powerapps.com](https://make.powerapps.com), login and ensure you have your **Development** environment selected.



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-34.png)



Select_Solutions_ from the Left hand navigation and open the Solution you selected or created during provisioning, in our case _Power Platform DevOps_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-35-1024x326.png)



We currently don’t have anything in our Solution



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-36-1024x308.png)



So let’s add an Entity called _“Entity A”_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-37.png)



We’ll also add a new field called _“Field A”_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-38.png)



and put it in the Information Main Form



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-39.png)



Make sure to **Save** and **Publish**



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-40.png)



Let’s create a new _Model-driven app_ so that we can access our new entity



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-41.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-42-1024x338.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-43-1024x160.png)



We’ll need to Configure the _Site Map_

![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-44.png)

And add Entity A to it (don’t forget to **Save** and **Publish**) the Site Map



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-45-1024x223.png)



Then **Save, Validate, Publish** and **Play** the new App



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-46.png)



**Set up configuration data for Export**

![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-47.png)

Let’s create a couple of records in _Entity A_ that we can use as **configuration data**



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-48.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-49.png)



The configuration data component of our ALM requires a [FetchXML](https://docs.microsoft.com/en-us/powerapps/developer/common-data-service/use-fetchxml-construct-query) query which we can create by using Advanced Find. Open Advanced Find by clicking the Funnel in the top-right



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-50.png)



This should open the Advanced Find for _Entity A_ showing the Advanced Find for Active records (_Status Equals Active)_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-51.png)



Let’s make sure to add in our new field by clicking _Edit Columns_ then _Add Columns_ and selecting _Field A_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-52.png)



You can preview the **Results** if you would like or otherwise just click _Download Fetch XML_

![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-53.png)

Now we can go back to GitHub Desktop and “_View the files of your repository in Explorer”_ by clicking _Show in Explorer_ (or open Windows Explorer to _c:\Dev\Repos\<name of your Repo>_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-54.png)



The only folder that a Functional Consultant need to be concerned with is the _\Solutions\Scripts_ folder in your repo and in particular __ConfigMigration.ps1_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-55.png)



Open this file in your favourite Text editor or PowerShell ISE, at the same time open the Fetch XML file, that you downloaded earlier, in your Text Editor. In the Fetch XML file, replace all the double quotes ” with single quotes ‘

From this :



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-56.png)



to this :



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-57.png)



and then copy / paste the Fetch XML into the __ConfigMigration.ps1_ file as follows :



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-58-1024x523.png)



Make sure to remove the **hashes #** from lines 18 and 19 and save the file.

**Export your Solution and configuration data**

Browse to _\Solutions\Scripts\Manual_ in your repo and right-click on _SolutionExport.ps1_ and select _Run with PowerShell_



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-59.png)



This will run the same process described in Part 2, which will :

*   Connect to your Power Platform Development environment
*   Increment your Solution version number
*   Export Unmanaged and Managed versions of your Solution
*   Unpack your Solution for source control
*   Export your configuration data

It will prompt you for your credentials to access your Power Platform Development environment



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-60-1024x598.png)



**Sync your changes**

Once it is finished you can return to GitHub Desktop, here you will see all the changes including all the Solution components (and _Entity A)_ as well as changes to _Solutions\ReferenceData\data.xml_ (this is our configuration data)



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-69-1024x662.png)



Add a Summary (and optional Description) and click _Commit to **master**_ (this will commit your changes to your local repository)



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-61.png)



Click the _Push origin_ button (either at the top right or in the center window) to sync your changes to Azure DevOps



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-62-1024x243.png)



**Watch the automated build and deploy !!**

You can now return to your browser and go to the Pipelines page in Azure DevOps and you should see your new commit being built and deployed



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-66.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-65.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-67.png)



Once everything has succeeded it means that a managed version of your Solution is now deployed to your Deployment Staging environment, so you can now go there and see your deployed functionality and data.



![](https://dylanhaskins.com/wp-content/uploads/2020/01/image-68.png)


That concludes Part 3, in [Part 4 : Day-to-Day ALM for Developers](https://dylanhaskins.com/power-platform-devops-part-4-day-to-day-alm-for-developers/) we will take a look at how a Developer might use the tools available to deploy Plugins, Web Resources, Customisations and more



