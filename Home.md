# Welcome to the sp_delegation_solution wiki!

How this solution works:
- Uses Power Automate + SharePoint API to get around most delegation issues
- Dynamically generates [OData](https://learn.microsoft.com/en-us/sharepoint/dev/sp-add-ins/use-odata-query-operations-in-sharepoint-rest-requests) queries from Power Apps to retrieve data
- Handles pagination gracefully by using the next link provided by the SP API

For these reasons, the way you retrieve data into Power Apps will be different! Don't worry you can continue to write data the same way (`Patch` and `SubmitForm`) and you only need the OData style for the large lists in your projects. `Filter` should still be used with other lists.

Power Apps converts these functions to OData queries but it, unfortunately, does not take advantage of its full power. The idea is to generate it ourselves.

## Tutorial
- Add a button to the page and copy the code below to its OnSelect property
- Add a gallery to the page and add `colTickets` to its Items property



So let's look at some examples of some common patterns and how they can be re-interpreted to a dynamic OData query.

Let's start with some delegable queries:
## Example 1:
