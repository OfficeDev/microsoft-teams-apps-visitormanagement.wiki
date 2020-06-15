
## Visitor Management App Template

As business grow and staff needs changed, the manual visit check-in procedures start to become inefficient when it comes to things like maintaining physical copies of the visitor details, manual notifications, auditing etc.  As technology becomes ever more prevalent in our daily interactions, seeking ways to improve front desk and guest reception processes has never been more top-of-mind for many business organizations.Visitor Management is a one such app which leverages the capabilities offered by Power App to digitize the visitor management and enable centralized management of the processes.

Using the Visitor Management app in Microsoft Teams, employees within an organization can raise visitor requests and front desk team can manage the incoming requests.

The app workflow is described below:

1. Employees will raise a request in the app by filling in the visitor details like Name, Location, Organization details etc
	
[[/Images/CreateRequest.png|Create request]]

2. The Admin team will be notified of the incoming request through a Power Automated based adaptive card sent to the designated team in Microsoft Teams

	[[/Images/AdminNotification.png|Admin Notification]]

3. Once the visitor arrives on-site, the admin team can search for the visitor entry in the Power App and notify the host about the visitor arrival

	[[/Images/NotifyHost.png|Notify Host]]
	[[/Images/HostNotification.png|Host Notification]]

 
- [Solution overview](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement/wiki/Solutionoverview)

     - [Data stores](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement/wiki/Datastores)

- Deploying the app

     - [Deployment guide](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement/wiki/Deployement-guide)
     - [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-app-visitormanagement/wiki/Troubleshooting)
