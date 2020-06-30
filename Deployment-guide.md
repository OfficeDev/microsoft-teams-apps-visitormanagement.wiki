**Prerequisites**

To begin, you will need:

- Office 365
- Sign up for Power Apps
- Sign up Power Automate
- A valid SharePoint Online license and permission to create lists and store data
- A copy of the Visitor management app zip [package](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement/archive/master.zip) 

## Step 1: Create a Visitor management admins/security group 

Please ignore this step from 1-7 if you already have a team of admins(who have the privilege to manage approval and rejection of team creation requests) and continue with #8. 

1. Open Teams desktop app or the web app 
2. Click on the **Teams** tab in the left menu bar.
3. Click on **Join or create team** > click **Create team** button.
4. Select **Build your team from scratch** > Select **Private** .
5. Provide Team name and description > Click **Next** .
6. After that, a popup will open where you need to add members in your created team. Add all the members and then close the popup.
7. Confirm if a new team is created successfully. 
8. Next to the team name, click on the "..." and select "Get link to team".

	[[/Images/Teamid1.png|Team ID]]

9. Click on "Copy" to copy the link to clipboard.
 
	[[/Images/Teamid2.png|Team ID]]
   
10.  Get the groupID and channelID query string value as shown below:

	 [[/Images/ChangeChannelId.png|ChangeChannelId]]
   
11. Copy the groupId and channelId as it will be used in further steps.


## Step 2: Create a SharePoint site

Please ignore this step if you already have a SharePoint site intended to use for the Visitor management application.

* Login to SharePoint (i.e https://tenant-name.sharepoint.com/ ) and click on Create site.

* Select teams site and provide appropriate site name and select privacy settings as Private and click next.

* Add owners for the site and click Finish.

* Keep the SharePoint site address handy as it will be needed multiple times in further steps.

 _Note: You can share SharePoint site to all intended users of Visitor management application once the application is set up completely_

## Step 3: Create SharePoint lists

* Import the [package](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement) zip file.

* [Click here](https://us.flow.microsoft.com/en-us/) to Signup/Login into Power Automate.

* Click on Import at the top rail of the page and select CreateSharePointListsVisitorManagement zip package.

* For SharePoint Connection resource type under related resources click on "Select during import" and select connection which appears on the right rail.

[[/Images/CreateSharePointList3.png|Create SharePoint list]]

* If there are no connections in the right rail click on Create new, it will redirect to a new page where you can add a new connection by searching for SharePoint and logging in.

* Click on Refresh list, select name, and save.

* Run the flow, click continue and SharePoint permissions and enter SharePoint site URL created in Step 2 under TeamSharePointUrl box and run flow.

* You can verify SharePoint lists by clicking on Site contents present on the left rail of site.

_Note: Populate the Branch List with names of branches under Title column before using the application_

## Step 4: Import and setup flow

1. Import VisitorManagementConfirmation flow. 

2. Under related resources select Microsoft Teams connection and SharePoint connection by clicking on the wrench icon.

3. If Microsoft teams connection is not visible in the right rail, click on create new and add teams connection the same as SharePoint connection mentioned in step 2.

4. Once imported, click edit and enter SharePoint site address and select Visitor List in step "When an item is created" and Initialize site address step.

5. Enter groupId and ChannelId under TeamID and ChannelID steps.

6. Under the Convert time zone step, select the Destination time zone according to your local timezone and save.

_Note: Power App automatically displays local time but Power Automate converts everything into UTC so we have to set it manually to show visitor arrival time in local timezone in adaptive card_

[[/Images/VisitorManagementConfirmationFlow5.png|Configure Power Automate]]

7. Import Security Confirmation VSM flow.

8. Select SharePoint and Microsoft Teams connections by clicking on the wrench icon.

9. Edit flow select SharePoint site and Visitor List in steps "When an item is created or modified" and "Update item".

10. Select destination timezone in the Convert time zone step and save.

[[/Images/VisitorManagementSecurityConfirmation.png|Configure Power Automate]]

## Step 5: Import Power Apps packages

1. Click here https://powerapps.microsoft.com/en-us/ Login/Signup into Power Apps.

2. Click on Apps on the left rail and click on "Import canvas app", visible at top of the page.

3. Select Visitor management zip package and select SharePoint connection by clicking on the wrench icon, same as steps 3 and 4.

4. Click Import and the app will be ready to open.

_Note: You can change the name of Power App by clicking on the wrench icon while importing._

5. Click on Flows on the left rail and edit Visitor Management User Gallery.

6. Under "Get items" step paste or select the SharePoint site address from the dropdown.

[[/Images/VisitormanagementUserGallery.png|VisitormanagementUserGallery]]

7. Edit the Power App, Under Data sources, remove the demo Visitor List and Branch List by clicking on "...".

8. Search and select SharePoint connection under Data sources and on the right side enter the SharePoint site address and click on connect, select Visitor List, and Branch List.

9. Click "Import canvas app" Visitor management admins zip package.

10. Select SharePoint and Microsoft Teams Connection and import.

11. Click on Flows on the left rail and edit Visitor Management Security Team Gallery.

12. Under "Get items" step paste or select the SharePoint site address from dropdown, select Visitor List in List Name and save.

13. Edit  NotifyHostOfVisitor flow and paste the SharePoint site in step "initialize and Set SharePoint Site Address" step.

14. Select the Destination time zone in step "Convert time zone" and save.

[[/Images/VisitorManagementSecurityGallery.png|VisitorManagementSecurityGallery]]

15. Edit the Power App, Under Data sources, remove the demo Visitor List and Branch List by clicking on "...".

16. Search and select SharePoint connection under Data sources and on the right side enter the SharePoint site address and click on connect, select Visitor List, and Branch List.

_Note: Save and publish both the Power Apps once Data sources are added._

## Step 6: Share Power Apps and SharePoint site

1. Admin needs to share the app with all individuals who will be using the app.

2. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

3. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

	[[/Images/ShareVisitorManagement.png|Share app]]

4. Click on 3 dots (Options) for your app and click on Share.

5. Enter the group name meant for users in the popup and click on Share. You can also add additional members if needed. This is required to allow members to access the Visitor management App. 

6. Admin also needs to share the SharePoint site to all individuals who will be using the app. To provide access to the SharePoint site, please follow the steps below:

7. Go to SharePoint site that is created during  step 2 and click on Settings icon at top right corner and click on the "Site permission":
		
	[[/Images/sharesharepointsite-part1.png|SharePoint site permissions]]

8. Click on "Advanced Permissions settings".

9. Click on the Grant Members option from the top menu bar and search the user name or type the email address of the user to whom you want to share the site.
	
	[[/Images/sharesharepointsite-part2.png|SharePoint site permissions]]

	**Note:** Once Admin shares the app and SharePoint site and User/Co-owner access it for the first time it will ask for Allow/Deny SharePoint data source permission. Users/Co-owner should click on "Allow" to use the app.
	
	[[/Images/sharesharepointsite-part3.png|SharePoint site permissions]]

## Step 7: Export Teams Package

1. Open [https://make.preview.powerapps.com/](https://make.preview.powerapps.com/)

2. Go to Apps menu in the left menu bar and you will be able to see the app you have imported.

3. Click on 3 dots (Options) for your app and click on Add to Teams.

	[[/Images/ShareVisitorManagement.png|Share Power App]]

4. Click on Download App in the popup to download a zip package.

## Step 8: Adding the app to teams

1. Go to Teams > Apps (in the left menu) > Upload a Custom App.

2. Select the downloaded zip package from the previous step.

3. Click on Add > Add to a team in the popup.

_Note: We recommend adding Visitor management admins package as a tab in Team meant for admins and just click on add for users package and users will be able to access/pin this app by visiting Apps-->Built for Contoso ._
 
[[/Images/Install1.png|Install Power App]]

4. Select a team or channel name.

5. Click on **Setup a tab**.
 
6. The description for the app will be shown in the popup, click on Save. 

7. You will be able to see the app in the tab.
