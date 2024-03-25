## Development Overview
The service billing app exists to track expenses among ministry and other organizational bodies and for services offered by GDX. It was developed as a replacement for Bill Ease, a previous solution that leveraged SharePoint to track these expenses. 
As support for SharePoint wound down, the need for another solution became apparent. 
Some of the benefits of Service Billing over Bill Ease are
* ### Charge and Client data are now kept in a relational SQL database. 
While the degree to which SharePoint was leveraged was remarkable, it was also a bit unwieldy. 
* ### User-Friendly interface
The Service Billing app is a fairly standard Asp.Net MVC web app, allowing for granular filtering of charge and account queries. 
* ### Role-based access defined through Azure
Users can be assigned an appropriate level of access depending on their needs. For example, if a user is an "owner" of certain services (like analytics, digital delivery, etc.), they can see charges related to their services, without being able to view or alter data unrelated to their responsibilities. 
* ### Contact data handled via Microsoft's Graph API
Contacts are added to accounts by querying for users in the BC Gov employee registry. 

## Development and CI/CD considerations
Development, testing and production deployments are contained in their own environments, each hosted through OpenShift: https://console.apps.silver.devops.gov.bc.ca/topology/ns/baf118-dev?view=graph.
At the time of writing this document, Service Billing is reasonably mature, with a Production deployment in use. Typically production works like this: 
1. An issue is reported in Jira. At this stage, issues include changes asked for by users to make their work easier, bugs found through Carolynn's QA work, or areas of improvement recognized by the development team.
2. Code or database issues are worked on by Alex Carmichael and Andre Lashley who push their code changes to GitHub.
3. The Dev environment on OpenShift is set up to create a new build whenever a change is made to the "development" branch on GitHub. 
4. Carolynn does Quality Assurance checking that the issue has been resolved. 
5. Curtis Crayfish copies down a copy of the Prod database to Dev and Test, and we make sure all database migrations work as we expect them to. 
6. About once a week, as long as it's not too close to the end of a fiscal period, we merge the deployment Git branch into Main, which triggers a new build in the OpenShift Prod environment.
