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

First, use `/identify` to identify with the server using your current nickname. Enter your password into the dialog box, and when asked if you want to save the password, click "Yes". This will save the password in the password manager as a nickserv password for that nickname. 

Next, open the preferences for your server. On the Lists tab, add `/identify` to the Auto-perform group. Now, when you connect to this server again, assuming you are using the same nickname, Ambassador will automatically run the `/identify` command with the password you saved.