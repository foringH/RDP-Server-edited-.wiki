## Project Setup

1. Add the 'SharePC' class file to the project.
2. Add reference 'rdpcomapi 1.0 Type Library' from the COM tab of the reference option & add the following line in the beginning :
using RDPCOMAPILib;

## Initiating Sessions and Producing Invitation String

1. Create an instance of the SharePC.

    SharePC pc = new SharePC();`

2. To share view with certain users call shareView method & get the invitation string for it. Clients won't be able to control your pc. If you want to share control, you need to call shareControl instead and get another invitation string. shareControl method allows view to controller client by default.

````
    pc.shareView();`
    String viewInvitation = pc.getUnprotectedInvitationString(16);  // this invitation is for viewers only
    Console.WriteLine("for view:\n"+viewInvitation);`

    pc.shareControl();
    String controlInvitation = pc.getUnprotectedInvitationString(16);//this invitation allows both viewing and control
    Console.WriteLine("for control:\n"+controlInvitation);
````
3. To end the connection, call the function disconnect. In case,you've shared both control & view,calling this function from server's end,stops both.
````
    pc.disconnect();
````
## Maximum number of clients, authentication, and invitation string.

To get the connection string call the function getInvitationString. The first argument takes the number that specifies the maximum number of connections allowed. 

There are two types of invitations you can make. One is open for all and another would be password protected.

### Unprotected invitation
````
    String temp = pc.getUnprotectedInvitationString(16);
````
### Protected invitation
````
    String temp = pc.getUnprotectedInvitationString(16, "password" );
````
So, your client must know both the invitation string and password to connect to your pc.

