
In this article we will showcase a possible approach and tool-set that a Developer could use to take part in our ALM process and ensure their work is committed to source control and automatically and continuously deployed.

_**Note:** **No tool-set is foolproof so you should always ensure a robust communication plan is used between all the members of your delivery team**_

We will cover the following day-to-day activities that a Developer might perform :

*   Open the source controlled Project created in [Part 2 : Our ALM Framework and Provisioning Tool](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/(opens in a new tab)) in Visual Studio
*   Create and Deploy a Plugin
*   Create and Deploy a WebResource
*   Export your Solution and configuration data
*   Commit your changes to source control
*   Sync your changes AND
*   Watch the automated build and deploy !!

**Open the source controlled Project in Visual Studio**

Continuing on from the work we did in [Part 2](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/(opens in a new tab)) and [Part 3](https://dylanhaskins.com/power-platform-devops-part-3-day-to-day-alm-for-consultants/) we can now take a look at how a Developer can add to our existing Power Platform Solution.

Start off by opening Visual studio and click on _“Open a project or solution”_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image.png)



Browse to C:\Dev\Repos\PowerPlatformRepo (this is the Git repo we created in [Part 2](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/(opens in a new tab))) and open _PowerPlatformRepo.sln_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-1.png)



This will open our Solution, it has a project structure that looks like this :



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-2.png)



The first time you open a new Solution, we would recommend changing the Build mode to _Release_ and building the Solution (The rationale for changing to _Release_ will be explained later in this Article)



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-3.png)



Right click on the _Solution ‘PowerPlatformRepo’_ and select Build Solution



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-4.png)



This will ensure a complete and successful build of all the projects as well as perform the initial NuGet Package restore to download an install all the dependent libraries that are used.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-5.png)



You can now switch the Build mode back to _Debug_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-6.png)



To understand the rationale behind this Build mode switch, let’s take a high-level look at the _Solutions_ project. We will take a deeper dive in Part 5 : Deconstructing the Framework : Solutions Project



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-7.png)



The _Solutions_ project contains all the Tools and Scripts that we use to make this ALM toolkit work, one of which is a PowerShell script called _SolutionExport.ps1_, this is the same Script that ran during the provisioning in [Part 2](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/) and similarly a manual version of the script was used in [Part 3](https://dylanhaskins.com/power-platform-devops-part-3-day-to-day-alm-for-consultants/)

The _Solutions_ project also has a Post-build event that automatically runs this script every time the project is built in _Debug_ mode, so if you want to avoid running the script temporarily, you simply change your Build mode to _Release_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-8.png)



**Create and Deploy a Plugin**

The _Plugins_ project is the place where you go to create all your Plugin code. There is a sample Plugin there already which runs against the _systemuser_ entity and sets the _EmployeeeId_ field of the user to the first part of their email address. Feel free to use this sample as reference or to delete it from your Project.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-9.png)



For the purposes of this article we will do the following to illustrate Plugin development : (_Note: this is a continuation of the Consultant work performed in [Part 3](https://dylanhaskins.com/power-platform-devops-part-3-day-to-day-alm-for-consultants/), so that will be a pre-requisite)_

*   Add a new field called _Field B_ to our previously created entity _Entity_ _A_
*   Update our Solution to get the latest changes from the Power Platform and Generate Early bound types
*   Create a Plugin on _Entity A_ that sets _Field A’s_ value based on the selection in _Field B_
*   Publish and Deploy our Plugin

To get started let’s make our way over to [https://make.powerapps.com](https://make.powerapps.com) and open up our _Power Platform DevOps_ Solution



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-10-1024x400.png)



Navigate to _Entity A_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-11-1024x258.png)



Let’s add a new field called _Field B_ and set it’s Type to _OptionSet_ and add Items named _Description 1_ and _Description 2_ and click _Done_ and then _Save Entity_

![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-23-1024x373.png)



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-24.png)



Add the Field to the Form and _Save and Publish_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-13-1024x186.png)



Back in Visual Studio let’s right click on the _Solutions_ project and Build it (remember to make sure that the Build mode is set to _Debug_)



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-14.png)



This will run the _SolutionExport.ps1_ PowerShell script as mentioned earlier. As the outputs of the PowerShell script won’t appear in the Build Output window until it is all finished, we have made use of a PowerShell add-in called [BurntToast](https://github.com/Windos/BurntToast) to provide Windows Toast notifications letting you know what is happening.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-15.png)



Shortly after starting the build, you will be prompted for Credentials, these are the Credentials for your **Development** Power Platform / Dynamics 365 Environment (The Environment URL was specified during Provisioning in [Part 2](https://dylanhaskins.com/power-platform-devops-part-2-alm-framework-and-provisioning-tool/)).



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-17-1024x594.png)



Building the _Solutions_ project will do the following things :

*   Install all the Solution Management Tools we use.
*   Get Credentials for your Development Environment
*   Export any Configuration Data (The process for setting this up was covered in [Part 3](https://dylanhaskins.com/power-platform-devops-part-3-day-to-day-alm-for-consultants/))
*   Generate Early Bound types using [XrmContext](https://github.com/delegateas/XrmContext)
*   Generate TypeScript definition files for your WebResources using [XrmDefinitelyTyped](https://github.com/delegateas/XrmDefinitelyTyped/wiki)
*   Update your Power Platform Solution version number and Export and Unpack it



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-18.png)



The Early Bound types that are generated are stored in the _Entities_ shared project. Navigate to _Entities_ and click on the _Context_ folder and then select the “_Show All Files”_ icon in the _Solution Explorer_ window.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-19.png)



Here you will see the newly generated file for our custom entity _Entity (ppdo_EntityA.cs)_, right click on it and select _“Include in Project”_ (You’ll need to do this for any new entities you create that you wish to write code for)



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-21.png)



Next we’ll go to the _Plugins_ project and add a Folder called _Entity A_ and a new Class called _EntityAPlugin.cs_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-22-1024x617.png)



We have provided an Abstract Class in the _Common_ shared project called _BasePlugin_ which provides you easy access to all the Plugin context objects, you can update your Class to Implement it by changing your code to the following :

    using Common;
    using System;

    namespace Plugins.EntityA
    {
        public class EntiyAPlugin : BasePlugin
        {
            protected override void Execute(LocalPluginContext localcontext)
            {
                throw new NotImplementedException();
            }
        }
    }

We will then update the code to set _Field A_ to the text of the option we specify in _Field B_

    using Common;
    using Entities;
    using Microsoft.Xrm.Sdk;
    using System;

    namespace Plugins.EntityA
    {

        public class EntiyAPlugin : BasePlugin
        {
            protected override void Execute(LocalPluginContext localcontext)
            {
                ppdo_EntityA target = localcontext.PluginExecutionContext.GetTarget<ppdo_EntityA>();

                if (target == null)
                {
                    localcontext.Trace("Target was null or not of type 'ppdo_EntityA'.");
                    throw new InvalidPluginExecutionException("Target was null or not of type 'ppdo_EntityA'.");
                }

                target.ppdo_FieldA = target.ppdo_FieldB != null ? target.ppdo_FieldB.GetValueOrDefault().ToString() : "Field B does not have a Value";

            }
        }
    }

To deploy our Plugins we use a tool called [Spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl) task runner from [Scott Durow](https://www.linkedin.com/in/scottdurow/), the same MVP who brought us [Ribbon Workbench](http://develop1.net/public/page/ribbon-workbench). To get our plugin ready to deploy we just need to decorate it as follows (_Note: Make sure to always generate a new Id for each Registration)_ :

        [CrmPluginRegistration("Create",
        ppdo_EntityA.EntityLogicalName, StageEnum.PreOperation, ExecutionModeEnum.Synchronous,
        "", "Set Field A based on Field B", 1,
        IsolationModeEnum.Sandbox
        , Description = "Set Field A based on Field B"
        , Id = "20AB0BA3-3F6E-4139-882A-273AC53ADC08"
        )]
        public class EntiyAPlugin : BasePlugin
        {...

and then run _deploy-plugins.bat_ under the _Spkl_ folder from our _Solutions_ project.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-25.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-26.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-27.png)



We can then test our plugin by creating some records in our Power App.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-28.png)





![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-29.png)



**Create and Deploy a WebResource**

Next let’s add a WebResource to our form it will add a Form notification to our form based on our selection in _Field B_

The WebResources project uses [TypeScript](https://www.typescriptlang.org/) and TypeScript definitions generated using [XrmDefinitelyType](https://github.com/delegateas/XrmDefinitelyTyped/wiki). We will go into more detail in Part 8

Let’s create a new TypeScript file under _src/ts/forms_ in the _WebResources_ project, called _EntityA.ts_



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-30-1024x506.png)



The content of the file should be as follows :

    namespace Demo.ppdo_EntityA {
        var Form: Form.ppdo_entitya.Main.Information;

        export function onLoad(executionContext: Xrm.ExecutionContext<any>) {
            Form = <Form.ppdo_entitya.Main.Information>executionContext.getFormContext();

            let message = "You have selected - " + Form.getAttribute("ppdo_fieldb").getText();
            Form.ui.setFormNotification(message, "INFO", "NotificationID-1");
        }
    }

We can now build the WebResources project which will generate the JavaScript output file that we need for use on our Form.

We now need to tell Spkl that we have a new WebResource to be deployed, we do this by editing the _spkl.json_ file in the _Solutions_ project and modify the _webresources_ section as follows :



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-31.png)



We can then deploy our WebResource by running _deploy-webresources.bat_ from our _Solutions_ project



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-32.png)



We then need to add the WebResource to our form and execute the _onLoad_ function. Navigate to our form at [https://make.powerapps.com](https://make.powerapps.com), we will need to switch to the _Classic_ designer to add the WebResource library.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-33.png)



Click _Form Properties_ and add the Library and _onLoad_ function as follows :



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-34.png)



Save and Publish and then test the functionality by opening a record.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-35.png)



**Export your Solution and configuration data**

We now need to export our changes into Source control, as mentioned earlier all we need to do is build the _Solutions_ project in _Debug_ mode to do this.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-36.png)



**Commit your changes to source control**

We can then go to our _Changes_ window under Team Explorer in Visual Studio and see all the updates



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-37.png)



Fill in a Commit message, **Commit All**and then **Sync** your changes up to your Azure DevOps Git repo.



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-38.png)



Watch your code Build and Deploy to your Deployment Staging environment (or don’t watch, it is a beautiful, automated process 😀)



![](https://dylanhaskins.com/wp-content/uploads/2020/02/image-39-1024x589.png)



That concludes Part 4, in Part 5 : Deconstructing the Framework : Solutions Project we will start our Deep Dive into deconstructing the Framework and look at the components that make up the _Solutions_ project.



