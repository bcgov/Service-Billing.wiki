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
