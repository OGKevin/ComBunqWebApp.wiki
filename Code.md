<h3 align='center'> Callbacks </h3>

The callback class handles the callbacks to the bunq api via [madeddies pyhton wrapper](wrapper). Because the wrapper is not aware of the endpoints I had to come up whit a solution which is this class.

https://github.com/OGKevin/ComBunqWebApp/blob/master/BunqAPI/callbacks.py

---
```python
callback(f, user, password [userID,[accountID]])
```
|parameter|explanation|
|--|--|
|f|Encrypted json file containing a key called `secret`
|user| The currently logged in user|
|password| The password used to encrypt the `secret`
|userID| Specify an user id to get data from the [bunq api](user)|
|accountID| Specify an account or card id to get data from the [bunq api](account)
 ---
##### register()

Registers a device to the API key. The ip address where this POST request came from will be bound to the API key as well.

https://doc.bunq.com/api/1/call/device-server/method/post

---

##### start_session()

Starts a server-session with the bunq servers. In the respone there will be a session token. This session token is needed to make future API calls to the API. Therefore its getting stored in the database in the user profile.

From the [docs](https://doc.bunq.com/api/1/page/introduction):

>A session expires after the same amount of time you have set for auto
logout in your user account. If a request is made 30 seconds before a
session expires, it will automatically be extended.

When the session expires the token will be unusable.

https://doc.bunq.com/api/1/call/session-server/method/post

---
#### users()
Returns a list of all the users registered to this API key. If an `userID` is given, data from that specific user returned.

https://doc.bunq.com/api/1/call/user

---
#### accounts()

*To make this request an `userID` must be given.*

Will return all accounts belonging to a specific user. If an `accountID` is given, account details about that specific account is returned.

https://doc.bunq.com/api/1/call/monetary-account

---
#### payment()

*To make this request an `userID` and `accountID` must be given.*

Will return all the transactions belonging to the user's account.

https://doc.bunq.com/api/1/call/payment

---

#### card()
*To make this request an `userID` must be given.*

Will return all cards belonging to the user. If a card id is given, information about that specific card will be returned. Card id's can be given via `accountID`.

https://doc.bunq.com/api/1/call/card

---

[wrapper]:<https://github.com/madeddie/python-bunq>
[user]:<https://doc.bunq.com/api/1/call/user/method/get>
[account]:<https://doc.bunq.com/api/1/call/monetary-account/method/get>
