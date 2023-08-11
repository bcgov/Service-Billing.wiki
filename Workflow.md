The Billing System is a billing services aggregation system that takes in billing data s and provides a single location for clients and administrators to  access their billing data. 

## Flowchart

The user flow can be found in the mural board here: https://app.mural.co/t/gdxdmsworkspace3388/m/gdxdmsworkspace3388/1689272534640/d902c62a6e85f2d4952a1b0674a1e30eede85560?sender=u56af962b6b2b5a5c909d2274 

### Client Workflow

<img width="837" alt="Client Journey" src="https://github.com/bcgov/Service-Billing/assets/14224382/26012c9b-025f-4bf1-9e17-bb9217cf91f8">

<img width="810" alt="Client JourneyV2" src="https://github.com/bcgov/Service-Billing/assets/14224382/5d927dd5-bdbd-4b66-820e-d58f9e5b2872">


### GDX Administrator WorkFlow

![Admin Journey V2](https://github.com/bcgov/Service-Billing/assets/14224382/41a4d3a2-080d-4232-8a72-ba78a3439735)

## Inputs

There are various data types that are required in order to provide accurate quarterly billing information that will ultimately make up the Journal Voucher (JV) entries and be charged to the client. 

 Data                        | Description                                                                   |
| -------------------------- | ----------------------------------------------------------------------------- |
| Client Intake Data         | Information about the client.                                                 |
| Client Data management     | Data that is updatable by client/admins                                       |
| Billable Services          | Service types                                                                 |
| Consumption Data           | Type of billing and related cost                                              |


## Outputs

Some of the key outputs of the Billing System are:
*  Financial administrator can run the quarterly billing report to inform the production of a JV. The JV is submitted outside of the billing system.  
*  Users (administrators and clients) to be able to view and run reports so that they can see their quarterly billing charges. 
*  All users can search and view client information (with varying permissions levels)

Feature                      | Description                                                                   |
| ---------------------------| ------------------------------------------------------------------------------|
| Reports                    | Admins and clients can view pre-determined reports (see next table)           |
| Search                     | Admins and clients can search and filter for relevant topics using keywords   |
| Content                    | Clients can view content to find relevant information                         |


Reports                      | Description                                                                   |
| ---------------------------| ------------------------------------------------------------------------------|
| All Client Quarterly Report| A report for the current quarter used by the Financial Officer to produce JV's|
| Current Quarter Report     | A report for the current quarter used by admins and clients                   |
| Previous Quarter Report    | A report for the previous quarter used by admins and clients                  |
| Yearly Report              | A report for the current year used by admins and clients                      |
| Previous Year Report       | A report for the previous year used by admins and clients                     |
| Custom Date Range Report   | A report with a custom date range used by admins and clients                  |

## Administration

Users can manage the Billing System solution through the below features.

Feature                      | Description                                                                    |
| ---------------------------| -------------------------------------------------------------------------------|
| User Management            | Administrators can support clients by managing and assisting with user accounts|
| Report Management          | Administrators can manage global reports. Users can create and manage  reports |
| Alert Management           | Administrators can manage alerts/notifications                                 |
