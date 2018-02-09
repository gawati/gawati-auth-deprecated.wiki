**Welcome to the gawati-auth set up guide.**

* Install the latest version of [node](https://nodejs.org/en/download/)
* Install the latest version of [MongoDb](https://docs.mongodb.com/manual/installation/)
* Install nodeJs library dependencies by running `npm install`
* Open variables.env and change the mongo instance URL, port and SMTP credentials(It is used to send password reset instructions)

That's all

**Use Gawati Auth in a project**
* On **login** redirect user to gawati-auth login page `(http://your-gwati-auth-server.com/login)` with a query parameter `beforeLoginUrl`-`(http://your-gwati-auth-server.com/login?beforeLoginUrl=http://redirect-afterlogin.com)`. `beforeLoginUrl` is the URL where gawati-auth will redirect the user after login. Gawati-auth would also append `token` in a `query` parameter `(http://redirect-afterlogin.com?token=userstoken)` which can be stored it in the browser. 
* On **logout** redirect user to gawati-auth logout page `(http://your-gwati-auth-server.com/logout)` with a query parameter `afterLogoutUrl` - `(http://your-gwati-auth-server.com/login?afterLogoutUrl=http://redirect-afterlogout.com)`. `afterLogoutUrl` is the URL where gawati-auth will redirect the user after logout.