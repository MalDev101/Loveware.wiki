# Loveware: Functions And Payloads

![BioHazard](https://github.com/TheG0df2ther/Loveware/blob/master/Extras/PayloadsWiki.png)

# How does Loveware spread?

Loveware spreads true email by using Outlook, an Office email application
used by a lot of people. But that is not the only way Loveware spreads,
it also uses reverse tunneling to spread (btw it uses the tcp port).
And a little extra thing I added was that all USB drives connected to the computer will get an autorun.inf
file and the Loveware.exe. The autorun.inf will make Loveware.exe start if the USB is connected to a computer.
I am planning to add some more fun ways Loveware can spread and you can help me by going to this link and sharing your code with us. You will get a place in the Loveware Team if you submitted something very interesting, the same thing counts for bug fixes and payloads.

Report bugs here:
https://github.com/TheG0df2ther/Loveware/issues/2

Add your code to the project here:
https://github.com/TheG0df2ther/Loveware/issues/1

# Payloads
*A description of the payloads*


# P1
*Disable protection*

First we need to be safe. Loveware will disable taskmanager, windows defender, the firewall....
Because some antivirus software can detect malware by how it behaves, and a software that sends email to all you contacts is not welcome (I guess), Loveware will try to delete some antivirus software.

# P2
*