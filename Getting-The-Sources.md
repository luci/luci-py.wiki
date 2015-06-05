# How to checkout the sources.

# Introduction

A Swarming setup is made up of 4 components to work, with the 3 servers in the default repository and the client in its own repository:

  - [appengine/swarming](https://github.com/luci/luci-py/tree/master/appengine/swarming) contains the C&C center. It is meant to be run on [AppEngine](https://developers.google.com/appengine/).
    - [appengine/swarming/swarming_bot](https://github.com/luci/luci-py/tree/master/appengine/swarming/swarming_bot) contains the bot code. The user doesn't not have to touch it, since the bot code is downloaded directly from the server.
  - [appengine/auth_service](https://github.com/luci/luci-py/tree/master/appengine/auth_service) contains the Authentication service. It is the central point for Access Control Lists.
  - [appengine/isolate](https://github.com/luci/luci-py/tree/master/appengine/isolate) contains the Content-Addressed-Cache server. It is meant to be run on [AppEngine](https://developers.google.com/appengine/).
  - [client](https://github.com/luci/luci-py/tree/master/client) contains the client code. This includes tracing tools, isolation code and swarm related client side code.


# Checking out

```
git clone https://github.com/luci/luci-py
```


# Contributors

Want to contribute? See [[Contributing]].


# Try it out!

Once you got the sources, you can try it out on AppEngine: [[Getting-Started-Server-App-Engine]].