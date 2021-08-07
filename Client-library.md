Code Snippets

**local dns = require('dns') -- import the library**

**dns.setAddress('ADRESS') -- sets the DNS server address**

**dns.setPort(404) -- sets the DNS Server port (default is 404)**

**dns.lookup('NAME') -- looks up a DNS and return the saved address as string. nil if there is no address false when the dns server could not be reached.**





Sample:

_-- This prints the address or write if the address exists or the server is down_
_local dns = require('dns') -- import the libary_
 
_dns.setAddress('4d2e4c6c-b70b-42b0-85db-d3ea1b27b3c0') -- sets the DNS server address_
_dns.setPort(42069) -- sets the DNS server port, the default is 42069_
 
_reply = dns.lookup('tutorial') -- look up a dns, in this case "tutorial" points to some address_
_-- will return nil if there is no address corresponding to that dns_
_-- will return false if the DNS server could not be reached_
_-- will return string that contains the address for that DNS if everything went right_

_if reply == nil then_
  _print("Couldn't find that address.")_
_elseif reply == false then_
  _print("Couldn't connect to DNS server.")_
_else_
  _print("DNS Found! " .. reply)_
_end_