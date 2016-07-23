**Not yet finalised, this document may be updated**

###Static: Users.findByAuthentication(authentication, callback)

* authentication - Contains the authentication provider and user ID as provided by the passportjs provider. In v0.1 of User Storage Module we will only support Google login. authentication should be in the form `{provider: _someProvider, ID: _someID_}`, module should check to see which form of ID is provided and search appropriately

* callback(err, user) - Callback function giving either an error or a User object

###Static: Users.create(user, callback)

* user - a user object in the User Object Model 0.1 form

* callback(err, user) - Standard callback function giving either an error or a User object