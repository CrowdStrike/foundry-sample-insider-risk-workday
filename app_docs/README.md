# Foundry Sample Insider Risk Workday

Organizations face critical security challenges when employees leave and have elevated access to sensitive data.
The sample Foundry Insider Risk Workday helps automate the process of monitoring leaving employees.
This application helps teams:

* Monitor high-risk individuals who may pose insider risks.
* Automatically track employees during their departure process.
* Enhance protection of sensitive data during critical transition periods.
* Maintain security oversight for users with privileged access.

This app illustrates the following functionality amongst other components:
* Fetch Leaving/departing employees data from [Workday](https://www.workday.com/).
* Add employees to Identity Protection watchlist and AD group using Workflow built-in actions for enhanced monitoring capabilities.
* Remove employees from Identity Protection watchlist and AD group using Workflow built-in actions after 30 days of their departure date.

## Foundry capabilities used

* **API-Integration** Used to connect to Workday API to get leaving employee data.
* **Function** To fetch employee linked accounts. If a departing user is an admin, they have a regular account with email and an administrative account without the email.
* **Saved-Search** Query departing employees data
* **Workflow templates** Workflow to execute API-Integrations to get leaving employees data from Workday and add/remove employees to/from Identity Protection watchlist.

## Prerequisites

* **Falcon Foundry, Falcon Insight XDR, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR.** Any one of these lets you [install Falcon Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month. The two workflows run once a day and use actions for every departing employee they find.
* **Falcon Identity Protection.** The workflows look up each departing employee's identity, add them to the Identity Protection watchlist, and later remove them.
* **Falcon Next-Gen SIEM.** The add workflow runs a saved search and stores the departing employees in a `departing_employees.csv` lookup file so you can query them in Falcon Next-Gen SIEM.
* **Workday API client.** You need your Workday host, your tenant ID, and the client ID, client secret, and non-expiring refresh token of a Workday `API Client for integrations`. The client needs the Staffing, Contact Information, and Tenant Non-Configurable scopes, and its Integration System User needs a security group with the Worker Data: Current Staffing Information, Worker Data: Historical Staffing Information, Worker Data: Public Worker Reports, Exit Interview, and Person Data: Work Email domains. The app asks for these values at install time and uses them to run a Workday query for employees whose last day of work is today or later.
* **Active Directory group.** Create an Active Directory group for departing employees before you install. The workflows ask for it as the target group, then add departing employees to it and remove them 30 days after their departure date.
* **Scopes.** The app asks for **Identity Protection GraphQL: write**, **Identity Protection Assessment: read**, and **Identity Protection Entities: read**. Its function uses them to query Identity Protection for each departing employee's linked accounts, such as a separate admin account without an email address, so those accounts get the same treatment.
* **Roles.** Installing needs App User, App Developer, or Falcon Administrator. The app defines no roles of its own, so anyone in the CID can use it once it's installed.

## Install App Configuration

When you install this app, you will be prompted for app configuration. Your configuration should look similar to the following.
* (API-Integration) Workday generate access token configuration:
   * **Workday host**: Your Workday host name with protocol (https/http)
   * **ClientId** Your Workday API client Id
   * **ClientSecret** Your Workday API client secret

     **Example**:
     ![Workday API-Integration Configuration](images/workdayCreds.png)

* (Workflow) 'Add leavers to watchlist and AD group' & 'Remove leavers from watchlist and AD group' configuration:
   * **Workday Tenant Id**: Your Workday tenant id
   * **Refresh Token**: Your API client refresh token
   * **Target Group**: Active directory group name

     **Example**:
     ![Workflow Configuration](images/workflowConfig.png)

> [!NOTE]
>
> You will notice the same configurations been asked a couple of times. This is because there are two workflows (Add leavers to watchlist and AD group & Remove leavers from watchlist and AD group) using the same configurations.


## Usage

After installing the app, go to **Fusion SOAR** > **Workflows** to see the workflows for Insider Risk Workday. 

The source code for this app can be found on GitHub: <https://github.com/CrowdStrike/foundry-sample-insider-risk-workday>. 
