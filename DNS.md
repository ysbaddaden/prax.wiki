Prax performs DNS translation for your *.dev hostnames (e.g: myproject.dev). If you are experiencing slowness in DNS lookups, where Prax seems to hang for periods of 5 seconds, this is because your NSSwitch is doing a real public DNS lookup and waiting to it to fail before asking Prax about this hostname. Such lookups usually fail quickly and only create less than half a second in overhead.

To speed this up, you can position Prax ahead of public DNS in your resolution chain. Doing this requires you to modify ```/etc/nsswitch.conf``` so that the ```hosts:``` line contains ```prax``` before ```dns```, like this:
```
hosts: files mdns4_minimal [NOTFOUND=return] prax dns mdns4
```
(_NB: as of **v0.1.0** this is done by default as part of the Prax installation_)

This will dramatically speed up the DNS resolution of *.dev hostnames.

Additionally, some ISPs have actually chosen to break DNS for their customers. On these broken networks, no DNS lookup ever fails. Any DNS lookup for an invalid hostname (all *.dev hostnames are invalid in public DNS) will still receive a "valid" answer which points to an internal advertising page on that ISPs network. For Prax to work at all on these broken networks, you must make the above change to ```nsswtich.conf```. 