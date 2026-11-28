## Roles / Custom Roles

Roles in Pivot were created to remain generic in order to allow users to be as custom as they want and to define roles themselves and what those roles have access too. They can create roles such as **finance** and set everyone with that role to see and interact with finance workflows and finance data in Pivot, but they cannot interact with the actual connections in the app. The only static role that is defined by the codebase is the **admin** role that has full access to all data in a workspace. 

Role permissions are set using restricted JSONB permissions. For example, `{"automations": {"view": true, "edit": true}, "connections": {"view": true}}.` A `full_access` boolean can be passed as true to give a custom role admin access to a workspace. Only people with this flag cna create custom roles with their respective combination of permissions. Custom roles are scoped to just a single workspace, so if a user is in multiple workspaces, roles do not cross over to other workspaces. 

### Permissions Checks

Every route in Pivot uses FastAPI's `dependencies` param to check a users permissions before running a route. For example, a dependency can be `    dependencies=[Depends(PermissionRequired("connections", "view"))]` which says a user must have permission to view connections before accessing the route. The route returns a 403 access denied error if they do not have permission. 