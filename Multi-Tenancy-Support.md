There are access levels of application and user segment.

### Access levels

AMS dashboard users can only view applications and sections of the dashboard they have been given access to. There are 3 types of user access in the AMS dashboard.
- Admin can do anything in its scope, e.g can CRUD anything and access all web panel services.
- User can do anything in the dashboard for particular applications granted. He cannot see or modify other applications.
- Read-only user can read anything in the dashboard for applications granted. This user cannot access web panel services, create an application, or start a broadcast.

### User roles

Ant Media supports different user roles. You can, for example, create an admin user to virtually do everything to read-only users, who only can view the dashboard and not do something harmful like removing an application. These permission models are both in API and Ant Media administration tools.

### Creating Users roles in Ant Media Server

Just need to navigate Settings text on the left menu. After that click Users section and click New User button. Just fill the blanks according to your use case.

![multi-tenancy-create-user](https://antmedia.io/wp-content/uploads/2022/02/multi-tenancy-create-user.png)

After login with your new User, you will see likely as below:

![specific-application-admin-user-dashboard](https://antmedia.io/wp-content/uploads/2022/02/specific-application-admin-user-dashboard.png)

### How to use Multi-Tenancy with REST API?



