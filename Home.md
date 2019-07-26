<a name="top_page"></a>
# Bulkdozer


- [Product Overview](#product_overview) <br/>
- [How-to Guides](#documentation) <br/>
- [Quickstart](#quickstart) <br/>
- [Terms and Conditions](#terms_and_conditions) <br/>
- [FAQ](#//TODO::) <br/>
- [Support](#support) <br/>

<a name="product_overview"></a>
## Product Overview

Bulkdozer helps drive Marketer, Agency and Partner Ad Ops trafficking 
efficiency by automating bulk actions normally made within Campaign 
Manager (CM). It provides a customized Google Sheet to load and visualize
 CM data and allows the user to make changes to placements, ads, landing 
 pages, etc. with speed and efficiency.

Fewer manual steps lead to fewer errors increasing campaign quality and 
the visualization that Bulkdozer provides is valuable to validate and 
audit campaigns. Furthermore, Bulkdozer's users can respond faster to 
insights from dashboards and other tracking platforms they own.

This is an open source tool that should be deployed directly to Google 
Cloud platform projects.



[Back to top](#top_page)

<a name="documentation"></a>
## How-to Guides

>
> [Changing Existing Campaigns](tutorials/Bulkdozer/Changing_Existing_Campaigns.md)
>
>[Campaign QA and Verification](tutorials/Bulkdozer/Campaign_QA_and_Verification.md)
>
>[Applying Event Tags at the Site Level](tutorials/Bulkdozer/Applying_Event_Tags_Placement_Level.md)
>
>[Bulk Creative Swaps](tutorials/Bulkdozer/Bulk_Creative_Swaps.md)
>
>[Simple Campaign Trafficking - create a campaign from scratch](tutorials/Bulkdozer/Create_simple_campaign_from_scratch.md)
>
>[Back to top](#top_page) <br/>

## Quickstart

In this quickstart, you will use the StarThinker platform to create a 
new recipe, by doing so, you will deploy both the UI and Backend 
components of Bulkdozer.


Bulkdozer has a server component that pushes changes to Campaign Manager 
and a customized Google Sheet, called a “Feed”, that serves as a bulk 
editing UI. The server side component can serve multiple users in the 
same Campaign Manager network. The “Feed” is typically personal, and each 
user should have their own copy.

This quickstart walks you through creating a basic configuration file 
and using that file to create a deployment. To complete this tutorial, 
you must have proficient knowledge of the Campaign Manager.

[Back to top](#top_page)

### Before you begin

Please make sure you have the StarThinker platform up and running on your 
Google Cloud Platform (GCP) and have either the [Enterprise](https://team.git.corp.google.com/cse-dclk/starthinker/+/refs/heads/master/tutorials/deploy_enterprise.md) 
or the [Scientist](https://team.git.corp.google.com/cse-dclk/starthinker/+/refs/heads/master/tutorials/deploy_scientist.md) 
version deployed to enable Bulkdozer to fully work.


#### Add a new recipe to the StarThinker platform:
1. Navigate to [https://bulkdozer-starthinker.appspot.com]() and login 
using your Google account.

>In case the StarThinker platform is hosted under a different local 
domain, browse to the equivalent relative path.

2. Click on the *‘plus’* sign button to the right of the *'Recipes'* title.

![bulkdozer_ui_recipe_plus](Images/bulkdozer_ui_recipe_plus.png)

3. Authorize the application (it is possible that a screen will show 
saying the application isn't verified, click advanced and proceed).


>After authenticating you may need to click the *‘plus’* sign button again.

4. On the Recipe page scroll down and choose the *'gTech'* category from 
the menu on the left. Once the menu has expanded click the *‘Bulkdozer’* button.


![bulkdozer_ui_gtech_menu](Images/bulkdozer_ui_gtech_menu.png)
<br/>
![bulkdozer_ui_expanded_menu](Images/bulkdozer_ui_expanded_menu.png)

5. At this stage the page displays three sections **Recipe, Schedule,** 
and **Bulkdozer**. Fill in the following details:

   
   **Recipe section:** <br/>
    <u>Name field</u> - Enter a recipe name. We suggest you use the name 
    of the CM account for which you are setting up Bulkdozer.<br/><br/>
    <u>Project field</u> - Use empty default value 
      
       ![bulkdozer_ui_recipe_name](tutorials/Bulkdozer/Images/bulkdozer_ui_recipe_name.png)
       
   **Schedule section**<br/>
    <u>Timezone field</u> - Select your timezone to reflect timing on the CM.<br/>
    <u>Week field</u> - This field is for schedule a job and is not 
    applicable for Bulkdozer in this version. Use empty default value.<br/>
    <u>Hour field</u> - This field is for schedule a job and is not 
    applicable for Bulkdozer in this version. Use empty default value<br/>
      
       ![bulkdozer_ui_recipe_schedule](tutorials/Bulkdozer/Images/bulkdozer_ui_recipe_schedule.png)
       
    **Bulkdozer section:** By following the steps in this section of the 
    webpage, you will create the “Feed” for the current Bulkdozer instance 
    that we are deploying. Once the steps are complete, you will have the 
    information needed to fill the form.

    <u>Account id field</u>- Campaign Manager Network ID <br/>
    <u>Sheet url field</u> - “Feed” Sheet URL

      
       ![bulkdozer_ui_recipe_accountId.png](tutorials/Bulkdozer/Images/bulkdozer_ui_recipe_accountId.png)
- Save Configuration. Click the 'Save' button. These settings are saved 
in the UI database.   
**Note**: Making changes to this form will not override existing copy, 
but creates a new set of deployment instructions.    


-  Running recipe: To push changes from Bulkdozer's “Feed” to Campaign 
Manager you will need to run the recipe. Click the 'Run' button which is 
located on top of the recipe page.


![buulkdozer_ui_recipe_run](Images/buulkdozer_ui_recipe_run.png)


2) Sanity check:

At this phase you should own a customized Google sheet representing the
Feed and a Bulkdozer instance deployed. This step will help you to
determine whether all components are accessible and that the tool has
successfully deployed.

//should we automate this? create a test connectivity like SQL client does

[Back to top](#top_page)

<a name="terms_and_conditions"></a>
## Terms and Conditions

By using Bulkdozer the user agrees with the [Terms & Conditions](tutorials/Bulkdozer/Terms_and_Conditions.md).

[Back to top](#top_page)


<a name="support"></a>
## Support

Contact the team or request Bulkdozer: bulkdozer-support@google.com

Sign up for updates and announcements: Bulkdozer Announcements


[Back to top](#top_page)


<br/><br/>
---
&copy; 2019 Google Inc. - Apache License, Version 2.0

By using Bulkdozer the user agrees with the [Terms & Conditions](tutorials/Bulkdozer/Terms_and_Conditions.md).

