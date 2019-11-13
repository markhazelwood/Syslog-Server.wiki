Welcome to the Syslog-Server wiki!

This is C# code compiled using SharpDevelop 5.1 https://sourceforge.net/projects/sharpdevelop/

After changing the settings, it does not restart automatically. User will have to restart it.

To use a PFX certificate for the SSL receive, use OpenSSL to create like:

openssl pkcs12 -export -in localserver.crt -inkey localserver.key -out localserver.pfx
