Setting up CurfewBot is quite simple. <br>
Make sure you have **administrator permissions** in your server before trying these commands.

First, let's **enable logging**. Logging is important in case something goes wrong with a lockdown or reopening. You may be able to restore your server to its normal state.<br>
If you don't have a server log channel already, create one. Then, use the commands below.<br>
```/config logs setchannel #your-log-channel-here```<br>
```/config logs toggle```<br>
```/config logs get```<br>
You should now see a message that says logging is enabled in the channel you chose.

Next, we'll **configure the roles**. Does your server have a **Member** role? Maybe a **Verified** role? If there's any roles in your server that most of your members have that grants them channel access _in the server role settings_ (not channel overwrites), you should do the following for each of those roles:<br>
```/config target-roles add @your-role-here```<br>
This should _only_ be used on roles that many members have with the `View Channels` permission enabled in the role settings. Otherwise, there is no use to this.

Are there any roles present in a lot of channels that should still have access to those channels during lockdowns? Maybe your **bot roles** or **staff roles**? For each of those roles, run the following command:<br>
```/config ignored-roles add @your-role-here```<br>
Each of the ignored roles will not have their overwrites affected in any channel during lockdowns. This makes lockdowns and reopenings faster, by the way!

Are there any channels you want to _still be visible during lockdown_? Maybe your **rules channel**? For each of those channels, use the following command:<br>
```/config ignored-channels add #some-channel-here```

Finally, we'll **enable the synced calendar**. This is the automatic lockdown/reopen feature. Try these commands:<br>
```/config calendar toggle```<br>
```/config calendar get```<br>
You should now see a message that says automatic lockdowns and reopenings are enabled. 

That's all! You might want to look at the [full reference guide](https://github.com/PCS24/CurfewBot/wiki/Detailed-Config-Reference) to read about the more complicated configuration options. If you have any questions, reach out to the developers.