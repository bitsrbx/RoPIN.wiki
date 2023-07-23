`RoPIN.init()` Initializes all necessary objects. _Returns CreateEvent (RemoteFunction), VerifyEvent (RemoteFunction)_

`RoPIN.create(player: Player, pin: Int, callback: (Optional) Function)` Creates a PIN if one does not already exist for that player. The callback function, if included, will only be called if PIN creation is successful.  _Returns success (Bool), err (String)_

`RoPIN.verify(player: Player, pin: Int, callback: (Optional) Function)` Verifies client identity by checking user PIN. The callback function, if included, will only be called if verification is successful. _Returns success (Bool), err (String)_

