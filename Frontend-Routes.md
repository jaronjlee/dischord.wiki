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
  * `/servers/:serverID`
    * `ServerShow`
  * `/servers/:serverID/edit`
    * `ServerForm`
  * `/servers/:serverID/channels/new`
    * `ChannelForm`
  * `/servers/:serverID/channels`
    * `ChannelShow`
  * `/servers/:serverID/channels/edit`
    * `ChannelForm`

  
  

