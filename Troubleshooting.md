# Ruby version managers

If you use ruby version managers and have trouble with Prax. Make sure that prax is aware of your ruby installation using the instructions provided here : https://github.com/ysbaddaden/prax/wiki/Ruby-Version-Managers

# Cannot access application using `prax open`

First, make sure you can run your application properly. If you run a rails application, this can be done by running inside your application directory.

```
rails server
```

If your application starts but you cannot access it using prax, you might check whether prax is correctly starting up by running it in the foreground :

```
prax stop
prax start -f
```

Then check for any useful log message, such as ruby exceptions.

# Address already in use - bind(2) for nil port 20559 (Errno::EADDRINUSE)

If an other prax instance is preventing you from running a new one and that `prax stop` did not terminate it, you might use the following command to find the culprit process :

```
netstat -tulpn | grep 20559
```

Then use the `kill` command to stop it.

# Misc

Prax logs can be found at the following location :

`$HOME/.prax/_logs`

You might sometimes need to reload the prax firewall rules using :

```
sudo service prax status
sudo service prax restart
```