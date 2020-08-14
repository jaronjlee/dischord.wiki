Our components are organized as follows:
  * `Root`
    * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.


  * `/`
    * `Splash`
  * `/login`
    * `SessionForm`
  * `/signup`
    * `SessionForm`
  * `/feed`
    * `FriendsIndex`
    * `ServerIndex`
    * `DirectMesssagesIndex`
      * `DirectMessagesIndexItem`
  * `/servers/new`
    * `ServerForm`
  * `/servers/:serverId`
    * `ServerShow`
  * `/servers/:serverId/edit`
    * `ServerForm`
  * `/servers/:serverId/channels/new`
    * `ChannelForm`
  * `/servers/:serverId/channels`
    * `ChannelShow`
  * `/servers/:serverId/channels/edit`
    * `ChannelForm`

  
  

