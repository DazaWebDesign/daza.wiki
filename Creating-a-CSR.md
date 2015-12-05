You'll need a unix-like machine with openssl installed (most mac's have this already).

**yourdomain** in the following instructions is the *base* name (without the .com, .net, etc.).  So for `www.xfactoradvertising.com` use `xfactoradvertising` (except where you enter the common name, then add the top-level domain too).

Fire up a terminal and type the following (**replacing yourdomain with the actual domain name**):

`openssl req -new -newkey rsa:2048 -nodes -keyout yourdomain.key -out yourdomain.csr`

After typing the above and pressing enter you'll be prompted for several things.  Here's an example run showing what to input for each (just press enter on blank lines).  **Remember to change yourdomain to the actual domain**:

<pre>
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:Oregon
Locality Name (eg, city) []:Portland
Organization Name (eg, company) [Internet Widgits Pty Ltd]:X Factor Advertising
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:yourdomain.com
Email Address []:info@xfactoradvertising.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
</pre>

After this step you should have a yourdomain.csr ready for signing.  Most systems want you to either upload the file itself or copy/paste the contents into a form.
