###Supports PermissionsBukkit, GroupManager, PEX, and bpermissions.


* **fd.*                   - Gives access to all FD commands**
    * **fd.broadcast - Sends broadcast to players with this permission**
    * **fd.admin - Allows players to see admin messages**
    * **fd.trap      - Allows users to set, remove, and manage FD trap blocks**
    * **fd.monitor   - Monitors these players for admin messages and light level**
    * **fd.manage.*  - Allows full management permissions (all permissions below)**
        * **fd.manage.admin.*      - Allows management of all admin message blocks**
            * **fd.manage.admin.add         - Allows adding of admin message blocks**
            * **fd.manage.admin.remove      - Allows removal of admin message blocks**
            * **fd.manage.admin.list        - Allows listing of admin message blocks**
        * **fd.manage.light.*      - Allows management of all light level blocks**
            * **fd.manage.light.add         - Allows adding of light level blocks**
            * **fd.manage.light.remove      - Allows removal of light level blocks**
            * **fd.manage.light.list        - Allows listing of light level blocks**
        * **fd.manage.broadcast.*  - Allows management of all broadcast blocks**
            * **fd.manage.broadcast.add     - Allows adding of broadcast blocks**
            * **fd.manage.broadcast.remove  - Allows removal of broadcast blocks**
            * **fd.manage.broadcast.list    - Allows listing of all broadcasted blocks**
        * **fd.manage.reload       - Allows users to reload the configuration file in game**
        * **fd.manage.config       - Allows users to view the configuration in-game**
        * **fd.manage.toggle       - Allows users to change the configuration file in game**
        * **fd.manage.world        - Allows edit FD enabled worlds in game**

##More information than you needed?  Here's a simple suggested permissions setup:
* **Admin** `fd.*` or OP *This gives the admins access to all commands without restriction*

* **Mod** `fd.trap, fd.admin` *Lets moderators set traps, and see admin messages*

* **Vip** `fd.broadcast, fd.monitor` *Shows Vip players broadcasts, and monitors their light levels to prevent cheating*

(This assumes group inheritance)