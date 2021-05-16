# Admin interface
The admin interface allows you to perform administrative functions like creating new Art-Net nodes, disconnect and banning users, or reading the log of the application.

## Users
![Admin users page](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/users.png)
1. The navigation bar let's you select between different things to manage. Users, nodes, the log, or the settings.
2. The username column shows the usernames of the users. They can be edited by clicking the pencil.
3. The IP address column shows the IP addresses of the users.
4. The "Transmitting to nodes" column shows for which nodes a user has toggled transmission.
5. The "Disconnect" column let's you disconnect the users. They will redirected to the [disconnected page]()
6. The "Ban" column let's you ban users. They will not be able to reconnect unless they are unbanned in the [settings]().

## Nodes
![Admin users page](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/nodes.png)
1. The name column shows the name of the node. This is what the users see on the [user page]
2. The IP address column shows the configured IP address of the node. This is where the Art-Net packets from the users will be sent.
3. The Universe column shows the configured Art-Net Universe of the node. Before an Art-Net packet is sent to that node its universe will be changed to the configured value.
4. The "Edit node" column allows you to edit a node's properties by clicking the pencil.
5. The "Remove" column let's you remove a node by clicking the "Remove node" button.
6. This node's properties are currently editable, indicated by them being grey. The changes are applied when clicking the check-mark.
**Node creation**
7. Write the 