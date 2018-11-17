## Frequently Asked Questions

### Can I migrate my ChatZilla profile to Ambassador?

This is possible, but there are a few steps to doing so.

1. Before running Ambassador for the first time, open you existing profile folder and locate the directory named `chatzilla`.
2. Rename this directory to `ambassador`.
3. Launch Ambassador. If you were using one of the built-in motifs, you may notice that the application is devoid of any color or font styling.
4. Re-select your motif from the View > Color Scheme menu.

### Will plugins and motifs designed for ChatZilla run on Ambassador?

Plugins made for later versions of ChatZilla *may* be compatible with Ambassador out of the box. Motifs almost certainly won't be compatible without changes. If your plugins or motifs aren't working, the biggest things to look for are any JavaScript or CSS elements or classes with names containing "chatzilla" or "cz". These will need to be renamed to use "ambassador" or "ab" instead.

### Will ChatZilla language packs work with Ambassador?

No. Language packs will need to be updated to support Ambassador.

### Does stand-alone Ambassador support extensions and themes?

Yes, but they must be targeted specifically for Ambassador. Extensions and themes from Pale Moon, Firefox, etc. will not work without modifications.

Generally speaking, Ambassador's plugin system is designed to accomplish what extensions do in Pale Moon, so I encourage you to write a plugin instead of an extension.

### How can I make Ambassador auto-identify with nickname services when I connect to a server?

You have several options:

**1. Auto-run the `identify` command on connect**

This method will only work for networks that run Nickname services.

First, use `/identify` to identify with the server using your current nickname. Enter your password into the dialog box, and when asked if you want to save the password, click "Yes". This will save the password in the password manager as a nickserv password for that nickname.

Next, open the preferences for your server. On the Lists tab, add `/identify` to the Auto-perform group. Now, when you connect to this server again, assuming you are using the same nickname, Ambassador will automatically run the `/identify` command with the password you saved.

**2. Use password-based SASL authentication**

This method will only work for servers that support the IRCv3 SASL extension with the PLAIN mechanism.

Ensure "Enable SASL authentication" is enabled in the Ambassador preferences for the server or network you wish to connect to. Then connect to your server. A password prompt should appear for SASL authentication. Enter your password into the dialog box, and when asked if you want to save the password, click "Yes". This will save the password in the password manager as a SASL password for that nickname and will be used on future connections.

**3. Use certificate-based authentication**

This method will only work for servers that support authenticating with CertFP.

If you don't already have one, create a personal certificate in PFX format. You can do this with openssl:

```
openssl req -x509 -new -newkey rsa:4096 -sha256 -days 1000 -nodes -out irc.pem -keyout irc.pem
openssl pkcs12 -in irc.pem -inkey irc.pem -export -out irc.pfx
```

Open the Certificate Manager, and import your PFX certificate, then connect to your server. At the "User Identification Request" prompt, choose the certificate you want to use for authentication and click "OK". (NOTE: the "Remember this decision" option does not seem to persist across restarts of the host/stand-alone application, and is a [longstanding bug](https://bugzilla.mozilla.org/show_bug.cgi?id=634697) with NSS.)

Once connected, verify that the fingerprint was accepted. Sometimes the server will send a message prior to the Welcome Message indicating your fingerprint. If not, you should be able to see it when you WHOIS yourself.

Finally, add the fingerprint to your account. This is typically done through the network's services using `/msg NickServ CERT ADD`. Consult your network or server's documentation for more information.