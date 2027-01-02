# BetterTerminal

BetterTerminal is a Windows desktop PowerShell console for sysadmins who work on several hosts at once. Run
commands locally or over WinRM or SSH, and see the output as searchable tables, service and system cards and
charts alongside live host metrics.

## [Download BetterTerminal 2.3.0 for Windows](https://github.com/abobneil/BetterTerminal-releases/releases/download/v2.3.0/BetterTerminal-2.3.0-x64-setup.exe)

Run the file to install it. It needs Windows 11, or Windows 10 version 1809 or later, on a 64-bit Intel or AMD PC.
There is also a [portable zip](https://github.com/abobneil/BetterTerminal-releases/releases/download/v2.3.0/BetterTerminal-2.3.0-win-x64.zip), which needs the WebView2 Runtime installed already.

**Windows may warn about an unknown publisher**, because the installer isn't signed. To make sure you have the real file, run
`Get-FileHash .\BetterTerminal-2.3.0-x64-setup.exe` in PowerShell where you saved it, and compare the result with
[SHA256SUMS.txt](https://github.com/abobneil/BetterTerminal-releases/releases/download/v2.3.0/SHA256SUMS.txt). If they match, choose **More info**, then **Run anyway**.

[![A 100-second tour of BetterTerminal: service cards, live metrics, Ask AI, Linux, network and hypervisor tabs, files, library, alerts and the command palette (demo data)](media/betterterminal-demo.gif)](media/betterterminal-demo.mp4)

**[▶ Watch the demo in 1080p](media/betterterminal-demo.mp4)** (1:42, MP4). The preview above plays at double speed.

This repository publishes BetterTerminal's releases and the feed installed copies use to update themselves.
It contains no source code.

## Updates

BetterTerminal finds its updates itself: use the update button in the title bar, or **Check for updates** in the
command palette (Ctrl+Shift+P). The installer and app are unsigned. `SHA256SUMS.txt` in each release lists the
SHA-256 of every download. Earlier versions are on the
[releases page](https://github.com/abobneil/BetterTerminal-releases/releases).

**Upgrading from v1.22.0 or earlier?** The signing key has changed. Your copy will reject the new feed.
Obtain the installer SHA-256 from your administrator through a trusted channel, compare it with
`Get-FileHash .\BetterTerminal-<version>-x64-setup.exe`, then run the matching installer once.
For portable installs, verify and unpack the new zip instead.

## Release notes

### 2.3.0 - 2027-01-02

#### Known issues

- **Before you update** from 2.2.1, close BetterTerminal in every Windows session on the PC, for example over Remote Desktop too. Then update every copy on it, a portable one as well. If a copy doesn't start after the update, close the others and run the setup again. As long as one of them is still 2.2.1, don't reset your saved sign-ins or change how they are protected: they could be lost.
- If a window that a command opened closes while you are typing in it, what you type next can go to the command line, and **Enter** can run it. Check where the cursor is before you go on typing a password.
- If a session you entered with **Enter-PSSession** ends by itself, a command you have typed but not sent stays in the command line, or in the prompt under an alert. **Enter** then runs it on the tab's own computer. Check the last result before you press **Enter**.
- If a session you opened with `sudo -i` or `su` ends by itself, a command you have typed but not sent stays in the command line, or in the prompt under an alert. **Enter** then runs it as the user you were before, which can be root. Check the name beside the command line before you press **Enter**.
- After a Windows server has restarted, **Reconnect** doesn't bring back a session that was kept running on it. Connect to the server again and choose **Start a new one**. What ran there before the restart is not run again.
- When the clocks of your PC and a host are more than five minutes apart, a session that a helper keeps running there, as on every Linux host, loses its connection, and a new one doesn't open and says **Helper setup failed**. Set the clocks right and try again.
- When a host over WinRM was away for more than about 4 minutes while a command ran, a line of its output from that moment can be missing after you reconnect, and nothing says so. Windows itself loses it. If you need all of the output, check it on the host.
- If you switch to the command line or another program while a program asks for a password, BetterTerminal can miss it when the program asks again. Click the question before you type the password.
- Right after you press **Stop** on a run of a runbook, BetterTerminal can say that it hasn't ended and start nothing new. Click again a moment later.
- If two PowerShell tabs are on different computers that report the same name, such as a server and its clone, don't move or copy files between them. A move can leave the files on the first computer and still say it is done.
- In the list of transfers in **Files**, a file you skipped says **Copied** or **Moved** after BetterTerminal was restarted, and an incident recorded at the time names it as copied or moved too. It was neither: the file is still where it was. Look on the target before you delete the original.
- After **Clean up and retry**, the list of transfers can show the same file once more when you start BetterTerminal the next time, with a leftover that is already gone. Choose **Remove from this list** in its menu.
- If you enter a command while a runbook step or a command from Ask AI is still running in the same tab, it waits in line. If that step or command opens a session on another computer, your command runs there. Wait until it has finished before you enter the next command.
- **Reconnect** can refuse a tab that was kept running and is signed in with another account than the one saved for its host, above all one signed in with **Your Windows logon**. Closing the app and choosing **Resume** doesn't help either. To get the tab back, open the host's entry with that other account under **Sign-in and keys**, choose **Forget this host**, press **Reconnect**, and type the account and password of the tab. This removes the password saved for that other account on that host, so save it again the next time you connect with it. For an account of the server itself, write `SERVER\name`, not `.\name` or only the name, if an account of your domain has the same name. Otherwise resuming a session of the domain account can try the wrong password once and remove the saved one.
- While the disk is very slow, some things that need the history can wait up to 30 seconds, and closing BetterTerminal can take up to 45.
- A kept session that 2.2.1 has already marked as ended stays marked, also after the update. In 2.2.1, **Forget this host** helps only before you choose **Resume**.
- On an Aruba CX switch, `show startup-config json` and `show checkpoint <name> json` show their output but keep running until you press **Stop**. Only the last bracket is missing, and commands in the queue wait until then.
- On an Aruba CX switch, if you turn on paging yourself with `page`, a command with more than one page shows its first page at most and runs until you press **Stop**. The rest doesn't come, and the next command can take more than ten seconds. Type `no page` to turn it off again. BetterTerminal turns paging off when it connects, so this only happens when you turn it on yourself.
- If you press **Stop** while an Aruba CX switch is asking whether to restart, the result says **Stopped by you** but can still show **Boot: Completed** below it, as it does while the switch asks. The switch did not restart.
- If you close the master password question for a new tab with the **X** or a click beside it, click the command line before you type on.
- A folded, very long result can say "5000 rows" although it has more. Open, it shows the right number.
- Passwords in a terminal program, such as `runas`: only dictate them or use an input method when nobody can see your screen.
- The start page can still show an earlier refusal, such as "Password refused, today", for a server over SSH after a sign-in that worked, if the account was typed without the PC name.
- If you delete something from the history while an export or a long search is running, close BetterTerminal once afterwards, so that its text is really gone from the PC. 2.2.1 needs this too.
- On a very slow disk, history entries can be missing if you delete an incident, or hide a password in one, while a command is printing.
- When another program holds BetterTerminal's history file as it starts, you only see **BetterTerminal could not continue**. Close it, wait a moment and open it again.
- In a narrow window, when a result covers a running program such as `ssh`, what you type goes nowhere until you choose. A line says so: press **Ctrl+Shift+`** to go back to the program.
- On this PC, a full-screen program that BetterTerminal doesn't know, such as `!view`, can look scrambled when it is the first one in a tab, and its first key can be lost. Close it and start it again. `vim`, `nano`, `edit` and `less` are right.
- A saved history of a network device can hide more than it has to, depending on the device: BGP communities, columns headed "Token", and rows of a certificate table with a "Private Key" column.
- While the queue waits because the tab is on another computer, a typed `exit` goes behind the waiting command. Move `exit` up in the queue, or remove the waiting command, and then press **Resume**.
- Pasted output with a very long line scrolls sideways as a whole, together with its buttons.
- When you paste the output of two devices separately, look through each one for passwords before you share it. Pasted together, more of them are hidden.
- If a host doesn't answer for some seconds and you have sent two commands, or have begun to type the next one, only one of them is in the command line afterwards. The other may have run. Look on the host before you send it again.
- While a command runs in a tab over WinRM, **Tab** often suggests nothing. Wait until the command has finished.
- In a session you entered with `Enter-PSSession`, the command line, the header of the tab and the results there don't name that computer. Once the tab is on another computer, a result says where it is from. Run `hostname` when you want to be sure.
- While a tab is in a session you entered with `Enter-PSSession`, **New local session** can say that the directory doesn't exist. Leave the session or go to another tab first.
- If you choose the command line while a command asks something, and press **Stop** on that command within about a second, click the command line again before you type.
- After a run of a runbook, the box that says all steps are done can stay although steps are open again. The list of steps is right.
- Opening a tab to a Palo Alto firewall over SSH takes about 20 seconds, every time.
- An account on a Linux host whose login shell is `zsh` or `fish` can't open a tab over SSH. Use an account with `bash`.
- A trial run of a runbook that enters another computer doesn't try the steps after that on it if they were already done on yours.
- After **Try it all first** on a runbook, the page may not show what quick steps would do. It can also say "Nothing was changed" about a step that had really run before. The result of the run in **Sessions** shows what each step would do.
- When a command ran on a computer you entered from the tab, some places name the tab's own computer: the line with the last run on a script's page in the Library, incident reports and exports, the History list of all tabs, a runbook run's line in History, notifications, and what Ask AI is told. Once the tab is on another computer, the command's own result names the right one.
- With a screen reader: just after a full-screen program closes, the focus can jump from a button back into the terminal for a moment. Check where the focus is before you press Enter or Space.
- When you end an offline session on a host that doesn't answer, the message can leave out that the saved entry was kept.
- With **PowerShell over SSH** and a key, a tab to a server that accepts the sign-in but never answers after it waits until you press **Stop**. The connection then stays open in the background until you close BetterTerminal.
- In a PowerShell tab that a helper keeps running, the line under the tabs goes on saying **Reading host details…**, and the version and the uptime of the system are missing. This concerns every kept PowerShell tab on a Linux host. Commands work as usual.
- When one run of a runbook covers several computers whose tabs are in different folders, a value filled in from the tab's folder is the same on all of them, and the question can show another folder than the one that is used. Run such a runbook on one computer at a time.
- **This holds a password** covers only the command you mark. The same command when it runs again, or another one with the same password in it, is saved as usual. Take the same command out of the queue before you mark a result, and mark the other results too.
- When you delete a profile, the text of its history stays in BetterTerminal's file on the PC, although the app says it is deleted and no longer shows it. 2.2.1 does the same. An incident that is still being recorded stays too. To remove the text, do this before you delete the profile: stop the recording if one of its incidents is being recorded, let the profile's commands finish and close the tabs of its hosts. Switch to the profile and choose **Delete history** under **Settings**, **Privacy and data**. Then leave **Settings** and open it again: if **Delete history** can still be chosen, a command was kept. When it has ended, choose **Delete history** again. Then delete the profile and close BetterTerminal.
- If the disk is blocked for more than 30 seconds while an incident is being recorded, entries can be missing from the incident, and its report doesn't say so. The app says "Incident capture could not be saved." when that happens. 2.2.1 does the same.
- In a runbook that enters another computer, the list can name the wrong computer for a step that comes later. The question before a change names the right one.
- If you type `exit` yourself while a runbook is on another computer, it starts again from the first step. It asks before every change, but doesn't say what was done already.
- If a tab is already on another computer when you run all steps of a runbook, and the step that should enter a further computer fails without showing an error, the next change can run on the computer the tab is on, without a question. Start such runbooks in a tab that is on your own PC.
- On a Palo Alto firewall, **Stop** can end the connection if a message arrives at that very moment. Press **Reconnect**.
- **Copy for support** and **Send feedback** can contain a password: something you typed while a password question was waiting, or a command that was still running when you chose **This holds a password**. Look through the text before you share it.
- The network map puts what a computer you entered with `Enter-PSSession` printed under the tab's own computer.
- In a Linux session that an earlier version keeps running, **Ctrl+C** still doesn't end some programs that have their own terminal, such as `su` while it asks for the password. Use **Stop** there. New sessions don't have this problem: end the session and connect again.

#### Added

- **One place to type.** When PowerShell asks something, on this PC or on a remote host, or when `sudo` asks for its password, the question takes the place of the prompt, and you answer it there. A command you were typing waits and comes back afterwards. An answer never goes into the history, an incident, a report or Ask AI.
- **Your typing goes only to the place you chose.** When a question or a program comes while you are typing something else, your keys go nowhere until you choose. This helps to keep a password out of the command line, and an **Enter** from answering a question you haven't read. A line says who waits: **Ctrl+Shift+`** goes to it, **Ctrl+`** goes to the prompt.
- A tab, a reconnect or a script that gets ready while you work elsewhere no longer takes you there. A message says that it is ready and offers the way.
- A program that uses the whole screen, such as `edit`, `vim`, `nano`, `top` or `less`, gets the page of its tab, on Linux hosts and on this PC, instead of a small box in the results. `nano` starts without `!` on this PC, and `mc`, `visudo`, `dpkg-reconfigure`, `crontab -e` and `git commit` without a message do on Linux hosts. For any other, put `!` in front, as in `!ncdu /`. Every key goes to it, also **Esc**, except the ones for zoom and paste and the two that change the place. **Step out** or **Ctrl+`** takes you to the prompt while it stays open, and **Back to it** or **Ctrl+Shift+`** returns to it.
- Paste into a full-screen program with **Ctrl+Shift+V**, **Shift+Insert** or the right mouse button. With text marked, the right button copies it. In a program that uses the mouse itself, hold **Shift** while you click.
- **This holds a password**, under **More** on a result, removes the command and its output from the history and from Ask AI, and hides it in the incidents you choose. It shows first where it found them and what it will replace, and you can take values off or add your own. In those incidents, summaries and answers an AI wrote after that result are hidden too. A changed incident says when a password was hidden in it.
- **Ctrl+F** finds text in all of a result, also in a very long one. **Ctrl+Home** and **Ctrl+End** go to its start and its end.
- Run a command that Ask AI suggests from the conversation, with **Run** or **Ctrl+Enter**. One that only reads starts at once. One that changes something, or may, first names the host, the account and the folder. **Edit** changes it before you run it. Nothing runs by itself. While a terminal asks for a password, the box of Ask AI sends nothing. If it only looks that way, press **It isn’t asking**.
- **Send results of commands I run here** lets the results of commands you start from an answer go to the AI without another press, in that one conversation. It is off until you turn it on. You still start every command yourself.
- When a result looks like it contains a password or a key, Ask AI shows the line with the value covered and waits. **Send without it** hides the value, **Review** shows every line, and **Don’t send** leaves the result out. Private keys are never sent.
- A password that was recognized once in a tab stays hidden in the later questions of that tab, until you close it.
- When Windows Hello can't make its key while you set up saved sign-ins, BetterTerminal now says so and lets you protect them with a master password and this PC's TPM instead, or with the master password alone when the TPM can't make a key either. You can also try Windows Hello again. Before, it only said that Windows Hello wasn't available, and there was no way on.

#### Changed

- **Ctrl+Shift+`** goes to the question or the program that waits for you. It went from a program to the prompt before; **Ctrl+`** does that now.
- When a command in a tab asks for the sudo password, a saved one is sent only when you choose **Use the saved password**. Before, it was sent by itself. Changes you make in the **Sign-in settings** still use it, as before.
- **Enter** alone no longer answers a question with choices. Type the letter first, or click the answer.
- When a file is already there, **Skip** is now selected, so pressing **Enter** no longer replaces the file.
- After a mouse click on a command in the history, **Ctrl+Enter** runs what you typed at the prompt. Before, it ran the command you clicked once more. For a command you went to with the arrow keys it works as before, and so does **Run again**.
- In a session you entered with `Enter-PSSession`, `{{Host}}` in a step of a runbook is the computer you entered. A step that uses your account asks for it there.
- In a tab on a Linux host over SSH, a program that shows its progress on one line, such as a download, keeps it on one line.
- A long result you followed stays at its end when it finishes.
- When a command holds one password as a plain word, such as after `--password`, and no other word looks like one, its output now stays in its tab with the password hidden, so you can see why the command failed. A program that prints it in another form still shows it there. In every other case that is recognized, such as a variable, a pipe or a second word that may be a password, the output is withheld as before. It is still left out of the history, incidents, reports and Ask AI.
- **Esc** twice no longer leaves a full-screen program. **Ctrl+`** does.
- For a file on another host, the menu says **Open a copy in Notepad**, and a message says that what you save there doesn't go back. Editors that aren't on this PC are no longer offered.
- The Library says **PowerShell only** where you create a script or a runbook, and no longer offers commands from a Linux host as runbook steps. A step with Linux code says that someone has to run it by hand.
- After an answer of Ask AI, the result of the next command you run stands ready above the question box, and **Enter** in the empty box sends it. There is nothing to copy and paste any more. **See what goes** shows the exact text first, and a question you type goes along in the same press.
- **Send** stays in view while you look through a long text, and **Enter** in the empty question box presses it.
- Results have the whole width of the window. The History panel beside them, which listed every command a second time, is gone, and the time of each earlier result stands at the right edge.
- **Find a command** above the results, or **Ctrl+R**, opens the list of commands over the page, with **This tab**, **All hosts** and the search. It closes when you choose one or press **Esc**.
- **Export commands** above the results lets you tick the results themselves. **Choose all** ticks every one that is shown.
- A conversation with Ask AI is one line between the results, where its newest question was asked. Select it to open the conversation again.
- **Show older commands** above the results brings in earlier ones, as far back as the history goes.
- The app icon is green like the new look, with a bolder prompt that is easy to spot at small sizes, on dark and light taskbars.

#### Removed

- The setting **Earlier results**. They are always above the current one.

#### Fixed

- When you tick **Save it on this PC once the host accepts it** for a host you have connected to before, BetterTerminal saves the password you just typed. Before, it asked for the same password again first, or kept an older saved one and still said that the password was saved.
- When a tab reconnects and a command's result is known after all, its result no longer says that the result is unknown, and shows its errors and warnings once.
- Resuming a kept session no longer marks it as ended when the app would sign in with a different account.
- A session that a helper keeps running on a host no longer ends when the clocks of your PC and the host are more than five minutes apart. You can reconnect to it once the clocks agree.
- While a tab is in a session you entered with `Enter-PSSession`, the Library, **Change hosts** in a runbook and the prompt of an alert name the computer you entered, because that is where the command runs. They named the tab's own computer.
- While a tab is in a session you entered with `Enter-PSSession`, starting a service from an alert, and installing updates or restarting from the **Updates** page, say that you have to leave that session first. They are meant for the tab's own computer.
- An install, a restart from the **Updates** page or the start of a service from an alert that waits in a tab whose queue is paused says so, and **Open its tab** takes you there. Before, it said that it was on its way, or that it would start when the running command ends.
- A step of a runbook counts as done only on the computer it ran on. Before, when a tab had entered another computer with `Enter-PSSession`, or left it again, **What is left** could skip steps that had never run there, or run a step on the wrong computer. It now goes back to the computer an open step belongs on, or starts nothing and says why. In a runbook that enters another computer, **Run all** asks before every change and names the computer. When some steps are done already and you choose all steps instead of the open ones, it asks only after a step that didn't go where it should, or when **Ask before every change** is on. If you run a step and then enter another computer by hand, the runbook starts fresh there.
- The box at the end of a runbook names the computer each step changed. It named the tab's own computer, also when the steps ran in a session you had entered.
- When a tab is cut off during a step of a runbook and the step still ends well, **What is left** in the next tab doesn't run it again. The page already showed it as done.
- Before a run of a runbook on several tabs starts, it checks that no two of them are on the same computer, also when a tab has entered one with `Enter-PSSession`. If two are, it says which and starts nothing. A computer you entered goes by the name you gave `Enter-PSSession`: if that was an address or another name for it, the check doesn't see that a second tab is on the same computer. If a step then takes a tab to a computer another tab is on, it still runs there. A run of what is left asks before every change then. Two tabs of one host that have entered two different computers can run together now.
- On the buttons of a waiting command, a double click, or a click just as the queue moves on, no longer clears the queue or starts another command.
- A key or a click you made before something new could be read no longer counts for it, also when the page is busy for a moment: the next question of a runbook, a command from Ask AI, and sending something to an AI.
- In the card of a runbook run in Sessions, Enter or Space on a button that you reached with Tab presses that button. Enter on **Skip this step** ran the step.
- When a command you had queued enters or leaves another computer between two steps of a runbook, the next step doesn't run there. It says where it was meant for.
- A button on a result starts nothing when the tab has entered another computer since, or left the one the result is from. It says which computer the result is from. The result also doesn't read anything more from the other computer, and neither the list you kept beside the timeline nor the line about a cluster's hosts is updated from there.
- **Run again** runs a command only on the computer its result is from. When the tab is on another one by now, it puts the command in the prompt and says where the result is from. A command it has to queue waits when the tab enters another computer first. The card that offers a missing module does the same.
- In a PowerShell session that the helper of an earlier version keeps running, the rows of a result have no buttons such as **Restart**, because the session can't say which computer it is on. End it and connect again to use them.
- **Stop** ends only the command. Before, stopping a command on this PC could, in rare cases, close BetterTerminal with every tab in it. `Stop-Job` could do the same.
- A PowerShell session over SSH that **keeps running if you close the tab** now starts on Windows hosts. Before, it stopped with **Helper setup failed** and **No such file**.
- When you choose **SSH** for a Windows server, BetterTerminal says that it doesn't know the prompt there and which ways work. The same goes for a device whose prompt it doesn't know. A session that doesn't start in time says so. Before, connecting ended after half a minute without a word.
- A tab to a network device that never answers the first command, such as a Palo Alto firewall, now opens.
- PowerShell over SSH gives a slow Linux host a minute to start its session. If that isn't enough, the message says so.
- **Your Windows logon** connects to the servers of your domain again, without a password and without the TrustedHosts list. Windows still checks that it is the right server. It also works for the files, the readings and the sessions that keep running there.
- When a server refuses a sign-in, the message says what can be wrong: the password, an account that is locked, disabled or expired, or the right to use PowerShell remoting there. Windows says the same for all of them. With **Your Windows logon** it no longer speaks of a password. On a PC in a domain, a server that can't be identified leads to its full name first, and a domain that can't be reached to the VPN.
- When a server answers a saved password with "Access is denied", BetterTerminal says what can be wrong. Before, it deleted the password, although often only the right to use PowerShell remoting was missing. A password saved with the full name of its account, `DOMAIN\name` or `user@domain`, is now kept, and as long as BetterTerminal runs it isn't sent again by itself, not even under the other of these two names. Other servers don't get it either, unless one has accepted it before. So several tabs that reconnect at once, or the wait after a restart, no longer send it again and again. Use the full name for accounts of a domain. The same holds for a password you typed: when it is changed while its tab is open, the tab's alerts and readings stop sending the old one, and **Reconnect** asks for the new one. A password you save while the old one is still being tried is kept.
- You can connect again to a server as `user@your.domain`. After the first time, BetterTerminal said that the server was set up for another account, because the server calls the same account `DOMAIN\user`.
- When you sign in to a server as `user@your.domain` with a wrong password, BetterTerminal no longer says that the domain can't confirm the server and that nothing was sent. The domain had counted the try. The message now names the password as a cause, and the password isn't sent again by itself. Without a connection to your domain, as with the VPN off, a password isn't taken for a wrong one, and it's used again once the domain answers.
- When a tab needs a sign-in after a restart from the **Updates** page, the line of that restart says so and waits for you. Before, it tried again every 15 seconds.
- When Windows Hello can't open your saved sign-ins any more, for example after **I forgot my PIN** in the Windows settings, **Unlock** asks for the master password if they have one. Before, only connecting to a host asked for the password.
- If Windows reports an error although it saved the new protection after **Protect it better**, BetterTerminal goes on with that protection. Before, a later change could write the old one back, and after a reset of the Windows PIN nothing opened your saved sign-ins then.
- If Windows reports an error although it saved a changed master password, BetterTerminal goes on with the new one. Before, a later change could bring the old one back.
- If your saved sign-ins open with Windows Hello and also have a master password, **Unlock** and connecting to a host now offer **Use the master password** too, for example while Windows Hello is locked after wrong PINs.
- If you start BetterTerminal while it is open in another Windows session of yours, for example over Remote Desktop, it says so at once. Before, a window without content stood there for 15 seconds, and the message after it didn't say where the other one was.
- When the Microsoft Edge WebView2 Runtime on a PC is too old, BetterTerminal says which version it has, which one it needs and where to get it. Before, it only said that it could not continue.
- An update no longer starts while BetterTerminal is open in another Windows session on the PC, or while another program holds one of its files. It says why, names the file, changes nothing, and the version you have opens again. Before, the update stopped halfway, and BetterTerminal didn't start until you ran the setup again. Removing BetterTerminal waits in the same way, and a file marked read-only no longer stops an update.
- If the file of your saved sign-ins is damaged while they are open, the next change writes it again.
- If Windows can't say whether Windows Hello is there, saved sign-ins that have a master password open with it.
- When another program holds the file of your saved sign-ins, connecting to a host asks for the host's password and says why. Before, the connection failed.
- When Windows Hello is cancelled while a saved session reconnects, BetterTerminal says so in plain words and asks for the host's password.
- A result you remove from history is no longer offered to Ask AI.
- More passwords in commands are recognized, hidden from Ask AI and kept out of history, among them those of SNMP version 3 in `snmpwalk`. The history you already have is checked once for them. They are hidden in the command, and the output saved with it is removed.
- **Ctrl+C** in a program that has its own terminal on a Linux host, for example while `sudo` asks for the password there, ends only that program. BetterTerminal said that the connection was lost, and you had to reconnect.
- In a Linux tab that keeps running when you close it, **Ctrl+C** in a program with its own terminal ends it as in any other tab, for example `tail -f` in a shell you opened with `bash`, or `su` while it asks for the password. Before, some programs went on, and only **Stop** ended them.
- When a remote session closes just as a command ends or is stopped, the command says **Connection lost** at once, and you can reconnect right away. Now and then it went on running for up to a minute, or said **Stopped** after that.
- When a host can't be reached any more, for example after the VPN dropped, closing its tab takes a few seconds, and up to about 15 when commands still run there. Another tab may wait that long to open. Closing the app with several such tabs takes little longer than with one. A saved session on such a host no longer keeps the others from being handed to theirs. **Reconnect** no longer waits for the old connection's readings, and the tab gets a new connection for them even while another tab still holds the old one. Both could take a minute or longer, and no other tab could open or close meanwhile. When a stop isn't confirmed after 10 seconds, the command says what you can do.
- Disconnecting a saved SSH session while files are still being copied to its host no longer leaves an unfinished file there.
- When you change a host from a shared password to another way to sign in while its tab is open, that tab can reconnect. Before, **Reconnect** refused every time.
- When a host still holds a WinRM session, for example after BetterTerminal or the PC stopped in the middle of a command, **Resume** says so and by about when it should work, wherever you press it. The command stays as it was, and a later **Resume** brings the rest of its output. Before, the session seemed to open, and the command was marked as failed.
- When **Reconnect** on an alert or in the **Hosts** list of the start page doesn't work, the reason stands beside it. Before, nothing was said there.
- A copy that failed offers **Clean up and retry** only when it left an unfinished file behind. Now and then it named a file that was gone already, and the button was wrong.
- When a host over WinRM stays away for more than about 4 minutes while a command runs, its tab says **Connection lost**, or **Disconnected** if it keeps running, and offers **Reconnect**. Before, every later command in that tab failed, **Reconnect** never came, and you had to close the tab.
- If Windows reports an error although it saved a change, BetterTerminal no longer says that nothing was saved. It says that it isn't certain.
- After an update of a copy that is installed for all users, BetterTerminal opens again with the rights it had before.
- When you choose a BetterTerminal key while you connect to a new host, and there are no saved sign-ins on this PC yet, the first **Apply** shows the question for a master password. It showed only for a moment before, and you had to press **Apply** again.
- When you connect to a new host with PowerShell over SSH and choose keys for it, the session opens with them. Before, the keys were set up, and then the connection failed.
- After you close a tab, **+1** goes away once every tab fits again.
- A short copy with `robocopy` shows its whole size. Files it had finished within the first moment were missing from the total.
- When saving to the history stops with an error, BetterTerminal says so, and tabs go on without history. Before, a tab could wait without a word after **Reconnect**.
- **Add a server** leaves the cursor in the access key field when the server answers at once.
- On an alert about a full drive, the time and the lost space no longer cover the line of the chart.
- In high contrast, the bars of `df`, partitions, datastores and Microsoft 365 results show how full or long they are.
- On Linux hosts, programs in a terminal such as `nano`, `htop` and `watch` draw as wide as their terminal is, instead of 200 columns. `man` shows one page at a time there, and so does `!git log`.
- The result card of a program such as `ssh`, `python` or `vim` says when it started, like every other result.
- On Linux hosts, `!` before more than one program, as in `!vim a; ls`, says what to type instead and leaves the line at the prompt, or names it if you have typed on. It asked you to reconnect before.
- **Add folder sizes** on a Linux folder tree, and other commands with `sudo … 2>/dev/null` there, ask for the sudo password when it is needed. Before, the question was hidden with the errors, and the command waited two minutes for nothing.
- After `sudo -i`, `sudo su -` and the like, new files and folders get the rights the host sets for that user, as in any terminal. Before, only the user who made them could open them, so a web server, for example, couldn't read a new folder. Other users can now read such files too, unless the host is set to be stricter.
- When a switch such as `sudo -i` doesn't happen, for example after a wrong password, the commands you queued behind it wait, and the queue says who you still are. Before, they ran as that user.
- When a tab's shell ends or restarts, or loses its connection and starts anew, or a session opened with `Enter-PSSession` ends or doesn't open, the commands you queued wait and the queue says why. Before, they could run in another shell, as another user or on another computer than you meant.
- **Ctrl+Enter** and **Run now, in parallel** inside a session opened with `Enter-PSSession` say that they can't run there. Before, the command ran on this PC.
- A queued command that couldn't run in parallel goes back to its place and waits for you. If the host didn't answer in time, the queue says that the command may have started. Before, it could run twice.
- When a host doesn't answer whether it started a command, the prompt gives the command back and says that it may have started. Commands queued behind it wait. Before, the message was only that the helper didn't answer.
- When a host doesn't answer whether it started a step of a runbook or a script from the Library, the message says that it may have started. Before, it could say that nothing was run, although it had. The step keeps that note, and a later run of the runbook asks before it runs the step again.
- When no result comes for a queued command within a minute, the queue pauses and says so. Before, everything behind it waited without a word.
- **exit** in a session opened with `Enter-PSSession` leaves that session, as `Exit-PSSession` does. Before, it was shown as a failed command and a lost session.
- A runbook, or a script from the Library, stops when a step that does other work too has left the session it started in, and names both places. Before, the next step ran on this PC. A step of a runbook that only leaves, such as `Exit-PSSession`, doesn't stop it: the run goes on on the tab's own computer and asks before every change.
- A script you run in a session you entered with `Enter-PSSession` names that computer on its result and among its past runs. Before, it named the computer of the tab. When the tab has left that one, **Run again on** with the name of the computer it is on now takes the place of **Retry**. In a tab that can't say where it is, it asks first.
- When a connect fails, the page no longer says the same sentence twice.
- In Files, the name of a hidden link stays readable. The path it leads to is shortened instead.
- When a host tells an account without admin rights nothing about its system, the line above the results says so. Before, there were only dashes.
- In a tab that lives on after a disconnect, a parallel run after `sudo -i` or inside another session is refused, because it would run as the user of the tab. The queue is offered instead.
- A tab no longer queues every command forever after 200 more commands have run in it since its last queued one.
- When a host allows so few sessions per connection that `sudo` can't get its password, the result says so and what to do. Before, it asked for the password and then waited for nothing.
- When a command on this PC waits for a Windows dialog, such as the question before a root certificate is trusted, its result says so and names the window. When commands run in several tabs of this PC, each of their results can show this, and says that the window may belong to a command in another tab.
- The window for a sudo password no longer shows **Stop command** when a sign-in test asks: there is no command to stop, and **Cancel** ends the test.
- **Esc** cancels the password question in the **Sign-in settings** window. Before, only its **X** did.
- A copy or move that is finished no longer stays on **Running**, and is no longer listed as interrupted after a restart. This could happen when another program, such as a virus scanner, looked at BetterTerminal's own note about the transfer at the moment it ended. Your files were there, only the card was wrong.
- BetterTerminal no longer asks about running work when you close it and the only thing left is a transfer that was interrupted earlier.
- **Stop** and closing a tab no longer wait for the history while the disk is slow. Before, a command that printed a lot could go on for as long as the disk took to catch up, and so could a stopped command in another tab. The same goes for cancelling an Ask AI answer or a file transfer, and for stopping a network scan.
- **Stop** frees a kept tab whose command has ended on the host without its result arriving. The command is then shown as failed, with a note to check what it did. Before, the tab stayed busy for good.
- A typed PowerShell command that ends with `exit 0` on this PC no longer counts as failed because of an error it had silenced or handled, or because of an earlier program's exit code. Typed and as a step of a runbook, the result is the same now. An error you can see still counts.
- A tab that prints a lot no longer stops for good while an incident records it, or while history is being deleted. This could happen with a kept session on a Linux host, and with an SSH tab or a network device while history was deleted. It also held up the recording, the history and the other tabs until the app was started again.
- On a very busy PC, a runbook step or script no longer fails as it starts and leaves its tab busy. A command with a line on its error output, and a tab on a network device, could fail there for the same reason.
- In a kept session on a Linux host, **Stop** no longer answers "Command not found" when the command had just ended there.
- **Stop** keeps the connection to a Palo Alto firewall when the command was over just as you pressed it.
- Private keys and SNMP names in the configuration of a network device are hidden more reliably in history exports and incident reports.
- More passwords in Palo Alto configurations are hidden, on the screen and in what you copy or export.
- When `sudo` refuses a password on a Linux host, BetterTerminal notices it more reliably, and a step that ran there no longer fails now and then on a busy PC.
- One script or runbook with a very long comment no longer makes its whole Library source count as unavailable. The same could happen on a very busy PC.
- On a very busy PC, a command that printed an error on a Linux host is no longer shown now and then as if it had gone well.
- On a very busy PC, the Library no longer takes a parameter of a script for a password now and then when it isn't one.
- On a very busy PC, a harmless command no longer loses its text and its output in the history now and then. What can't be checked at all is still left out.
- A question to the AI, a draft of an incident, or a script in the Library no longer ends with an error on a very busy PC because a text couldn't be looked at in time. A host name with many `*` in the SSH settings no longer keeps you from connecting.
- What might be a password is recognized more reliably in a very long output, also on a very busy PC. A command with a very long file name that has a `*` in it no longer ends a question to the AI with an error.
- For Ask AI and in incident reports, more passwords and keys are found and hidden: in tables and lists, behind labels and the options of a program, in values of the registry, in settings files and in values of several lines. For Ask AI, private keys are hidden more reliably too.
- This covers names such as password, passcode, credentials, PSK, SNMP community, connection string, recovery code, and access, API, secret, shared, encryption and recovery key, also with other words or brackets beside them. The word for password is also known in German, French, Spanish, Portuguese, Dutch, Swedish, Polish, Russian and Japanese.
- Columns for passwords are hidden in tables with and without lines, and also beside Japanese, Chinese or Korean text. After a line that asks for a password, the answer below it is hidden too.
- Less is hidden that isn't a password. A column that only says yes, no or none stays readable, and so does the text around a password in a log or a settings file.
- Not every password can be recognized, in a table least of all. Look through a report before you share it, and keep tables of passwords out of Ask AI.
- The passwords and keys BetterTerminal recognizes in the configuration of a network device stay hidden wherever the app shows, finds or copies them, however long the result is, until you choose **Show** on it. On the page and in copies, tables such as a list of SNMP communities aren't covered yet: look through them before you share them.
- **Pasted output** hides the passwords and keys in a piece of a network device's configuration too, also for **Ask AI**, until you choose **Show** on it.
- When you add pasted output to an incident, a message says in how many places something that looks like a password is hidden there.
- A pasted result that went into an incident without its text, because it couldn't be searched for passwords, can be added again.
- A Microsoft 365 command such as `Get-Mailbox` offers to install its module also when an unknown command stands before it on the same line.

### 2.2.1 - 2026-12-29

#### Fixed

- The Windows Hello question for your saved sign-ins now comes to the front. Windows opened it behind BetterTerminal, so setting up or unlocking the vault seemed to hang on **Waiting for Windows Hello…**. The app now also says where Windows asks.
- **Cancel** while BetterTerminal waits for Windows Hello now closes the question. It stayed open before, and the next try had to wait for it. Without an answer, the wait ends after 2 minutes with a message.
- **Set it up now** on **Sign-in and keys** now says that it sets up saved sign-ins. Before, it said it would unlock them, even when there were none yet.
- When sudo needs a password to start a service from an alert, the alert says whose password it is waiting for, and one click takes you to the question. Before, it only said **Starting**.
- When sudo gets no password or a wrong one while you change a Linux host to **No password**, the page says so, tells you that nothing was changed for sudo, and offers to try again. Before, the question closed after 2 minutes without an explanation. The sign-in choice after the first connect also says when the sudo password was wrong.
- Saving a sudo password with **It is the password I sign in with** takes the sign-in password you saved for the host. Before, it could ask you to reconnect, although the password was saved.
- When a sign-in test or change goes wrong while you are in another profile, a message says so. **Show** takes you back to it, where you can try again. Before, the password window closed without a word.
- Text you send while a command asks for a password stays out of the history in two more cases.

### 2.2.0 - 2026-12-29

#### Added

- Cascadia Mono comes with the app, so output in columns also looks right on a version of Windows that doesn't have it.

#### Changed

- A new look: dark green and teal, with larger text on every page and titles in Georgia. Success is green, warnings are gold, and red only means trouble or a running recording. Windows high contrast works as before.
- Output in columns, files, code and full-screen programs use Cascadia Mono, so their columns line up. **Settings → Appearance → Monospace** still uses it for all output.
- Incidents, history and results saved as a web page are dark on every screen, and dark on white when printed. On a computer set to light mode they used to open light.
- Long output uses the width of the window. When a log's lines are longer than that, they wrap, so the end of each line is in view.
- The first connect to a Linux host or network device no longer needs you to choose **SSH** first. BetterTerminal tries WinRM and uses SSH if only SSH answers. A way in or port you choose yourself is the only one tried.
- **Trust and go on** accepts **Enter** once you are on the button, so you can make a first connect with the keyboard alone. **Enter** before that still trusts nothing.
- The sign-in options say beforehand when you will choose a master password for this PC, or need to enter it. **Apply** stays in the same place whichever option you pick.
- The app shows its icon while it loads, and then what it is busy with until your workspace opens. The first start on a PC takes longest.
- The release page starts with the download, and says what to do when Windows warns about an unknown publisher.
- With one session waiting after a restart, **1 session to resume** takes you straight back to it. With several, the list has **Resume all** and says in plain words how each one stands.
- **Files** opens a folder without choosing a file for you. **Copy**, **Move** and **Delete** wait until you pick something.
- **Files** in the left bar brings back the file you left open. Press it again for your folders.

#### Fixed

- A table with a single row, as `systemctl list-timers` often prints, lines up with its headings.
- The preview of a running recording on **Incidents** opens at its title, not scrolled down.
- A page opened right after the start could stay blank on a busy PC, for example **Pasted output** with a long text.
- The window no longer opens partly behind the taskbar, on the first start or after an earlier version saved it there.
- When BetterTerminal can't start, the window says so and where the details are. It stayed empty before.
- A place you choose in **Files** opens in the pane that already shows that host. It no longer replaces the other host.
- The first tab on this PC, and **Files** beside it, start in your home folder instead of BetterTerminal's own folder. Started from a terminal, they still open the folder you were in.
- An account you typed for a new connection stays when you then choose **SSH** or **WinRM**. The field was emptied before.
- Short messages no longer cover the title of the page.
- A failed connect that offers the TrustedHosts command says that it needs PowerShell as administrator on this PC.
- Counts of one read right, such as "1 item", and a shared credential named after its account isn't named twice.
- A drive of this PC no longer shows twice, as **C:** and **C:\\**, on the start page and in the saved charts. What was already saved is joined.
- A command that is still running can't be chosen for an export from **History**, and its line says so. The report said its output wasn't kept.
- The live values beside a host stay where they are when a warning shows up or goes away, such as a full drive. The warning now stands before them.
- The paddle of the wait game stops when you release the arrow key. After the first one it used to slide on to the right edge.

#### Removed

- The light theme, and the choice between Follow Windows, Dark and Light.

#### Security

- The Tailscale helper is built with the newest Go and network libraries.

### 2.1.1 - 2026-12-28

#### Fixed

- On Linux hosts, the buttons of a folder tree that starts in the current folder, such as `find . -type d`, write Linux commands. They wrote PowerShell commands.
- After you start, stop or restart a systemd unit whose name has a `\` in it, the suggested check has the right name.

#### Security

- This update tightens what a connected host can ask for and report. We recommend it to everyone who connects to other computers.
- The **Sudo password** window says which address the password goes to and, when a command needs it, which tab asks.
- Names that come from a host, such as folders, services, tasks and what **Tab** completes, are written into commands more strictly. In Linux commands a name with an apostrophe now looks like `"it's"`. Starting or restarting something whose name has characters such as `*` or `?` only fills the prompt, and you press **Enter** yourself.
- Switching users in an SSH tab with `sudo -i` or `su` is kept apart more strictly. After switching twice, **Tab** completes nothing on the host and full-screen programs don't start until you `exit` once. A full-screen program says so.
- Sessions that keep running on a host still use the old version there. To get the fixes for switching users and **Tab** completion, end those sessions and start them again.

### 2.1.0 - 2026-12-28

#### Added

- **Ask AI** answers from a model on this PC or on your own server: Ollama, LM Studio, llama.cpp or another server with an OpenAI-style interface. Nothing leaves your network for it. The program that runs a model on this PC comes with BetterTerminal and starts with the first question.
- **Set up a model on this PC** recommends a model that fits your memory and graphics card. Download it while you work, pick up where you left off after a restart, or use a local file, Ollama or LM Studio. BetterTerminal checks and tries the model before it can answer. A model that is too big can be used anyway: the app says beforehand what is missing, and afterwards how slowly it writes.
- **Add a server** finds AI servers on your Tailscale devices or checks an address you type. You can test a model before adding it and keep the server’s access key in the vault.
- **Settings → Local AI** lists the models on this PC and your servers. Compare their answers to a sample question, choose who normally answers in each profile, and move or delete a model file.
- **Words to a command** turns a description into an editable command on Sessions. Press **Alt+Q** or type **?** at an empty PowerShell or Linux prompt. Check its parts and the host’s feedback, then press **Enter** yourself to run it. On a switch, **?** still opens device help.
- On **Sessions** the answer opens beside the results. It starts with what was found in one line, then a few sentences, the lines that prove it, and at most one command. Select a proof to see its line marked in the result it comes from. A quote that isn't in what was read is left out, and the answer says so.
- Every suggested command says whether it **Only reads**, **Changes something** or **May change something**. BetterTerminal works that out itself for PowerShell, Linux and switches; it doesn't take the model's word for it. **Put in prompt** still runs nothing.
- **Think longer** answers the same question again with more care. Likely follow-up questions are one click away.
- **Ask AI** on an incident drafts its **summary**: what happened, what was tried and what fixed it. Every sentence has a number that opens the entry it rests on, and a sentence no entry proves is left out. Correct the text where it stands, ask for a shorter one or one with more thought, and go back to the draft before. If a model can't read the whole incident, the draft says how many entries are missing.
- **Use it** puts the summary under the incident's title and at the top of its report as a web page, Markdown and text. It says that AI drafted it, with which model and where, who used it and whether it was changed. A draft you haven't used is in no report.
- A used summary is part of the incident's record and its chain hash. **Take out** removes it from the page and the report, and the timeline still shows it was there and what it said.
- **Profiles** says who may answer about a profile's hosts: **Off**, **Local only** (a model on this PC or your own server, never Claude Code or Codex) or **Any**. A change holds at once, also for an answer that is being written, and **Undo** takes it back. Tick which AI servers a profile may ask, also those of another profile.
- **Settings → Ask AI** has the assistant that answers normally, how long a model stays in this PC's memory, what opens Words to a command, and an example of what is sent.
- **Ask AI** on **Pasted output**: learn what is wrong on a computer you can't reach, and what the person there should run next. The answer reads only what came from that computer, and **Copy to send** copies the command for them. It is gone when the text is gone, unless you add it to an incident or export it; there it is marked as drafted by AI.
- Ask about some lines only: choose them with the mouse or with **Shift** and the arrow keys, in a result on **Sessions** or in pasted text. Nothing else goes along.
- For a long pasted text the answer shows which lines were read, to scale, and opens the text there.
- **Ask AI** gives the same kind of answer about an alert, a failed connect, a script, a runbook step and the lines of a file. A proof opens the event, the log line, the line of the script or the line of the file it quotes, also when the text has moved since. When the line is gone, it says so.
- **Help** says how to set up a local model, how to keep questions on your own network, and what to do when Ask AI doesn't answer.
- See the text an answer is based on, also afterwards. Passwords in it are hidden. When a result is too long, the errors, the start and the end are read, and the answer says how much that was.

#### Changed

- A new profile starts as **Local only**. Your profiles keep what they allowed: **Any**, or **Off** if Ask AI was off there. Claude Code or Codex stays your assistant until you choose another one, and **Reset all settings** no longer changes that.
- Moving a host says when the other profile allows more or less for Ask AI. Deleting a profile lists its AI servers, and they can move along with its hosts.
- **Alt+A** on **Sessions** asks at once when a model on this PC or on your own server answers. A server gets its first question only after you press **Send**; Claude Code and Codex always wait for it, and show the exact text that would go.
- When the one that answers can't be reached, one sentence says so and offers your other local ones. BetterTerminal never changes to another one by itself, and never to Claude Code or Codex.
- **Ask AI** on an incident has two views, **Summary** and **Questions**. Answers there show the lines of the timeline that prove them, and entries you left out of the report are not read.
- The small **Ask AI** window on other pages shows who answers and where the question goes. A local model is asked at once; for Claude Code and Codex the exact text is shown before you press **Send**.
- An answer goes on while you open another page or tab. **Stop** ends it, and the model's work with it.
- The prompt stays free while an answer is written. Commands no longer wait for it.
- Answers in a tab of this PC are listed in **History** after a restart, and open again from there.
- Waiting updates are a **Warning** at most, security updates too, and failed or restarting services are listed above them.
- What a program that ended well wrote on its error output, as `apt install` does, is called **notes** and no longer red errors.

#### Fixed

- Claude Code from its current npm package is found again. It said "Unsupported CLI" before.
- A PowerShell command is no longer marked failed for an error it handled or silenced itself, or for one nobody sees, such as when you set TrustedHosts while Windows Remote Management is stopped. When a silenced error did fail it, the result says what it was.
- A failed command that gave no reason says its exit code and shows its last lines. Before, the headline could blame something that had worked.
- Lines a log marks as errors, such as `FATAL: … No space left on device`, stand out when a command prints them.
- The alert about a service that keeps restarting clears once the service is stable. When that can't be checked, the alert says why.
- When your account can't read a service's journal, the result of **Journal** offers **Run with sudo**.
- The alert about a full disk opens **Metrics** at that disk, and small disks are shown in MB.
- A temporary session whose host asks for the password again shows the question. Before, it was cancelled without a word.
- **Files** asks for a password only for a host whose folder you open. After your saved sign-ins were locked, it asked for every open host, and a question you cancelled came back within a minute. On an SSH host, one cancelled question also kept its files closed until you reconnected. Now **Refresh** asks again.
- A note or a prompt inside a pasted PowerShell table no longer shifts its columns, which could report stopped services as running.
- Setting up a session that stays on its host is faster on some connections: when GitHub sends the PowerShell runtime slowly, the download goes on over a new connection.
- A host that is lost in the moment its tab opens, reconnects or is duplicated always shows as lost, with **Reconnect**, and a screen reader hears it. The tab could stay connected, or opening it failed with an internal message.

#### Security

- Incident reports also hide a password in SQL, or piped into `sudo -S`, that is on another line than the words that give it away.

### 2.0.1 - 2026-12-27

#### Changed

- The name of a host and your account are no longer repeated around a session. The tab names the host, the line under it names the account, and the prompt shows only the folder. On another computer the prompt still names that host, so you can see where a command will run.
- An account is written without its computer when that is the host you are on: `sam` instead of `DESKTOP-1\sam`. Accounts of a domain or another computer keep it, and pointing at the account shows it whole.
- **All hosts** in History names only hosts other than the one in front, without their domain, which leaves more room for what each command found.
- Settings and the report of an incident now say that recognizing passwords can miss some, so read a report before you share it.

#### Fixed

- **Enter** runs the line as you typed it. When you typed fast or the host answered slowly, it could take a suggestion instead, and the next command then landed on the same line.
- **Ctrl+1** to **Ctrl+9** and **Ctrl+Tab** count every tab you see, also one that is still connecting. Before, they passed over it, so what you typed next could go to another host.
- **Connect over SSH**, offered when Windows Remote Management is refused, keeps the account or shared credential you had chosen. When a host takes no password, the message names the account.
- The list of waiting commands no longer hides the end of the result that is running.
- Choosing the page that is already open in the left bar moves the keyboard to that page.
- **Esc** also goes back from **Network map**, **Incidents**, an incident and **Sign-in and keys**.
- The page of an alert about a Linux service names the service's journal where it named Windows' events. In a PowerShell tab on a Linux host, alerts now suggest Linux commands.
- **Files** on a Linux host shows the free space of the file system a folder is really on. A folder kept in memory, such as `/tmp`, no longer shows its free space under `/`.
- On Linux, apt's standing warning about scripts no longer counts as an error on the result. It is still in the text, and apt's real errors still count.
- In a PowerShell tab on another host, a program that ends well but writes notes to its error output, as **git** and **curl** do, is no longer marked as failed.
- A wrong master password is now said plainly when you resume or reconnect, and you can try again. Before, the next question asked for the host's password without a reason. **Type the host's password instead** goes on without opening the saved sign-ins.
- While the saved sign-ins are locked, **Cancel** at their question now holds for all background readings of that host. Before, metrics and each kind of alert asked again one after the other. A new session started in the same tab with a typed password no longer asks for them at all.
- Something you delete in **Files** on this PC no longer goes missing from **Backups and versions** when its record in the Recycle Bin is in use at that moment. It was in the Recycle Bin all the same.
- When a host drops just as you send a command, the result says once that the connection was lost, without a line about a pipe above it.
- Locking the saved sign-ins no longer brings one sign-in question after the other for a Windows host whose password you typed. It is asked for once, with your account filled in, and **Cancel** holds for all background readings. A session that ends with its tab is not asked: connect again to use **Files** and alerts there.

#### Security

- More passwords are recognized and kept out of history, incidents and reports: `PASSWORD '…'` and `IDENTIFIED BY` in SQL, and text piped into `sudo -S`, `chpasswd` or `passwd --stdin`. A report can still show a password that is on another line than the rest of its command.
- The history you already have is checked once for passwords that are recognized now. They are hidden in the command, and the output saved with it is removed. Incidents are not changed.

### 2.0.0 - 2026-12-26

#### Added

- A left bar with the areas of the app: Sessions, Files, Library, Alerts, Incidents and Network map. Each fills the page, and going back leaves everything where it was. Choosing a host's tab opens its session from any of them.
- **History** beside the results lists every command with its outcome in a plain sentence, for one tab or for all hosts. Select a command to see its result again, also after a restart. **Ctrl+R** searches it.
- **Keep** holds up to two results beside a tab while you run other commands. A running one keeps updating, and both are back after a restart.
- **Checks** (**Alt+C**) lists read-only commands for the kind of host you are on: Windows, Linux, a hypervisor or a network device.
- A failed command shows what went wrong in one sentence, the full original text, and at most one suggested command, which only fills the prompt.
- **Alt+Left** and **Alt+Right** (or **Alt+Page Up** and **Alt+Page Down**) step through the results, **Alt+End** returns to the newest, and **Alt+Shift+P** keeps one beside the tab.
- BetterTerminal keeps the CPU, memory, disk, network, drive space and service readings of your hosts for 7 days on this PC. **Metrics** (**Alt+M**) goes back **24 h** and **7 days**, and shows the time nobody was watching as a gap. The alerts a host last had are there again after a restart. Each account you use on a host has its own.
- New read-only checks on Windows: failed logons, new administrator logons, sessions left open for a day or longer, and IIS app pools that crash. On Linux, a service that keeps restarting raises one alert.
- A new local tab opens on a start page: what needs attention on your hosts, sessions left running with their last known problems, your hosts, and first commands. **Resume all** brings the sessions back with one click.
- **Alerts** is a page with every open host, the most urgent first. A row shows why, since when, and the last two hours, and can start a stopped service at once in that host's tab.
- When a service can't start because of something else on the host, such as a full drive, the two alerts are linked. The likely cause is named with the log line or event it comes from.
- An alert opens as a page with its events, log lines and commands in one list, and for a full drive when the space went.
- **Updates and restarts** installs on several hosts at once, with a preview that changes nothing. Nothing starts ticked on a host with an open incident, and nothing restarts by itself.
- Plan a restart for a time you choose. You get a warning when it would hit a scheduled job such as a backup. The plan is kept by the host, also when you close BetterTerminal.
- **Ignored alerts** is a page: change where and how long a rule applies, add a note, and see on which days it hid something.
- **Alerts** says when each check last ran. A check that needs more rights says **Needs admin** instead of looking fine.
- A Windows notification for a new critical alert while BetterTerminal isn't in front. Switch it off in **Settings**, under **Metrics**.
- Compress selected files and folders to zip, tar, tar.gz, gz, tar.bz2 or tar.xz from the Files right-click menu or **Alt+Z**, and extract archives (including 7z and rar) to a new folder (**Alt+X**), here, or into the other pane. Formats a host can't handle are greyed out.
- The transfer queue names each archive stage (an extract reads, unpacks, then places files, so its bar fills once per step), shows how many links were skipped, and disables Pause with an explanation while a WinRM or SSH host runs its own archive tool.
- **Connect to a host** (**Ctrl+Shift+T**) is a page of its own. Your recent hosts, tailnet devices and machines from the network map are in one list, and a host you used before opens with **Enter**. You can also paste an `ssh` or `Enter-PSSession` command.
- A connect shows its five steps as they happen: find it, reach it, check it, sign in, start. When one fails you see which, the original text, and one button that fixes the likely cause, such as the port or way in that does answer.
- **Keep trying until it answers** connects to a host that is restarting as soon as it is back.
- When you connect to a host where a session of yours was left running, **Resume it** is chosen; **Start a new one** is beside it.
- **Sign-in and keys** lists how every host signs in, when it last worked and what needs attention, with the shared credentials, SSH keys and vault on the same page.
- **Host sign-in** is a page about one host. **Test sign-in** makes exactly one real sign-in and leaves open tabs and saved settings alone. Changes are tested before they are saved.
- **Incidents** lists every outage you recorded, with how it ended. Search looks at titles, tickets, hosts, commands, output and notes. It also shows hosts with failed commands that no incident holds, and **Make an incident** turns those into one.
- Each incident has a page of its own: a strip with the commands and the readings of the host, everything that was tried with its result, and the report beside it.
- Commands you ran before you started recording can be added from history. The report marks them as added, not recorded live.
- **Continue recording** goes on with an incident you stopped. The time between is a gap in the report.
- Write how it ended when you stop, add notes afterwards, and correct a note. The first version of a note stays in the record.
- **Leave out** takes an entry out of the report. The report says how many are left out and when they were recorded.
- **Compare with a saved hash** shows whether an incident was changed since you saved its report.
- An incident you no longer need can be deleted. One that is recording can't.
- **Library** fills the page. The items that fit the host you are on come first, with the reason, such as an open alert. A script that only looks and needs no values runs with one click.
- A script has a page of its own: its values with suggestions, the hosts to run it on, what each step does and changes, the source, and its past runs. The run bar shows the command as it will run and names the host.
- Before a script runs, its page says what is in the way: an error in the script, a value that is missing, or a host without administrator rights, with the PowerShell version or module it asks for.
- **Try with WhatIf** shows on the script's page what would change, before anything does. It says when your values have changed since.
- A script you start on a host that is busy waits for its turn there. The other hosts start at once, and you can skip or stop each one.
- A script on several hosts gives one result with a line for each host. **Retry** (**Alt+Shift+T**) runs it again on the hosts that failed and updates their lines. The earlier try can still be read, and an exported report has every host and every try.
- **Past runs** keeps the values of the last 90 days without passwords. **Use values** fills them in again.
- A runbook opens as a page with one step open, and says which steps are already done. A step that only reads counts as done when you ran its command on that host in the last 30 minutes: it shows the result and when, and you can run it again. After a change, only a later result counts.
- Beside the steps you see the services and drives a runbook is about as they are now, its values, and the hosts it runs on. With several hosts, each keeps its own progress.
- **Run all** runs only what is left. You can have it ask before every change, or pause after every step. A check the author put in always stops it, also in a trial.
- A runbook step can be marked as needing administrator rights, in the editor or with `admin=true` in the file. It says so before you start, and doesn't run without them.
- Tag, move, duplicate and rename Library items. Tick several to tag, move or delete them together.
- **Files** shows the free space of every drive on every open host, under **Places**. Before you copy or move, both panes show how much space would be left.
- When files don't fit, **Copy** and **Move** are off and Files names a drive with room. **Try to copy anyway** is under **More**.
- **Pin this folder in Places** keeps a folder in that list.
- Deleting on a remote host asks once, and can **Keep a copy for 30 days**. The box is ticked, except on a drive that is nearly full, and the reason is next to it.
- **Backups and versions** (**Alt+V**) is a page with every saved version and deleted file of all your hosts, also of hosts that aren't connected. See what changed since a version, restore it, put a deleted file back, or save a copy. From a folder of a host, **Alt+V** shows what was deleted there.
- All files that one copy replaced can be restored together.
- The transfer list is kept after a restart. A transfer that stopped because BetterTerminal closed says what it left behind, and **Clean up and retry** removes that and starts again.
- The file viewer explains common SQL Server, Windows and Linux errors in one sentence above the original lines, with how often they happened. **F8** goes to the next error.
- Above a log, a strip shows when it was busy and where the errors are. Click it to go to that time.
- Earlier logs of the same service, such as `ERRORLOG.1`, are listed beside the one you read, and two of them can be compared.
- When your account can't open a folder or file, the page names that account.
- The Library's editor keeps what you haven't saved as a draft on this PC. It is there again after you close the editor or BetterTerminal, or after a crash.
- The editor shows errors and advice while you write a script, runbook or snippet. A script with an error can be saved, and is listed as one that can't run until it is fixed.
- Add and change a script's parameters, and the steps of a runbook, in a form or in the text itself.
- **Compare** shows what your draft changes, line by line, and undoes one change at a time. **Earlier versions** has what a file held before each save or sync.
- When a file changes on disk while you have a draft of it, you choose which version to keep. The other one can still be brought back.
- **Library sources** is a page: every folder, share and Git repository with what it holds, when it was last synced, and what is wrong with one that doesn't answer.
- BetterTerminal looks for new commits in your Git sources every 30 minutes and shows what a sync would change, file by file. No file changes until you choose **Sync**.
- When a file changed here and in Git, you choose between keeping yours as a copy and using only Git's. Yours stays under **Earlier versions** either way.
- Add a Git repository by its address. Git asks for a sign-in in its own window, and BetterTerminal never sees the password.
- **Profiles** is a page: every profile in a row, and for the chosen one its hosts, how each signs in, how much you worked there, and its own settings. Look at another profile without switching to it.
- Move hosts to another profile, one or several at once. A host takes its own password and key along; one on a shared credential asks in the new profile. **Undo** takes it back.
- Add a host to a profile without connecting to it.
- Three settings can differ per profile: how new hosts connect and sign in, whether sessions keep running when BetterTerminal closes, and whether **Ask AI** is allowed.
- **Tailscale** is a page with every device of the tailnet. You turn on the ones you work on.
- A host that is on your office network and in your tailnet is one host with two routes. BetterTerminal tries the office network first, and goes through the tailnet when that doesn't answer.
- **Renew key** renews this PC's Tailscale key while you stay connected. Open tabs, the name and the address stay.
- Signing out of a tailnet names the hosts you can then no longer reach.
- A switch shows its CPU, memory and temperature under its tab, read once a minute with read-only commands while the tab is open and idle. The readings stay out of history, and you can turn them off for each device.
- **Find a machine** in the checks of a switch takes an address, name or MAC address, shows the port it is plugged into, and goes on to the next switch when the port leads there.
- Port, neighbor, MAC, VLAN, spanning tree, power, log and configuration results of switches start with what they mean: which ports have errors, which one is blocked and why.
- Configuration mode is marked on the prompt of a switch, with what you changed and whether it is saved.
- Passwords and keys in a switch configuration are hidden in the result, in copies and in exports until you choose **Show**.
- The log of a switch can be kept beside the session and follows along.
- **Network map** draws each switch port with what is plugged into it, the speed of its link, and the alerts of the hosts you have open. It opens on the device nobody knows.
- **Never scan this device** keeps every scan away from a device, and **Remove from map** takes one off.
- **Follow path** shows the way between two devices with every port on it.
- A Linux service that fails or keeps restarting says why, from its own journal, and what it does now. It is also found while Linux lists it as running between two tries.
- **Follow live** keeps the journal of a Linux service beside the tab while the prompt stays free.
- Open ports on Linux are split into those others can reach and those only the host itself can. A failed `nc -zv` shows where the connection stops, and an error page from `curl` is named in plain words.
- PowerShell typed at a Linux prompt is explained, with the Linux command for it where there is one. Nothing is translated or run by itself.
- On Linux, `apt`, `dnf`, `yum` and `zypper` can ask before they change packages, and you answer inside the result. Before, they ended at their question.
- The hosts of a Hyper-V or Proxmox cluster show their memory with every machine in it. **If a host fails** works out which machines would start again elsewhere and which have no room, and changes nothing.
- The facts line of a cluster names the host you reached, and a host that is paused or down.
- A kept list of virtual machines or hosts reads itself again every 30 seconds.
- **Pasted output** (**Ctrl+Shift+V**) is a page for what someone copied from a computer you can't reach. It lists the results by computer, with the text each one was read from beside it. Paste more with **Ctrl+V** and what belongs to the same computer joins it. Each profile keeps its own, and it is gone when the app closes.
- **Copy to send** on a pasted result copies the next command for the person at that computer. Its answer carries the name of the computer, so it lands in the right place when you paste it.
- Pasted text can be corrected and read again. Without a prompt line you can type the command and name the computer. The page says when a console window cut names off, and copies a command that gives them in full.
- Pasted results can be added to an incident, kept beside a session and exported, always marked as pasted.
- **Save the offline reader** saves one HTML file that reads pasted output in any browser, without BetterTerminal and without a network.
- **Settings** is a page. Find a setting by its name or by what you would call it, see only what you changed, and put one or all of them back.
- Choose how long command history is kept: 30 days, 90 days, 1 year, or until 50,000 commands as before. A shorter time says how many commands it deletes before it does. Incidents keep theirs.
- **Delete history** removes every saved command of a profile, after asking.
- Settings lists what leaves this PC and when, and shows what an assistant would get about your newest result.
- **About and updates** is a page with the notes of every release, also without a network, and a search through all of them.
- **Install when I close** installs a downloaded update after you close the window. **Restart to update** first says what goes on and what stops.
- **Module packs** is a page. A running install can be stopped and leaves the pack as it was, and one that waits can be taken out. It names the commands a pack adds, what it is good for, and what a removal frees.
- **Nudges and wait game** is a page: read every message, hide single ones, and see when the next one comes or what holds it back.
- **Keyboard shortcuts** (**F1**) lists every shortcut by task and shows them on a keyboard in your layout. Find one by pressing its keys, copy the list or print it.
- **Help** has answers inside the app, also without a network. Paste the message you saw to find one. A connect that just failed is at the top with its host filled in.
- Feedback about the app can be sent from **Help** with images and commands. You see everything that goes along, and names of hosts and accounts are pointed out.
- **Help** and **About and updates** show the last lines of the app's log and open it.

#### Changed

- BetterTerminal has a new design. Each area is a page of its own, reached from the left bar, and the newest result has the most room. Your hosts, sign-ins, history, Library and network maps stay.
- Console output pasted into an empty prompt opens **Pasted output** instead of becoming results of the tab in front. **Paste as text** still puts it in the prompt.
- The Network map is a page with a map, tables of devices, services and connections, and what changed since the scan before. Scanning, exporting and editing moved with it. Existing maps open with their devices, notes and connections.
- A map of another network can be read but no longer scanned from here.
- A recording keeps only the hosts you choose. It starts with the tab in front, and you can change the hosts while it runs. Before, it kept the commands of every tab.
- **Alt+R** asks for a title and the hosts before it records, and for how it ended before it stops. The two forms open over any page.
- Incident reports hide the passwords they recognize. Switch **Hide passwords** off to write them as they were printed. The incident itself always keeps the output as it was.
- The incident report starts with how it ended, and puts everything that happened in one table with the output below it.
- Running a script shows its result in Sessions. Before, the Library stayed in front.
- Retrying a script adds to its result. Before, each retry made a result of its own. History and incident reports still count every try.
- The settings of **Run all** are beside the steps. The sheet that opened first is gone. Steps you did, skipped or answered are left out, instead of asking for a step to start at.
- Changing a value of a runbook opens the steps that used it again.
- The items of a share or folder that doesn't answer stay in the Library, marked as not reachable. Before, they disappeared.
- **Sync now** only brings in changes, and never merges, commits or pushes. It works with changed files in the folder too, which used to stop it.
- **Suggested for this host** is no longer a list of its own in the Library: what fits the host is on top. **4** shows every kind of item.
- Sessions replaces both the Dashboard and the Timeline. The newest result is open, earlier ones are one line each, and a command that finishes while you look back no longer moves the page.
- Results for virtual machines, hosts, storage, checkpoints and networks start with what needs attention, on every hypervisor. The full details are behind a line that opens.
- When a Linux command needs your sudo password, it asks in its own result instead of in a dialog over the page.
- Disks on Linux are listed fullest first, with memory-only and snap mounts behind one line.
- Starting a service or a virtual machine, or restarting a service that is down, runs at once from a result. Stopping, restarting something that runs, moving and deleting fill the prompt and wait for Enter.
- The alerts of a host that stops answering stay in the list with **Not checked since**, instead of looking current.
- An ignored alert comes back when it gets worse, for example from a warning to critical.
- The charts open in the right column (**Alt+M**). The host line keeps small ones in view.
- New colours in both themes, and the Geist typefaces, which come with the app.
- The clipboard, vault, network map, theme and help buttons moved from the title bar to the left bar and Search.
- When a host shows a different SSH key, you can trust the new one from Connect or Host sign-in after comparing both fingerprints and ticking that you did. Before, you had to edit `known_hosts` by hand. **Enter** never trusts a key.
- A host's saved password can be replaced or deleted, and is never shown.
- Forgetting a host takes its key and sudo rule off the host first. If the host can't be reached, nothing changes, and you can choose to forget it only on this PC.
- Connecting asks for the account and password only after the host has answered and was checked.
- A move between hosts or drives deletes the original only after the copy was read back and is the same. A copy that differs is removed and the original stays.
- Moving within one drive takes effect at once.
- Restoring a version saves the current file first, and **Undo** puts it back.
- The file viewer has a list of open files, headings, problems and bookmarks on the left. Bookmarks stay after a restart.
- **Compress** can save the archive in the folder of the other pane.
- Files opens with both panes where you left them, for each profile. When a host is lost its last list stays, marked with the time it was read.
- An update no longer opens a dialog over your work. After it is installed, **About and updates** opens once and names the sessions that wait on their hosts.
- Module packs don't update by themselves. BetterTerminal looks once a day and says when one is ready.
- **Esc** goes back from Settings and its pages to where you came from.
- Switching profile swaps the tabs: you see only those of the current profile. The tabs of the other profile stay connected and their commands run on. Each profile has its own tab of this PC, with its own results and open files; it opens the first time you switch to that profile.
- Only the Tailscale devices you turn on are hosts in the rest of the app. Devices you connected to before are turned on.
- A profile's color is one of six. A profile that had another color gets the nearest one.
- Deleting a profile can end its saved sessions and move its hosts to another profile first.
- The SNMP credentials for network scans are each profile's own, like its other sign-ins. The ones you saved before are in your first profile. A network map itself is the same in every profile.
- A recording holds only what ran in its own profile. A command or runbook that runs or waits stays in the history and recording of the profile you started it in, also when you switch meanwhile. Where **Ask AI** is off for a profile, its commands and recordings can't be asked about from another profile either.

#### Fixed

- The machines of a host that doesn't answer are shown as not known. They could look stopped.
- The window keeps answering while hosts connect, commands run or many remote tabs are open. Search could stay on "Searching", or the start page on "Checking…", for a minute or longer, most of all on a busy PC.
- Deduplicated files, and files that Azure File Sync or OneDrive keeps elsewhere, are treated as the real files they are in Files. They were taken for links, so they couldn't be copied, and were deleted without the copy you asked for.
- A link to a folder that isn't empty can be deleted on its own. What it points to stays.
- Installing Windows updates on another host no longer stops now and then with "status.json does not exist" while Windows goes on installing.
- The details of a service with its own log file open on hosts with Windows PowerShell 5.1. They never arrived, and held up the other checks of that host.
- Two machines with the same computer name are told apart in Alerts and Updates by the name you connected to.
- After a restart from the updates page, the tab goes on in a new session as soon as the host is back.
- A command that asks several questions takes an answer to each. The second one couldn't be answered, so the command waited until it was stopped.
- When a wrong master password stops a reconnect, the message says so, and that the vault stayed locked.
- An SSH alias (`Host` in your SSH config) for a second account on a machine signs in as that account.
- `CORP\ops` typed for a host is no longer taken for the host's own `ops`: it signs in with its own password, and saving that leaves the one of `ops` alone.
- File actions chosen from the command palette (for example Properties, Compress or Extract) now act on the active Files pane. They did nothing before, because the palette was still closing when the action ran.
- A session that its host ends right after it opens now shows that the connection was lost. The tab could stay connected with a command that never finished, and lost commands could say "Running now". A command that can no longer run, because its session is gone, says so.
- When a session you entered with `Enter-PSSession` ends, a local tab goes back to its own session. It was marked as lost, and the first local tab could then not be closed. A network device that drops while it connects is no longer reported as cancelled.
- Clicking one of BetterTerminal's Windows notifications shows its window also when Windows keeps another app in front. It stayed hidden behind that app.
- A command you run right after connecting, while the app still reads details of the host, waits for its turn. Now and then the next one was refused with "The session is busy".
- A command you resumed on a WinRM host keeps its place in History when the connection drops before it ends, and says that the connection was lost.
- A runbook step that was running when the app closed or the connection dropped says that it was cut off, and is not taken for done.
- Messages about a closed tab say that its History is kept, not its timeline.
- Time you spend unlocking the vault no longer counts against the time a host has to answer.
- `{{Host}}` in a runbook is the machine's own name. On the local tab it said "localhost", and in a command it was refused unless the author had declared it.
- **Ctrl+=** and **Ctrl+-** in the file viewer change the text size of the file, as its buttons say. They changed the zoom of the whole app.
- The list of shortcuts showed keys that did nothing and left out others.

#### Removed

- Choosing between **Current tab** and **Pick hosts** for a script. Tick the hosts on the script's page instead.
- Moving, resizing, zooming and rewinding dashboard tiles, the Timeline view, the choice of side for the alerts, docking the file viewer, and the one-row metrics strip.
- The New session dialog and the sign-in dialogs. The new pages do everything they did.

#### Security

- A password typed for a script is never written to history, past runs, reports or the command shown. That includes plain text values and lists whose name says they are a password or token, which are also masked while you type.
- Extracting refuses archives with entries that escape the destination folder, absolute or unsafe names, device entries, or a suspicious size or entry count, before anything is written. Links inside archives are always skipped, and password-protected archives are refused with a clear message.

### 1.24.0 - 2026-12-20

#### Added

- Pin a result in place, drag its edges to resize it, or move it beside another result. Release one tile or all of them to resume automatic placement.
- Rewind a tab from **History**, zoom a result, or promote it to the main area. Rewinding keeps live output running.
- Select commands from **History** and preview, copy or save an HTML, Markdown or text report without recording an incident.

#### Changed

- Dashboard is the default session view. Choose **Settings → Appearance → Session view → Timeline** to keep using a scrolling column of cards.
- Dark and light themes use coral for selections and held tiles. Failures have a separate colour and status symbol.

#### Fixed

- Report exports now wait for you to finish using Save As, even if you leave the dialog open for more than 30 seconds.

### 1.23.0 - 2026-12-19

#### Added

- Use **Clear view (keep history)** in the command palette to hide finished commands. **Show cleared commands** brings them back.
- Filter a table and copy just the matching rows with their headers, or copy all rows. The full-output button tells you when it ignores the filter.
- **Stop and hold queue** stops the running command and keeps queued work paused until you resume it.

#### Fixed

- Running several PowerShell commands together keeps their individual views and puts warnings between the results they describe. File listings and volume charts keep their own headings.
- Pings to different targets no longer share misleading loss statistics. When native output cannot be separated reliably, the card keeps the complete text, including later commands’ output.
- History uses the original session when it is open. If it has closed, you can check the proposed host, account and folder before running. Inserting a command asks before replacing a draft in the destination tab. Pressing Enter immediately after insertion runs the command you see.
- Tabs, History and multi-host script results distinguish connections to machines with the same name. Setting up an SSH key keeps the original WinRM tab identifiable.
- Stopping a recording with an unfinished note lets you save it to that recording, discard it or keep editing. The note cannot carry over to the next recording.
- Returning to a tab restores the answer field for a waiting question. Dismissing Stop in a runbook returns focus to its manual step so Space works again.
- History recall and command cards skip commands withheld for privacy. Pasting into a draft keeps console-like text in your script.
- PowerShell launched with interactive startup options such as `pwsh -NoProfile` opens in a terminal that accepts keystrokes.
- The prompt explains how to stop with a draft, clear the view and close a tab when you use Ctrl+C, `cls` or `exit`.
- Table filters match values shared by every row.
- The script picker explains when no host is selected. New scripts keep the filename shown in the preview when you enter the `.ps1` extension.
- Pasting a WinRM host with a port offers to move the port into its own field before connecting.
- Compact transfer summaries count cancelled transfers, and Find keeps the last matching line fully visible in the file viewer.
- Notifications leave dialog buttons accessible even in small windows. Errors stay visible in the active dialog.

### 1.22.2 - 2026-12-16

#### Changed

- If you use v1.22.0 or earlier, verify and install this version manually once. It trusts the new signing keys and can check for future updates automatically.
- Updated the bundled PowerShell engine and the session helper to 7.6.11.

#### Fixed

- Stopping a command or closing the app after the Windows clock moves backward no longer mistakes older, unrelated processes for child processes.
- Opening several local tabs at once could leave Windows Update commands unavailable and prevent a tab from opening.
- Incident recordings now count fast commands on persistent SSH tabs even when the host clock differs from this PC’s clock.
- A restored network scan card no longer repeats the scan level in its scope.
- Closing a Windows tab while its readings are still loading no longer leaves a PowerShell session open on that computer.
- Stop on a persistent SSH tab now stops the rest of the line, even when a command handles Ctrl+C and exits cleanly.
- In a wide window, the Activity button’s label no longer overlaps the Alerts button.
- Closing BetterTerminal while running as administrator could, in rare cases, end your Windows session and close other apps.
- BetterTerminal could occasionally close without warning while checking this PC’s certificates for alerts.

#### Security

- Updated a bundled networking library to fix a published security advisory.

### 1.22.0 - 2026-11-25

#### Added

- Connect to your devices over the internet with Tailscale, built into BetterTerminal. Sign in from Settings → Tailscale: Tailscale's page opens in your browser, so Google, Microsoft, GitHub and your company's sign-in work, or paste an auth key your tailnet hands out. Nothing else needs installing, and only BetterTerminal's own connections use the tailnet; the rest of the PC isn't affected.
- The connect dialog lists your tailnet's devices, online first, with their tailnet address, when offline ones were last seen, and which run Tailscale SSH. Pick one and BetterTerminal chooses SSH for Linux and macOS or WinRM for Windows. Names in your tailnet and 100.x addresses go through it on their own; for anything else, such as a NAS behind your homelab's subnet router, tick Through the tailnet.
- Devices running Tailscale SSH sign you in with your tailnet identity, with no password or key to set up. SSH and WinRM hosts work as before, with host keys and saved sign-ins kept under the device's own name.
- Profiles, to keep Personal and Business apart. Each profile has its own Tailscale account, saved hosts, sign-ins, saved passwords, shared credentials, command history and incidents; settings, the library and runbooks are shared. Switch from the title bar or Settings → Profiles. Tabs keep running when you switch, show their profile's color, and both profiles' tailnets can be connected at the same time. Everything you had before becomes the Personal profile.
- Tailscale options per profile: use subnet routes (on by default), a custom control server for Headscale, and whether to send Tailscale's client logs to Tailscale (off by default; some business tailnets require it). BetterTerminal warns before this PC's Tailscale key expires and when a tailnet needs you to sign in again.
- When Tailscale's servers can't be reached, for example behind a firewall or web filter that blocks them, Settings says so instead of waiting.
- Settings → Module packs now has a Windows RSAT section listing Active Directory, Group Policy, DNS Server and DHCP Server tools, whether each is installed on this PC, and an Install with Windows button. Before, RSAT was only offered after one of its commands failed. Windows asks for an administrator's permission first.
- Network map: a map of everything this PC can see about a network, built up through the layers from link speeds, VLANs and switch ports to subnets, open ports, certificates and published services. Open it with Ctrl+Shift+M. Scans run at three levels you choose: Look reads only this PC; Ask around finds devices on the subnets you tick; Probe also checks ports, greetings and TLS certificates, after you confirm the targets each time. Large, public, VPN and Public-network scopes need an explicit confirmation.
- Cards you run in any tab add to the map automatically: neighbours, MAC and ARP tables, VLANs, spanning tree, ports and routes from network devices, virtual switches and VMs from hypervisors, and this PC's network commands. You can turn this off per map.
- A network scan can sign in on its own to devices that already have a saved SSH sign-in, read them with read-only commands and sign out, without ever asking for anything. Devices it couldn't read are listed with the reason. It can also read devices over SNMP v2c or v3 with credentials you save in the vault.
- Each scan leaves a card on the timeline with its layers, counts, what changed and everything it read or signed in to, and shows in Activity with Stop.
- In the map: topology by cabling or subnets, an outline, device and service tables, flows with an A-to-B path trace, changes between scans, and every fact's source and certainty. Rename devices, add notes and tags, and merge duplicates. Export as SVG, PNG, draw.io, Mermaid, JSON or CSV, with addresses and names redacted by default.

### 1.21.0 - 2026-11-24

#### Added

- Install, hide and show updates, and restart this PC, without running BetterTerminal as administrator. On this PC's tab, those buttons now queue the change in a new Admin changes list in the updates alert. Review and run shows the exact command, and Windows asks for an administrator once for the whole list. Nothing of BetterTerminal's runs as administrator: the command is Windows' own PowerShell, shown in full under Show more details in Windows' prompt, so you can check it there before you say yes. This works when that prompt asks for a separate administrator account.
- Each queued update is changed only at the version you queued. If Windows Update replaces it before the run, it is left alone and the list says so. Afterwards, the result of each change is read back from Windows Update itself.
- Restart as administrator, for work on this PC that needs the whole app elevated: press Ctrl+K and search for it. BetterTerminal asks first if closing would stop running work, and declining the Windows prompt leaves everything as it was. On a standard Windows account it says first that the new window runs as the administrator account, with that account's own settings, history, saved hosts and vault.
- Hide optional updates you don't want. Each optional update has a Hide button, which hides it in Windows Update itself (as Microsoft's "Show or hide updates" tool does), so Windows and BetterTerminal stop offering it. Hidden updates are listed in a collapsed Hidden group with a Show button to offer them again. Hiding needs an administrator: on this PC it joins the Admin changes list; on a remote host BetterTerminal makes the change through a one-off SYSTEM task, as installs do.

#### Fixed

- On a Windows host connected over WinRM, the pending updates list now updates after you install or hide updates. It used to keep showing the list from the first check.
- Starting BetterTerminal normally while a copy runs as administrator under the same Windows account now says so, instead of failing to start.

### 1.20.0 - 2026-11-21

#### Added

- VMware PowerCLI is a module pack. Type `Connect-VIServer` (or any PowerCLI command) and BetterTerminal offers to install it, or install it in Settings › Module packs. It loads in the tab after Windows' own modules, so on a Hyper-V PC `Get-VM` and `Get-VMHost` stay Hyper-V's until you connect to vCenter or ESXi. Installing it downloads about 410 MB from PSGallery.
- When `Connect-VIServer` fails on a self-signed certificate, the card offers the command again with PowerCLI asking whether to trust the certificate, for this session only.
- `Get-VMHostNetworkAdapter` (PowerCLI) shows the host's physical NICs with link speed and duplex, and its VMkernel adapters with port group, address, MTU and the traffic each carries (Management, vMotion, vSAN and more).
- Choose how often a host's metrics are read: click the rate on the metric strip and pick Auto, every 1 s, every 5 s or Off. The choice is saved for that host. Hovering the rate, or the graphs, says how often readings come and why, for example "Every 250 ms · auto", "slowed: host busy" or "hidden tab".
- Command suggestions open as soon as you type one letter of a command, in PowerShell and bash tabs. Each command has a short description, and the list is grouped into the commands you ran recently in this tab, BetterTerminal's own commands, PowerShell commands, module pack commands, aliases and programs. Press → at the end of the line or F1 to see the command's syntax and where it comes from; the app remembers whether you left this open.
- Your recent and most-used commands are listed first, so a single letter finds commands such as Get-Service instead of rarely used ones.

#### Changed

- Settings › Microsoft 365 is now Settings › Module packs, with Microsoft 365, VMware and Windows groups.
- The metric strip scrolls smoothly and reacts faster. The local PC and Linux hosts over SSH are read every 250 ms, and Windows hosts over WinRM every 1 s. On Auto the rate slows down when the host is busy, or when reading costs the host more than half a percent of one CPU core (one percent over PowerShell remoting, where each reading has a fixed remoting cost). Each new reading glides in and the line still ends at the last real reading: nothing is guessed between readings. With reduced motion turned on in Windows, the strip updates in steps as before.
- Reading metrics costs your hosts less. A Linux host runs one light loop with no new process per reading, and a Windows host runs one long-running remote command instead of a new remote command with five WMI queries every second. On the test hosts that cut the collector's CPU use by about three quarters, even when reading four times as often.
- The rate adapts so it never overloads a host. It slows down when readings come in late, when the host's CPU is already high, when reading would cost the host more than a sliver of a core, or when the host throttles requests. Tabs you are not looking at are read every 2 s, and every tab every 5 s while the window is minimized. Alerts still arrive as before.
- After a failed sign-in the strip stops reading that host instead of retrying, so it cannot lock the account or trip SSH login limits. Pick a rate to try again.
- On XCP-ng the strip is labelled dom0 and, where xentop is available, shows the whole host's CPU. On a Nutanix controller VM it is labelled CVM, because the readings are the CVM's, not the host's.
- When the suggestion list opens by itself, Enter runs exactly what you typed unless you move the highlight with the arrow keys. Tab takes the highlighted command, and Esc hides the list until your next command. Network devices still complete on Tab only.

#### Fixed

- The metric strip no longer shows readings it did not take. When samples are missing (a dropped connection, a reconnect, a failed reading) the line breaks instead of being drawn straight across the gap, and the crosshair shows "—" inside a gap. A value the host did not report, such as the first CPU or network reading before there is anything to compare it with, or a counter that failed, shows as "not reported" instead of 0%, and a lane with no readings in range says so instead of drawing a flat line.
- Commands whose end was never seen (the connection dropped or the app closed while they ran) say "exit code unknown" on their card, in Activity, the tray and notifications, rather than implying success. A command that could not be started or confirmed no longer reports a made-up exit code 1 and 0 ms.
- Cards say "not reported" for values the output did not include instead of showing 0, 0 B or "No errors": Linux free, vmstat, df, ss -s, iotop and sorted ps, Get-Partition sizes, Get-NetAdapterStatistics error counters, Get-Process and tasklist memory, and network device session tables.
- Stopping a process from a process card or from "Using CPU now"/"Using memory" can no longer end a different program that later got the same process ID. The inserted command first checks that the process still has the start time the list showed; if the process has exited or its ID now belongs to another process, it stops nothing and says so. Where the start time isn't known (for example `ps aux` output), the menu says the stop is not verified.
- On Linux hosts over SSH, the Top consumers row actions insert `kill` and `ps` instead of PowerShell's `Stop-Process` and `Get-Process`.
- When you stop a running command, a process whose ID was reused in the moment the app looks for the command's child processes is no longer counted as one of them.
- Hyper-V cards fill in their extra details (VM vCPU and memory, VM counts on the host card, disk sizes and checkpoint chains, switches and adapters) on PCs that also have VMware PowerCLI installed. PowerCLI's Get-VM and Get-VMHost used to take over and fail with "You are not currently connected to any servers", leaving those fields empty. The Start, Stop, Checkpoint and other commands the cards insert now name the Hyper-V module too, so they run Hyper-V's cmdlets, and a typed `Hyper-V\Get-VM` gets the Hyper-V card.
- PowerCLI's `Get-VMHost` no longer hangs, and Stop works on it again. A property BetterTerminal read for the card made PowerCLI print a warning, and the two waited on each other.
- vSphere cards no longer show deprecation warnings your command never caused, such as "The 'State' property of VMHost type is deprecated" on `Get-VMHost` or "'Version' … is deprecated" on `Get-VM`.
- vSphere cards fill in their extra details reliably. When a card asked for several details at once, all but the first failed with "You are not currently connected to any servers"; they also work while another command runs.
- vSphere cards name PowerCLI's module in their background lookups too, so a Hyper-V module loaded later in the same tab can't take them over.
- vSphere lists keep every row complete: `Get-VM`, `Get-HardDisk`, `Get-NetworkAdapter`, `Get-Snapshot`, `Get-VirtualPortGroup` and `Get-Task` no longer drop values after the first row ("2 of 3 rows have missing values", disks and NICs without their VM).
- The `Connect-VIServer` card hides `SessionId`, which is the vSphere session cookie. A numeric session ID, as in `Get-Process`, is still shown.
- A standalone ESXi host is no longer called a "cluster host".
- A VM's power state, VMware Tools status and snapshot memory state read correctly on vSphere detail cards. `Get-View` showed "state not printed" and a stray "3".
- The VM list no longer shows a "Tags" column reading "vm" for every VM: a VM's folder is shown only when it isn't the default one. Beside "snapshots > 6 months", the second tile now reads "7 days – 6 months".
- A powered-off VM's network adapters are no longer flagged as disconnected.
- Snapshot groups show VM names as they are, not in capitals. Memory on a stopped vSphere VM reads "configured", not "startup".
- Task durations from 1 ms to a second show in milliseconds instead of "0 s".
- The event strip's time axis uses local dates, and adds the time of day when the events span under four days. vSphere events no longer show "ID 0".

### 1.19.0 - 2026-11-19

#### Added

- Light theme. Choose System, Dark or Light in Settings › Appearance or from the command palette. System follows Windows as it changes, the choice is remembered, and the window opens in the right colours with no flash.
- A search field in the title bar opens the command palette (Ctrl+K).
- Reconnect a dropped remote session without losing its timeline. The attempt can be cancelled, sign-in prompts appear again when they are needed, and a failure says why and offers a retry.
- Persistent sessions pick up where they stopped. After you close the app during a remote runbook step, reopening it recovers the step's output and result, and the run continues without running anything twice. A Resume button in the tab row shows sessions that are waiting.
- Sign in to the same host as a second account: type `account@host`, or change the user in the WinRM password prompt. Each account keeps its own sign-in settings, recent-host row and labelled tabs.
- Remove a command from history in Ctrl+R (Shift+Del or the footer button, with a confirmation). It is deleted from disk, on every host.
- Alt+End jumps to the latest command and follows it again, like the "N new" pill.
- A new tab suggests commands that work on its host, plus connecting, pasting output, searching and the shortcut sheet.
- After a restart, interrupted file transfers are listed with their source, their destination and the partial file that may be left behind, with how to clean up and retry. The notice names hosts plainly, keeps work that never started apart from files to remove, and stops returning once you have dealt with them.
- Screen readers hear status changes without losing their place: commands finishing or failing (with the exit code and first error), a prompt's question, a queued command starting, connections dropping, reconnecting and coming back, transfers, incident recording, and new commands below the visible timeline.
- Session and file tabs work fully from the keyboard: arrow keys move between tabs, Delete closes, and Shift+F10 opens the menu. Shift+F10 also opens the item menu in Library and Files lists and on recent hosts in New session.
- "Manage sessions" is in the command palette. History (Ctrl+R) says when it is showing only this host's commands and how to search all hosts, and an empty timeline after a restart points to it.
- The shortcut sheet (F1) includes the keys for the panel you are in, and the user guide covers local tabs, queues, side shells, history removal and native terminal input.

#### Changed

- The health row is one line by default. A metric that is changing or in a warning state shows a live line; Alt+M, a click or the palette opens the full graphs, in any window size. If you chose the full graphs before, they stay.
- New session checks the host name and port before it asks for a password, and every connection failure says what went wrong and what to do in one sentence, with the original error under Details.
- After a first connect the tab is ready right away: no sign-in dialog follows. BetterTerminal asks for the password each time until you choose otherwise, and a note in the tab offers to remember it or set up a key.
- The user guide and troubleshooting pages describe connecting, sign-in settings, persistent sessions and Resume as they work now.
- Every open session is visible or one click away at any window size and at zoom up to 200%. A "+N" control lists the tabs that don't fit, the active tab always stays in view, and the title bar takes two rows before tabs would disappear.
- Panels get more room in short windows: while a panel is open the health row folds away, and the prompt too below 600 px of height.
- An empty Library explains what scripts, runbooks and snippets are for and offers New and Add a source; a search with no results offers to clear it. A script's target and parameters sit right under its Run controls.
- The timeline's Run all card answers a paused run itself (retry, skip, continue, abort, done), by button or key, without opening the runbook. Files in a one-pane layout says how to reach the other pane (Tab and Shift+Tab), in the panel and in the shortcut list.
- Result cards have a one-line header: status, duration, Visual/Text, Copy and Insert, with the other actions in a More menu.
- Long results stay responsive. The palette, typing and tab switches keep working while a 5,000-item listing or an event-log query with thousands of events streams, and the tab stays light once it has loaded.
- Large plain-text output arrives up to 15 times faster. `1..200000` in a local tab now takes about 2–3 s instead of about 40 s, and `seq 1 200000` over SSH about 3 s instead of about 22 s. Long lines, coloured output and fast error output stream much faster too, and memory use while they arrive is far lower.
- Tabs with hundreds of commands scroll and switch smoothly and use much less memory. Cards far off screen give back their output and draw it again before you reach them, and what you did in a card is kept.
- Long text output says how many lines exist and how many are shown, opens on its real first lines, and loads every line from history on request. If history has no copy, it says so.
- Large file listings on a WinRM tab finish in seconds instead of over a minute: `Get-ChildItem C:\Windows\System32` took about 80 seconds on a quiet PC and now takes about 7. A card that is still receiving shows how many rows or lines have arrived.
- The first command on a new remote tab is fast: about a quarter of a second on WinRM and well under a tenth on SSH on a quiet PC, where it could take one to two seconds.
- A result taller than the window is shown from its start, with its command line at the top.
- The app loads less code at start-up; network-device, hypervisor, Linux and terminal cards and the Library, Files, viewer and runbook panels load in the background.
- Text is easier to read: nothing in the app is smaller than 11px, and labels and running text start at 12px. Buttons, fields, toggles and list rows share one look, meters and bars have visible tracks, and toolbar buttons show their names on wide windows.
- Tables and lists of rows are one Tab stop each, on the row. Up and Down move between rows (Home, End, Page Up and Page Down too), Left and Right reach a row's buttons, and Enter does its main action. This works with a screen reader running.
- Focus rings are clearer, disabled controls look disabled, small controls have 24px targets, and text, charts and status badges meet contrast in both themes.
- Every dialog holds the keyboard: the app behind it is inactive and hidden from screen readers, Esc closes it from anywhere, and focus returns to where you were.
- Closing the app or a tab asks first while commands, queued work, transfers, runbooks or an incident recording are active, or while the Library has unsaved edits. The same applies when Windows signs out or shuts down (the sign-out is held and the app asks) and before an update closes the app. Closing the app also lists temporary remote sessions that will end, as closing their tab does.
- Stop reports Stopped only after the command and every process it started have ended.
- Runbook runs keep the version they started with across edits, restarts, renames and deletion. The notebook shows what changed and can start over from the current file.
- Files: folder copies to and from Linux hosts are about four times faster, large WinRM folders list about eight times faster, and a slow folder shows that it is loading.
- Update checks explain themselves. A newer local build, an older release on the feed, out-of-date update information, a wrong PC date or time, an unreachable update server and a missing module catalog each get a plain message. A copy on the latest version stays "up to date" however long it has been since a release.
- Failure notices name what failed, and a card whose visual cannot be drawn offers a retry and its raw output.
- Incident reports word versions, durations and command results more clearly. Host summaries, the notebook and the export agree on step counts, and the export names the runbook version that ran.
- Streaming command output updates in batches, finished cards avoid repeated visual work, and inactive timelines pause ordinary presentation updates while commands continue running.
- Idle delivery queues stop their recurring timers. Local metric device discovery is cached briefly, and idle persistent helpers poll less often while waking promptly for new commands.
- Narrow windows show the execution host and account beside the command prompt. Connection buttons name their destination; a partial host name no longer silently selects a recent host. Invalid ports explain how to correct them.
- Settings keep every category visible in narrow windows, and segmented radio controls support arrow keys with one keyboard tab stop per group.
- Closed sessions release their retained command, alert, AI and file-viewer data. Pasted cards use the same completed-card retention limit; followed files switch to paged reading above 4 MiB with an explicit notice.

#### Fixed

- Runbook placeholders named Ticket or Drive accept any value. Their usual format is shown as a hint instead of silently refusing values such as INC-6 or a Jira key.
- After a dropped connection, temporary SSH helpers and metric checks end on the host within about a minute instead of running on; persistent sessions keep running as before.
- WinRM tabs to the same host and account share their metrics, alerts and Files connections, so each tab opens fewer shells on the host (three tabs: 7 instead of 12).
- A command that cannot start shows a card with the error and what to do next, on every kind of tab, instead of nothing.
- Copies and downloads keep the source file's modified time, and its creation time where the host supports it. If a host does not allow it, the copy still completes and says so.
- Runbook Run all no longer stops with "Missing placeholder" for a placeholder that is only mentioned in the text or only used by steps before the start step. If a step still needs a value, the sheet names it and opens a field for it.
- A command typed while a new tab is still connecting waits and runs in that tab once it connects. If the connection fails or is cancelled, a message names the commands that didn't run. Text typed but not yet sent is kept.
- Bash errors read "bash: …" instead of "/dev/fd/9: line 1: …", and a missing session's error says what to do next.
- The runbook header moves to the next step as steps finish and shows when every step has run.
- Card prompts and the empty timeline write a host name the same way as its tab, multi-host rows keep host names whole, and parameter names are no longer cut off when there is room.
- Closing a persistent tab says its session keeps running on the host and offers End session. Ctrl+W on the first local tab explains why it stays open.
- A program that prints part of a line and then waits shows that text after a moment, with a note that it may be waiting for input and a way to rerun it in terminal mode. choice opens in terminal mode, so its question can be answered.
- Ask AI explains that it can't use pasted output, instead of failing with a Try again that can't work.
- Ask AI masks more kinds of secrets before anything is sent, including bearer tokens, passwords on command lines, URLs with credentials and private keys.
- SSH hosts that only accept keys connect without an extra confirmation when a key is already configured for them.
- PowerShell text with curly quotes (‘ ’) is quoted correctly when the app builds commands from it.
- In Files, F5, F6 and the other pane actions act on the pane that has keyboard focus, not the one clicked last.
- The tab strip uses the free title-bar width and shortens host names before hiding tabs, so five tabs fit at 1440 px and 1920 px.
- Closing the tab in front selects the tab next to it instead of the first tab.
- Notifications stay while you hover over or focus them, and a notification with a button such as Undo lasts at least 10 seconds.
- The Alerts drawer sits beside the timeline, Files and the prompt instead of covering them in windows 1024 px and wider, and a Library run's result card appears above the Library panel.
- The Library host picker has larger rows that are easier to click.
- A command resumed after reconnecting says its output arrived after the reconnect, instead of keeping a "Receiving…" line.
- Search finds the commands you ran, your tabs and hosts, Library scripts and actions, grouped, with actions last. The title-bar button opens it.
- "Not shown" on a healthy result is a quiet line; amber is kept for rows that were really lost.
- Account and task names are never cut down to a letter, and long paths, commands and host names are shortened in the middle so the file name or destination stays visible.
- Critical alerts use a coral red that is clearly different from the brand pink, charts use neutral data colours, and every disk card uses the same fullness scale.
- Errors look the same on local, WinRM and SSH tabs, and the badge says how many errors there are.
- Sizes, dates, ages and durations each use one format throughout the app.
- Percent bars, such as CPU and memory in ps aux, are drawn against 100 %.
- Many objects with the same properties show as a table, and the CSV viewer sizes columns to their content and right-aligns numbers.
- The metrics strip has one time-range control, flat lanes say "steady", and the network value shows its unit.
- Finished commands leave the tray above the prompt after two minutes; they stay in Activity until you look at them.
- Stop after warns that disconnecting a persistent session cancels its deadline, and announces Stopped only after the engine confirms it.
- Commands recovered after a reconnect show their final result in History, and History entries left unfinished by earlier versions are repaired.
- Activity's Stop all no longer counts commands that are already stopping. Once everything is stopping it says "Stopping…" and pressing it again does nothing.
- Run all remembers the hosts you picked for each runbook, including after a restart, and names any saved host it left out because it is no longer available.
- The arrows in the Sessions dialog line up in one column whether or not a row has End…, at any window size or zoom.
- Sign-in and keys is as wide as its content needs instead of a fixed 820 px.
- Tab completion no longer replaces text in a command you have changed since pressing Tab.
- SSH tab completion works after quoted or escaped spaces, for files, directories (cd, pushd) and variables.
- Large CSV and binary previews say where they stop and let you read the rest.
- Find in a CSV preview reveals the matching source line.
- File comparisons no longer show made-up text at the end of lines with Unicode characters.
- Files panes refresh after a transfer fails or is cancelled, not only when it succeeds.
- A transfer that cannot read its source names the file and suggests asking for read access.
- In a narrow window, the Files pane switches say Left and Right for every host combination.
- New tabs, menus and search now say "local tab", "host" and "Sessions…" consistently, and the command palette is now called Search.
- The connect dialog keeps a single Connect button on the right, shows only the sign-in prompt while connecting, and offers one way to try again after an error.
- Library, Sessions, file and export dialogs share one layout with the main button last on the right, and Settings keeps one height.
- The Library's New script and Add a source dialogs have proper margins and hints.
- Script details, Run all and Settings explain themselves in one line, with the rest under "Learn more".
- Runbooks no longer show a second Run-all-like badge, zero counts or repeated step text.
- The Sessions dialog switches tabs when you click a row and no longer shows buttons that don't apply.
- Alerts show one count, keep event IDs and log names whole, lead with plain words and service display names, and offer only Start for a stopped service.
- Search fields have rounded focus rings, the shortcut sheet uses one style, and tooltips no longer stick or stack.
- The incident export preview wraps instead of scrolling sideways.
- Empty remote tabs show example commands for their host.
- The Ask AI box has a title and a Close button, the About and paste dialogs are clearer, and the paste box is taller.
- `lsblk` with custom columns no longer moves digits of the size into the device name (for example 36.9G shown as 6.9G).
- Very large whole numbers and precise decimals are shown, sorted, copied and exported exactly, instead of being rounded to a different number.
- An ordinary PowerShell expression in parentheses is no longer hidden as a suspected password; real secrets are still withheld.
- Windows disk cards name every status (for example "Online") instead of showing a code such as "Value 53264", and show an unknown code neutrally.
- A failed DNS lookup is no longer labelled Authoritative.
- Process cards say memory was not reported when the command printed no memory figures, instead of showing 0 B.
- A command that was running in a persistent WinRM session when the app closed now comes back with its remaining output and final state after reopening, even while the host's details are still loading.
- After Stop, a command's card, Stop button and Activity entry say "Stopping…" until the command really ends.
- Disconnecting a persistent session from its pill always puts keyboard focus back in the prompt.
- Messages and counts use the singular for one (for example "Could not add this line", "1 file matches").
- Run all summary lines list only the results each host has, most important first.
- Run all after stopping a run on several hosts selects the hosts that stopped at the same step and says so.
- Starting the app in a smaller window (for example 1280 x 800) with a saved session to resume no longer fails with "BetterTerminal could not be shown".
- View in Activity now moves the Viewer or a panel out of the way and counts the result as viewed only once you can see it.
- In a small Activity window each command keeps its host, and Stop, Show and View say which host and command they act on.
- Mark all viewed keeps focus in Activity, so Escape still closes it.
- The Stop dialog for a Run all says which run and hosts it stops and what will not finish, and explains how to pick the work up only when that is possible.
- While a stop waits for a step to end, the run bar, run card, notebook, Activity and a closing tab say "Stopping…" and what they are waiting for, instead of looking finished or still running.
- Run card host totals show only non-zero results, most important first, with status icons, and no longer get cut off in narrow windows.
- The Ask AI popover keeps keyboard focus inside while open, returns it to its button on Escape, and moves it to the reply after Send.
- A damaged or unreadable remembered idle-lock setting is ignored instead of breaking the vault page.
- Single steps and lines read in the singular, for example "Step 1 will be skipped".
- A runbook step that has not run yet in a new run no longer shows the previous run's output or duration.
- Closing a tab that is part of a multi-host run now says, in one or two short sentences, which run and hosts it stops and what will not finish.
- Parallel Run all shows Pause dimmed, with the reason, because a parallel run can be stopped but not paused. Before, Pause was offered and ignored.
- A stopped run with several hosts now names the hosts whose steps were actually stopped.
- An alert's detail now offers the Library runbook that matches it, with the alert's subject filled in.
- Snippets can be inserted into SSH shell tabs.
- Sign-in and keys says "Not set up" before anything is saved, instead of "Locked". An idle-lock time chosen then is kept and applied when the vault is created; before, changing it claimed the TPM or Windows Hello had changed.
- Ask AI shows one plain line by Send (for example "1.3 KB goes to Claude Code") with a Preview button; the preview holds the exact text and size. If the content changes after you looked, it asks you to look again before sending.
- Ask AI now describes the actual host (bash over SSH, a network device, Windows PowerShell 5.1 over WinRM or PowerShell 7 on this PC) and suggests commands for it. Suggested bash and device commands get the same "Put in prompt" button as PowerShell ones.
- In long tables and lists, keyboard focus stays with the table when the focused row scrolls out of view, by keys or the wheel, and Page keys pressed quickly each count.
- A tooltip shown for keyboard focus no longer disappears when the timeline scrolls on its own.
- In the compact incident bar, the recording's title shortens first, then the counts give way, then the title. The row is fitted before it is drawn, so it does not flash onto two lines while resizing or while readings change.
- When Command Breaker closes or its command finishes, keyboard focus goes to the "Play while you wait" chip, the command prompt or the command's card, never to the page.
- A Linux host reached through PowerShell over SSH now gets the same alert checks as ordinary SSH (failed services, storage, updates). Before, it showed "No alerts" whatever its state. A check that cannot run is now reported as unavailable instead of reading as a clean host.
- A failed Nutanix guest inventory now shows the device's error instead of "No guests".
- Pasted output from two different network devices now makes a separate card for each device.
- The ESXi VMkernel interface table keeps the MTU, TSO, address and state values in the right columns.
- Paused and aborted Nutanix replications are no longer counted as "sending now".
- A "Non-critical" hardware event is shown as a warning, not an error.
- Charts of old hardware events use a few dated labels, and say how long before the command the latest event was.
- Reopening BetterTerminal while it is still closing now opens a new window once the close finishes, instead of nothing. If the close takes more than a second, it says it is finishing closing.
- If the browser profile is still held by a BetterTerminal that has just closed or crashed, the new window waits up to 15 seconds for it instead of failing. If it still cannot start, it says so plainly and exits, with no hidden process left behind.
- A PowerShell error, warning or verbose line printed between rows of a table now shows between those rows on the card, not after the last one, however busy the PC is. On a local tab the text view also shows an error between the rows, as the console does.
- A dropped connection is shown as "Connection lost" with the reason once and no made-up exit code, on every kind of tab; backup and restore on SSH tabs show the `cp` command they run; an account that cannot read the system journal gets one plain line.
- Run all starts again from step 1 after a finished run; the runbook preview shows placeholders as named slots; Library "Add source" accepts paths with forward slashes and keeps the working copy's own branch.
- Incidents: the bar shows command, failed and note counts beside the timer; output left out while a recording is paused is marked on that command; closing while paused says the recording stays paused after a restart.
- Files: downloading a file that is already there with the same content says nothing was copied instead of reporting it as copied.
- Alerts: the bell and the drawer counts leave out rows that are still checking or could not refresh.
- Persistent SSH sessions: output arrives about as fast as from a temporary session (200,000 lines in under a second instead of about 3 s). After Resume your next command runs straight away, with earlier cards coming back alongside it, and the session helper uses less memory on the host.
- A resumed session's object cards show all the rows they showed before (up to 50,000), not just the first 5,000, and a resumed Native WinRM tab comes back with its earlier cards, including file transfers into it.
- Cards: health bars use one rule: all healthy is green, at least half healthy is amber, fewer than half is red. "3 of 4 partners healthy" no longer looks like a failure (replication, dcdiag, Test-NetConnection).
- Cards: a full event log is no longer drawn green (amber for a log that overwrites its oldest events, red for one that keeps them); `Search-ADAccount -AccountDisabled` rows show "Disabled" once; a list offers a filter only when it has more than 12 rows, so an empty DNS cache no longer shows one.
- Zoom: at 200% in common window sizes (such as 1440×900) the title bar, metrics row and prompt use the compact layout, so the timeline keeps about two-thirds of the window.
- The incident bar shows the recording's title wherever the metrics row has room, including in narrow windows and at 200% zoom, and stays visible in short windows. Closing the incident note or start form returns focus to the button that opened it.
- Size columns never show less than PowerShell prints: small values have no unit, and rounded sizes show the exact byte count beside them.
- A new profile's Library no longer flags the default source as faulty before its folder exists; "Check again" on an alert keeps keyboard focus while it re-checks; cards, popovers, menus and dialogs share one set of corner radii.
- `Get-ADUser` output gets the Active Directory card. It was sometimes drawn as the Microsoft 365 mailbox card.
- A long command with no secret in it (thousands of characters) is no longer withheld from History as if it held a password.
- Cancelling a question on a WinRM tab (Read-Host, Get-Credential) no longer adds the error "Remote host call to "Prompt" failed."
- `!echo …` and other `!` programs that finish at once show their output on SSH tabs, and a finished terminal card shows its output from the first line.
- Remote tabs: health readings and alert checks start once the tab is idle, so a command typed right after connecting runs at once (WinRM: about 0.23 s instead of 0.5–3 s). Until the first reading the strip says "Loading readings…" and each alert category says "Checking …"; "Checking …" rows no longer count toward a tab's alert badge.
- After the app closes unexpectedly, the extra connections it opened for health, alerts and checks are removed by the host within about 5 minutes instead of staying for 2 hours.
- Remote tabs are usable as soon as the session is. The OS name, build, uptime and hypervisor fill in afterwards, and the header says "Reading host details…" meanwhile, so a busy Windows host's slow details no longer delay the prompt or the first command. Windows logon is offered at first connect only once the host is known to be domain-joined.
- Native WinRM sessions after the app closes unexpectedly: Resume says what holds the shell (the host keeps it for up to about 6 minutes), from when Resume will work, and that End session ends it at once. Output the host had already sent to the app that closed cannot be recovered; the command's card now says some output may be missing and marks its completeness unknown.
- Cards: checks that run while a WinRM tab is busy no longer fail with "Cannot access a disposed object".
- Tabs: the tab row never hides the active tab or shows tabs that ignore clicks, and a session that drops while you are looking at it keeps its tab.
- After a restart, saved sessions wait behind a clear "n sessions to resume" button; nothing reconnects by itself.
- The command palette finds every action, including ones that do not apply right now (marked as not available), and puts the one you named first. New actions: Disconnect this session, Zoom in, Zoom out, Reset zoom.
- New session clears a "No host named …" error once you change the host; the File viewer opens with no file and says how to open one; recent hosts in the New tab menu show account and transport; the alert count no longer covers the bell.
- Files: a pane always opens a real folder when its host changes, its tab changes or its session reconnects, instead of "Cannot list" and "No drives". It opens at the session's working folder, else home, else the first drive; while loading it says "Opening <host>…", and if nothing can be listed it says why.
- Files: the first folder appears sooner on WinRM because the pane no longer waits for its quick-access links first. Up stops at a drive root, and the breadcrumb's host button opens the start folder.
- The first listing of a large folder is several times faster: the app no longer opens every file to fill the file card, locally or on a remote host. Locally, System32 went from about 10 s to 3–5 s.
- A WinRM tab is usable as soon as its session is: 1.2–4.3 s on a quiet host instead of about 13 s. The check of what the host needs for key sign-in now runs afterwards, and Host settings waits for its answer.
- Cards: when a command returns objects and also prints errors, warnings, verbose, debug or information lines, the card shows those lines beside the rows, in the same words and colours as the text view, and its header says how many errors and warnings there were. Before, the card showed only the rows and the error text was missing.
- Cards: a native program's error output after table rows is shown as an error in its place, a table printed just before errors is no longer counted or coloured as errors, and over WinRM and PowerShell over SSH `Write-Host` and `Write-Information` lines are no longer hidden behind the rows.
- Remote PowerShell tabs (WinRM and PowerShell over SSH) show large output in about 1.5 to 2.5 times what plain remoting takes. Before, `1..200000` took 11 minutes over SSH and over a minute over WinRM. Error output is fast too: 20,000 errors in about 1.5 times plain remoting, where each error used to cost about 50 ms.
- Remote PowerShell tabs work in Constrained Language mode (hosts locked down with AppLocker or WDAC). Text and object cards appear, and the card says the text was formatted on this PC.
- If BetterTerminal ends unexpectedly, the programs it started for its sessions and commands end with it, including the `ssh.exe` of a PowerShell-over-SSH tab, so the host closes that shell too. Programs you started to run on their own keep running.
- Stop: on remote PowerShell tabs (WinRM and PowerShell over SSH), Stop and a cancelled question now end the command at its next statement, as in a local tab, including during a long .NET call and inside try/catch. Settings → Commands can turn this off; where it cannot be set up (locked-down endpoints), the card says "Stop not confirmed" when the app cannot be sure.
- Breakpoints work in remote tabs, and `Wait-Debugger` no longer hangs a WinRM command.
- Closing the app by any route runs its session clean-up, including when its hidden console or internal windows are closed, or after the embedded browser fails.
- Closing a WinRM tab or the app no longer leaves its PowerShell shell behind on the host.
- The sudo password dialog has Stop command, which ends the whole command line; Cancel still only declines the password.
- Stop or Cancel at a credential question on a remote host shows "Stopped" instead of a null-reference error.
- Network devices: Stop sends only Ctrl+C and never Enter or another key, so it cannot answer a confirmation or run anything at the device's prompt. A device that does not come back after two Ctrl+C is reported as connection lost, not Stopped.
- Remote Library runs report a failing program correctly, a command ending in a backtick is reported as incomplete, and exit codes are read correctly in Constrained Language mode.
- Alerts keep the session they came from when you switch tabs: the detail, re-checks, service actions, suggested runbooks and "Open in terminal" all go to that session, and do nothing if it is gone. The alert detail names that session in a line under its header, by the same name as its tab.
- Recent hosts remember a custom port, the sign-in account and the session lifetime wherever you reconnect from (the list, the palette, Duplicate tab, Run all). Before, a custom SSH port was dropped and the app tried port 22.
- Terminal cards: fast typing and pasted text keep their order across Enter.
- Remote PowerShell: a command is no longer marked Failed because an earlier program in the same tab exited with an error; `$LASTEXITCODE` itself is left as it was.
- Stop: on a persistent SSH session, Stop now stops the rest of the command line as it does on a temporary one, and stopping during a long call no longer disconnects a persistent PowerShell session.
- Closing or disconnecting a persistent tab names any parallel (Ctrl+Enter) command it would stop and asks first.
- Network devices: a card leads with the reading the command asked for; the Sophos `show cpu` card now shows the CPU model, count and clock first.
- Library: Pull says what it did (updated, already up to date, or why it failed), and counts and the empty state agree when a source filter is on.
- Sign-in: "Try another password" keeps the account name, a key choice is reused for the same host and account instead of being asked again per transport, and a new SSH host defaults to a temporary session.
- Stop: cancelling a question in a remote PowerShell tab (WinRM or PowerShell over SSH) now stops the whole command. Before, the statements after the question still ran on the host while the card said Stopped.
- Stop: stopping a command on an SSH tab stops the rest of the command line too, including after `wait`, `||` and loops, and the shell keeps its state (including a switched user).
- Stop: stopping a command in a local PowerShell tab ends it at the next statement, even after a long .NET call.
- Stop: when the app cannot confirm that nothing after the stop point ran, the card, Activity and incident reports say "Stop not confirmed: the rest may have run" instead of "Stopped".
- Stop all no longer lets a parallel command (Ctrl+Enter) that was still opening start afterwards, and it holds the tab's queue.
- A finished command's card keeps the folder it was run from, and closing a tab with queued commands names them in the close warning and says they will not run.
- Sessions: persistent sessions started by 1.18.0 stay resumable after updating. Saved results are kept as they were, and a card whose older output the session no longer holds says so instead of showing part of the output as a complete result. A session from a version the app cannot read is recognised before any output is read and left untouched.
- Sessions: End on a session whose connection is gone waits for it to shut down, removes its files on the host and its entry, and says what to retry if that fails. Ending a session keeps keyboard focus in the Sessions list and is announced as ended.
- Alerts: the alerts drawer no longer covers the header, so the incident buttons stay fully clickable while it is open, and the header is no longer clipped in short windows.
- Incidents: a recording contains only commands that started while it was recording. Commands restored or replayed when a session resumes are no longer added.
- Incidents and cards: an interrupted command says what is known (stopped by you, the app closed, the connection was lost, or plain "Stopped") and no longer shows an invented exit code.
- Snippets can be created in a fresh profile, previewed, inserted and removed, and what is inserted is exactly what was saved.
- SSH tabs honour the `!program` prefix that forces a terminal card, and the user guide says what it does on each kind of tab.
- Sign-in: the host shown in the dialog stays fixed once an attempt has started, so the app can no longer show one host while connecting to another. A sign-in you cancel is not reported as an error.
- Linux: temporary folders the app creates on a host are removed after a disconnect, and only folders it can prove it created.
- Keyboard focus is kept when a command's Stop button disappears, the incident form keeps its controls visible in compact windows, and a failed connection names the transport that was actually used.
- Tabs: session tabs show whole names, and tabs that do not fit go to "+N" instead of shrinking to a fragment. Every list of sessions (tabs, Library's Pick hosts, Run all, History, Files, Viewer, Sessions, the palette) names them by one rule: host, then account and transport when two sessions would otherwise read the same.
- Zoom: at 200% and 400% every panel keeps a one-line header and most of the height, with no sideways scrolling. App zoom now goes up to 400%.
- Cards: an ended terminal card shrinks to what it holds and its notes no longer cover output; the viewer's follow mode shows the whole last line.
- Run all can sign in to a recent host before it starts instead of failing with "Sign-in cancelled", and picking another session for the same machine replaces the first choice so a machine is never run twice.
- Ctrl+. and Run all's Stop and Abort ask before stopping work on every selected host; Keep running or Esc cancels the stop. The user guide and the shortcut sheet now say the same.
- Screen readers: lists of rows (services, Sessions, keys, updates) move with the arrow keys without switching modes, and the all-sessions ("+N") list is a menu.
- Screen readers: focus no longer falls to the page. "Play while you wait" opens on the game board, a failed sign-in focuses "Try another password", Run script with invalid values goes to the first field to fix, and the command palette opens on its search box.
- Screen readers: every confirmation reads its whole message, including the close warning's list of sessions and work. A focused metric, running command or log filter is not re-read as its value changes.
- Screen readers: alert counts, shortcut keys, tooltips, field errors and prompt choices are said once, and keys read in full ("Ctrl Comma"). Switching tabs by keyboard is announced, and so are the first sign-in note, the "Insert with sudo" notice and the recovered-output note.
- Files: hidden files keep full contrast and are tagged "hidden", an empty folder reads "Empty folder", transfer buttons name their file, and a skipped copy counts as skipped.
- The window title names the session in front.
- Stopping Run all or closing a host tab keeps failed steps marked as failed and reports the host, step and reason it stopped. Closed hosts keep their names in the run.
- Re-running failed script hosts checks the original Library item, asks before running changed content, and shows the new result on the original run.
- Clicking Run script twice no longer creates extra failed runs. Busy hosts are explained in the form, and Run becomes available when their work ends.
- Alerts: Windows Update tells apart a check that is still running, one that failed and one that is out of date, and offers a restart only when a current check confirms one is needed. Refreshing withdraws an old restart offer until the new check finishes.
- Cards: a result with more than one kind of object (`$PSVersionTable.PSVersion; $PID`, a service then a process, values between objects) shows every value, one section per run in output order. Before, later objects could show as a row of dashes.
- Cards: large results keep their card, up to 50,000 objects (fewer for very wide ones), with "Showing the first N of M rows" instead of switching to text without saying so.
- Cards: hashtables show every entry (a large one as a Name/Value table) and say how many they left out past 1,000; PowerShell's group headers (`TypeName:` from `Get-Member`, `Format-Table -GroupBy`) are shown.
- Cards: cards that show a selection of columns (disks, volumes, processes, hotfixes, registry, OS info) name the columns they leave out, next to "Press V for the text output".
- Fast native error output in local tabs takes less time and a fifth of the memory, and long runs of plain values reach the timeline in far fewer updates.
- Cards: file lists from `Get-ChildItem` no longer leave out files or show a wrong item count when the PC is busy (for example "5 items" for the 6 files in `drivers\etc`). The same fix covers every PowerShell object card: services, processes, events, network, security, Active Directory, Microsoft 365 and hypervisor cards. The services card shows every service's start type.
- Cards: on a WinRM tab the text view (V) of a file listing no longer shows blank rows, and volumes show names such as NTFS and Healthy instead of numbers. Remote PowerShell results are now printed the way the host itself prints them.
- Cards: a long text result that is shown cut to its first and last lines no longer draws a card with a wrong count (for example 2,000 files of 4,500); it offers all lines, and loading them gives the right card. File cards over PowerShell SSH show their directory headings.
- Cards: a card that cannot draw every row in full says so above its count (for example "1 of 6 rows has missing values"), with the text output one key away (V).
- Cards: Group-Object cards show the group with an empty name and every group beyond the first 20, and the privileged-group warning on `Get-ADGroupMember` counts every member.
- Timeline: after a tall result, new commands appeared below the prompt behind a "1 new" pill. The timeline now shows the command you just ran and keeps following until you scroll away yourself.
- Timeline: lines that differed only in their numbers were folded, so `1..50` read as `30 ×30`. Number lists, PIDs, ports, addresses, timestamps and IDs now show in full. Repetitive output such as ping replies and retry loops still folds into one line that shows how the numbers changed and opens with one click.
- Timeline: the Run button no longer runs off a narrow window, cards fit a 600 px window, and the mouse wheel scrolls the timeline over every card.
- Timeline: wide `Format-Table` and `Format-List` output keeps its formatted view, and status text and incident reports no longer show terminal colour codes.
- Timeline: a line longer than 16,000 characters is no longer split into several lines. It stays whole in the card, Copy output, Copy for support, the full output from history, incident exports and saved runbook output. Saved runbook step output no longer joins two lines where its parts meet.
- Timeline: pressing V right after a command starts switches its view once the visual is ready, instead of being ignored. A parameter value with several lines shows ↵ where each line breaks in the card's command line.
- Timeline: a failed PowerShell command shows the same exit code on a WinRM tab as it does locally.
- Alerts: a Linux service alert shows systemd state and journal entries instead of Windows fields, and its actions are named.
- Alerts: a check that is still running shows "Checking…" and marks earlier results as stale, instead of an empty list that looks clean. Local event-log checks no longer fail to load on a freshly started app.
- Timeline: `Write-Host`, warning, verbose, debug and information output from a remote command no longer appears twice.
- Prompt: unsent text and a command that failed to submit stay in the tab they were typed in.
- Sessions: reconnecting a temporary remote session shows its sign-in prompts, an unanswered prompt is reported as unanswered instead of cancelled, and a reconnect no longer fails with an error about a disposed session.
- Sessions: sign-in prompts stay answerable when you duplicate a remote tab and when the session helper is uploaded.
- Sessions: the transport you choose in New session is used even when the host's recent entry remembers a different one, so PowerShell over SSH can be chosen for a host you first reached another way.
- Sessions: Retry in the New session dialog uses the values now in the form. The dialog says why Connect is unavailable when only the helper approval is missing, and explains a selected SSH sign-in method that is not available.
- Sessions: a credential prompt keeps the account name the command supplied and puts the cursor in the password field. Its button says Sign in, and New session says what a host's first sign-in will ask for.
- Timeline: error and warning lines in command output wrap instead of scrolling sideways.
- Terminal cards: Stop ends an interactive program, focus returns to the prompt when it exits, programs from Git for Windows (vim, less) navigate and redraw correctly, and terminal control codes no longer leak into incident exports.
- Sessions: when a remote session is gone for good, its commands get a final state on their cards, in the queue and in incident exports, and its Files panes recover.
- Sessions: restored persistent sessions show their real working directory. A dead SSH connection no longer causes errors on close or repeated error toasts.
- Sessions: a persistent WinRM session is checked against the host before it is reported missing. When it really is gone, "Start a new session here" replaces it in the same tab, keeps the timeline and asks for the password at most once.
- Sessions: resuming a saved WinRM session shows what it is doing, can be cancelled, and ends within a bound with the real reason instead of sitting on "Working". Commands that were queued for a shell that is gone are not run in its replacement.
- Sessions: resuming or reconnecting a persistent SSH session no longer rewrites finished cards or leaves out recovered lines on a busy PC. Finished cards keep their output, result, time and place; a note about lost older output appears only on the card it applies to; and new commands no longer wait for old output to be replayed.
- Settings, the vault, saved hosts and other saved data are written in one step with a short retry when another program holds the file, and a file that cannot be read is reported instead of being treated as empty.
- Metrics: remote memory and network figures no longer overflow above 2 GiB, and CPU and disk percentages keep their fractions.
- Sessions: starting a session helper on a host shows its progress and ends within a bound with the real reason. A slow first start no longer sits on "Connecting" and then blames a restarted host. On a busy PC, a WinRM session that was gone could be reported as "busy"; it is now reported as gone.
- Sessions: a lost SSH command channel is noticed within seconds. The card ends with "result unknown" instead of staying on "running", Stop always says what happened, and reconnecting recovers the output and the real final status.
- Sessions: End on a saved WinRM session removes it on the host without resuming it first, cancelling says the entry was kept, and the app later cleans up only sessions it created.
- Sessions: if the app is killed during a remote runbook step, the step ends as "result unknown" after a bounded wait instead of waiting forever, and nothing is run again. The wait says what it is waiting for, output already saved is kept, and no exit code or duration is shown for a result that could not be received.
- History reopens after a brief file error at start-up instead of failing, without discarding saved commands or output.
- Library and runbooks: a step cut off by closing the app is shown as interrupted instead of being repeated silently.
- Library and runbooks: Stop works from every place a run is shown and says whether it stops one step or the whole run. Stop all stops a Run all once, without a spurious error.
- Library and runbooks: runs against several hosts target the right hosts, Run all states its start step for every host, paused steps show their pause and recovery controls, and a running step's prompt can be answered in the card and in the notebook.
- Library and runbooks: when a step fails, the R, X, N and Q keys work from the pause, its buttons and the notebook. Another host's failure can be retried, skipped or aborted from the tab you are in, the prompt says the run is paused, and the last host no longer offers "next host".
- Library and runbooks: script forms check the limits a script declares (range, length, pattern, allowed values) before Run, with the reason at the field. Pressing Run on an empty form shows which fields are missing, and creating a Library item puts the cursor in its editor.
- Library: script names and parameter values are shown quoted exactly as they ran, the DRY RUN badge appears only for a real WhatIf run, and Insert keeps values that look like switches and switches set to false.
- Library and runbooks: a step's progress could be lost when results arrived close together on a busy PC; it is kept.
- Nudges and the wait game no longer appear during an incident recording or over a prompt, and focus returns to where you were when the game ends.
- Library and runbooks: per-host summaries and progress stay correct after a restart, Activity lists a run once with links to each host and step, and tabs show what a run is waiting for.
- Library and runbooks: script and placeholder fields keep pasted line breaks or say why they can't, a refused run keeps typed secrets, inserted credentials and secure values prompt correctly on Windows PowerShell 5.1, inserted file names are quoted, and scripts with alternative parameter sets insert correctly.
- Library and runbooks: a new Library creates no folder until you add your first item, an empty or missing source says why, and a document changed on disk or a failed save is reported with a retry.
- Files: the Files panel works on SSH tabs signed in with a password that is asked each time (it failed with "SSH authentication cancelled"), and a file is no longer shown as a folder on WinRM and PowerShell-over-SSH hosts.
- Cards: "Open in Files" on file, folder, drive and share cards opens the Files panel, with a file selected in its folder, instead of failing in the viewer.
- PowerShell over SSH to Linux: file cards name their folder and show Unix permissions and owner, Files offers real disks and folders instead of kernel and snap mounts, new tabs suggest commands that exist on Linux, and persistent sessions work.
- sudo on SSH tabs reuses its cached sign-in between commands, including in a pipeline such as `sudo cmd | other`, instead of asking every time, and SSH password and sudo prompts say whose password they want.
- Files: folder links and junctions open their real folder, file links open their real file, and broken links say where they point. This includes `/bin` and `/lib` on Linux.
- Files: a Linux folder containing a file with a backslash in its name now lists; that file explains why it can't be opened or copied.
- Files: a remote pane no longer jumps back to its default folder when you navigated before it finished loading.
- Files: Ctrl+Shift+E opens with focus in the file list, so F2, F5 and F6 work at once, and the viewer keeps keyboard focus.
- Viewer: following a file picks up lines written while following was paused or the viewer was in the background, and a line that arrives in two reads is shown as one line.
- Library: a git source whose pull fails keeps its items and can be retried, and its status is current when the Library opens.
- Viewer: searching output opened in the viewer finds and opens the matching line, including text inside a very long line. Robocopy progress, incident exports and AI context treat such a line as one line too.
- Files: the delete confirmation says folders are deleted with everything in them, and sending a viewer excerpt to an incident reports success only once the incident has it.
- Transfers: failures say what happened, where, and what to do. A dropped connection retries removing the unfinished copy and names it if it couldn't. A failing folder download stops in seconds instead of a minute.
- Transfers: failed and cancelled transfers stay in the queue until cleared and are counted separately. The queue shows "Preparing" while counting files, and rates are rounded.
- Transfers: files that are already identical are skipped without an overwrite question, and a read-only destination explains how to recover.
- Transfers: a cancelled transfer says what happened to the file instead of "Cancelled · 100%", and transfer and backup cards on SSH and WinRM tabs show the account the session is signed in as.
- Files: a denied backup folder says where backups go and what to do, Tab from the right list reaches the transfer queue, and Show in Files from the viewer opens the folder with the file selected.
- Files: a file locked by another program is explained in plain words, the viewer says when a followed file has been deleted, and in short windows Files opens maximised with the lists given the room.
- Files: the row under the cursor and what F5, F6 and Delete act on can no longer come apart after a sort, a filter, showing dot files or a reload; arriving in a list puts the cursor on the selection.
- Files: the copy and move buttons say what they will send ("Copy service.log to …", "Move 2 items to …"), and the footer names a single selected file.
- Files: Enter, F3, Copy path and Open in terminal act on the same items as every other action; with several selected and the cursor elsewhere, Enter says to select one.
- Files: a file removed or renamed on the host since the list was shown is refused with a plain message, and the list refreshes to match.
- Files: backup versions are kept correctly when two saves race or the clock changes, a version you picked in the Versions panel always restores the content it showed, and the restore confirmation names the exact backup.
- Linux: a command that fails for lack of rights over SSH offers "Insert with sudo", which puts the sudo version in the prompt for you to review and run.
- Removing a session helper is reliable on a busy PC.
- Updates: all-users updates work when a different administrator account approves them, updates save and install on profiles relocated with a junction (as on many VDI setups), and a downloaded, verified update stays ready to install while the update server can't be reached.
- Keyboard: Alt+Up moves from the prompt to the newest result. Closing Alerts, Activity, menus and incident popovers, and answering a prompt, return focus to where you were.
- Layout: host names show whole in alerts and history, shortcut labels wrap instead of being cut, New session fields and recent hosts line up, module packs, file listings and package lists line up, a runbook's long values end in "…", and a command line no longer breaks inside a parameter name. A tooltip no longer pops up over a panel you just opened with a shortcut.
- Layout: the health row no longer leaves a single icon on its own line, Run all shows host names in full, the New session dialog shows the command it will run in full, and confirmation dialogs no longer let their text touch the edges.
- Keyboard: disconnected tab names and viewed Activity entries are easier to read, tab close and reconnect buttons are larger, and a tooltip shown on keyboard focus closes on the next key.
- Keyboard: in very short windows a single "Panels and actions" button keeps every panel reachable. The Library keeps its search visible in narrow windows, and its category tabs keep their names when the panel shows only icons.
- Screen readers: the app opens with keyboard focus in the command prompt, also when the window is activated again, and the page is named after the session in front. One-key answers (the file conflict dialog, a runbook waiting for you, the Run all host list, the alerts list) work with a screen reader running, and every answer is also a button.
- Screen readers: words that only the layout kept apart are read apart ("WinRM Persistent", "Ctrl K"). The conflict dialog says which file conflicts and both copies' sizes and dates, a skipped copy is announced as skipped, confirmations open on their safe answer, and Sessions actions name their host.
- Screen readers: command suggestions announce the active one and its position, result cards are described by their status, exit code and time, tables in cards are named, and the app has a page heading and named regions to jump between.
- Settings: Settings reopens on the section you last used. Zoom keeps working when preferences can't be saved and says the change lasts for this session, and damaged saved preferences are explained and recovered.
- AI assist: an assistant that returns nothing is reported as a failure with what to try, and its errors are shown once.
- Device cards: a detail that fails to load says why and offers a retry, and network-device tables no longer split addresses or prefixes across lines.
- HPE VME: virtual bridges are no longer warned about as missing a redundant physical uplink, and free memory is described accurately.
- Proxmox: capacity is no longer overstated when storage IDs share a filesystem, used memory is no longer labelled as assigned, and a standalone host keeps its HA quorum and fencing status.
- XCP-ng: guests on a network are counted by UUID, without snapshot records, and the count is labelled as guest adapters. Host capacity shows one row per host, and the HA heartbeat state file is named as a virtual disk.
- PAN-OS: interface details keep IPv6 addresses, address assignment and capabilities, and traffic totals come from one named counter source. Dataplane load printed as average and maximum per core becomes a card, and stray terminal character-set codes no longer appear in network-device output.
- Sophos SFOS 22: interfaces keep their IPv6 addresses and link speed and show an unbound port as unassigned, ARP output becomes a card (including unresolved neighbours), and clicking a port inserts a command the firewall supports.
- Failed alert checks retain previous results as stale instead of showing them as resolved. Ordinary helper commands no longer trigger full Windows Update and service alert scans.
- Metric history arriving after live samples stays chronological and does not overwrite newer live values with overlapping backfill.
- Persistent SSH interactive programs can start after restoring a large exported environment, and ending a helper stops its running program before disposing the terminal.

#### Security

- Incident exports and "Copy for support" no longer include secrets typed on a command line that History hides. One decision now covers History, stored output, incident recordings, exports and support copies.
- Updates are verified before they install. The update information and the module catalog are signed, and BetterTerminal checks them against release keys built into the app. An altered installer, an older version offered as an update, or out-of-date update information is refused; the app says why and stays usable.
- A password typed in the New session dialog can no longer end up in the command prompt, on the timeline or in history. The password prompt takes keyboard focus, and Tab, typing and Esc stay inside the dialog.
- History no longer saves commands containing a password, token or key written out in full, a password typed at the command prompt by mistake, or anything typed while a password prompt is waiting in that tab.
- A persistent session no longer writes the text of the command it is running to its saved-sessions file. A command that carried a password could stay on disk if the app closed while it ran.
- Removing a Linux helper session now ends its helper on the host; if the host cannot be reached, the helper is ended after the next sign-in. The helper's files on the host are readable only by your account. Sessions shows how long each helper session has run and when you were last connected, so a forgotten one is easy to spot and end.
- Inserting a Library script can no longer inject commands through its parameter values: quotes (including smart quotes), invalid true/false values and parameter names are handled safely. A secure parameter's value is no longer exposed through a parameter alias.
- Library scripts and runbook steps that require an administrator are checked before they run.
- Re-running a Library script from History runs that Library script, not a file of the same name in the current folder. It asks first if the script has changed since that run, and runs nothing if the script is gone.
- Installing Windows admin tools (RSAT) with elevation validates the catalog's identifiers and passes them as parameters, not as script text.
- PowerShell over SSH and its file transfers now use only the SSH settings, keys and known hosts of BetterTerminal's profile, the same ones an SSH tab uses. Before, `ssh.exe` also read your own `~/.ssh` files and could trust a new host key without asking. The first connection to a host asks in the app and shows the key's fingerprint. A changed host key is refused with the same message on both kinds of tab.
- History, incident exports and support copies now also hide passwords given on the command line to `net use … /user:`, `schtasks /rp`, `psexec -p`, `cmdkey /pass:`, `/password:` switches (`wmic`, `netdom`), `winrs -p:`, `sqlcmd`/`bcp -P`, `mysql -p…`, `7z -p…`, `plink -pw` and `openssl pass:`.

#### Known issues

- After an app crash, a recovered persistent WinRM command can show some output lines twice, and the local tab's cards and any unsent prompt text are not restored.
- The All hosts alert count counts an alert once for each tab open to that host.
- `uptime; who | wc -l` can show a "CPUs 0" reading on its card.
- A Library script run on several hosts can put its summary on another tab, and while it runs the form says another host has work running.
- With four or more tabs, the app uses about a tenth of one CPU core while idle.
- Persistent sessions do not reconnect on their own when the network comes back; press Reconnect.
- Bash syntax errors can still show an internal `/dev/fd/9: eval:` prefix.
- With the last tab selected, the tab strip can hide tabs while space is free.
- Search lists a host twice when it is open over both SSH and PowerShell over SSH, without saying which is which.
- Bulk PowerShell remoting output (hundreds of thousands of objects) is slower than in plain PowerShell.
- Stopping a command on a temporary WinRM tab also shows an error line, "The remote pipeline has been stopped."

### 1.18.0 - 2026-11-07

#### Added

- Cards for HPE Morpheus VM Essentials (HPE VME) hosts. BetterTerminal recognises a VME host when you connect, and `hvmcli` output becomes the same hypervisor cards the other platforms use:
  - VMs (`vm list`), host facts, CPU, memory and PCI devices, interfaces with their LLDP neighbour and SR-IOV room, networks and virtual switches.
  - Storage pools (GFS2 shown as shared), multipath and iSCSI paths, cluster quorum and members, health checks, FIPS status, software versions and update history.
  - Start, stop, restart and reboot results, and a "run it with sudo" hint when a command needs root.
  - `virsh` on a VME host uses the KVM / libvirt cards, labelled HPE VME. Row actions use `hvmcli` for power and `virsh` for snapshots.
  - `hvmcli top`, `logs --live`, `health watch` and `tui` stay as plain terminal output.

#### Fixed

- PowerShell cards (Hyper-V VMs, switches and disks, and other object output) no longer lose names and other fields when the PC is busy.

### 1.17.0 - 2026-11-03

#### Added

- Cards for hypervisor output: Hyper-V, Failover Cluster and Azure Local (Storage Spaces Direct), VMware vSphere (PowerCLI, the ESXi shell and the vCenter appliance), Nutanix (CVM and AHV), Proxmox VE with Proxmox Backup Server and Ceph, XCP-ng / XenServer, KVM/libvirt and VirtualBox. The same card works on every platform:
  - VMs and containers, with problems first, one VM in detail (including Proxmox changes that apply on the next reboot), snapshot trees with old-snapshot warnings, and passthrough devices.
  - Hosts, capacity with a "can the cluster lose a host?" verdict, cluster membership and quorum, HA groups and placement rules, services and installed vs running versions.
  - Datastores and storage pools, virtual disks and their parent chains, distributed storage health (S2D, vSAN, Nutanix, Ceph) and ESXi storage paths.
  - Virtual switches, bridges, bonds and VM network adapters with guest IPs.
  - Replication, backups and retention, tasks, health checks (Nutanix NCC, `virt-host-validate`, `Test-Cluster`) and the result of start, stop, migrate, snapshot, clone and backup commands, including silent successes and structured errors.
  - Nutanix `allssh` / `hostssh` output folds identical nodes and shows the ones that differ first.
- Cards fill in details the command itself doesn't print (vCPU and memory for Hyper-V VMs, snapshot ages, guest IPs, uplink state, storage faults) by running extra read-only commands in the background on PowerShell and SSH tabs. Only commands on a fixed read-only list can run this way.
- Connect to VMware ESXi hosts over SSH, and to the vCenter Server Appliance shell, including its `shell` command and back.
- Pasting a Linux shell transcript (Proxmox, XCP-ng, KVM, Nutanix, ESXi and others) into the paste viewer keeps each command, so its output gets the right card.

#### Fixed

- Closing a tab whose SSH connection has already dropped no longer fails with "Client not connected".

### 1.16.0 - 2026-11-01

#### Added

- Connect to Cisco IOS and IOS-XE switches and routers, Fortinet FortiGate firewalls (FortiOS) and Juniper Junos devices (EX, SRX, MX) over SSH, and get the same network cards as for Aruba, PAN-OS and Sophos: ports and interfaces, VLANs, MAC/ARP, CDP/LLDP neighbours, spanning tree and port-channels, routes, BGP/OSPF/EIGRP peers, HSRP/VRRP, HA clusters, IPsec tunnels and SD-WAN health, device facts with licences and FortiGuard contracts, health, configuration and config diffs, ACLs and firewall policies with hit counts, NAT, sessions, 802.1X clients, RADIUS/TACACS servers and wireless APs. BetterTerminal recognises the device, turns paging off without changing its configuration, strips Junos `{master:0}` lines, and handles Cisco `enable`.
- Tab completion for Cisco, FortiOS and Junos tabs: a built-in list of their common commands at once, then the device's own answer, including Junos `|` pipe options.
- Pasting a Cisco, FortiGate or Junos transcript into the paste viewer turns each command into its card.

### 1.15.0 - 2026-10-31

#### Added

- Tab completion in switch and firewall tabs (Aruba AOS-CX, ArubaOS-Switch, ArubaOS 8/10, PAN-OS and Sophos). A built-in command list appears at once, then the device's own answer replaces it, so you see exactly what that firmware offers, including configuration-mode commands and live values like interface names. Accepting a word adds a space so you can keep pressing Tab, and value hints such as `<1-4094>` show what to type next without inserting anything. While a command is still running, Tab uses only the built-in list and leaves the device alone.
- Tab completion for every Microsoft 365 module pack command (Exchange Online, Microsoft Graph, Entra, Teams, SharePoint Online, PnP, Azure, Power Platform, Power BI and more), including parameters and their allowed values, even before the pack is installed. Running a completed command from a pack you don't have yet offers to install it as before. Exchange Online cmdlets such as `Get-Mailbox` complete by name until you've connected; after that their parameters complete too.

### 1.14.0 - 2026-10-31

#### Added

- Connect to switches and firewalls over SSH and get cards for their output: Aruba AOS-CX, ArubaOS-Switch, ArubaOS 8/10 controllers, Palo Alto PAN-OS and Sophos Firewall. BetterTerminal recognises the device, turns paging off, and shows its own prompt (`switch#`, `admin@fw>`, `console>`). On Sophos it opens the Device Console for you.
- Network cards for the everyday show commands, the same layout whichever vendor printed them:
  - **Ports and interfaces**: a port grid with up, down and admin-down ports, LAG and PoE state, and a detail card per port with errors and drops first.
  - **VLANs, spanning tree, LACP and LLDP**: VLAN membership by port, the root bridge and blocked ports, LAG members with their LACP problems, and neighbours.
  - **Routing**: routes grouped by protocol with distance and metric, BGP/OSPF peers, tunnels and HA/cluster state.
  - **Firewall policy**: security and NAT rules with hit counts, policy-match verdicts, sessions and drop counters.
  - **System**: version and licences, CPU, memory and disk health, logs, configuration outlines, jobs and certificates.
- Some cards quietly run a related read-only command to fill themselves in (for example rule hit counts next to the rule list). Only read-only `show` commands are ever run this way, and they never appear in your history.
- Pasted output from these devices (in Paste output) becomes the same cards.

### 1.13.0 - 2026-10-29

#### Added

- Microsoft 365 output now shows as cards instead of long tables:
  - **Users and recipients** (Get-User, Get-Recipient, Get-Mailbox, Get-EXOMailbox, Get-MgUser): counts by kind on the left (people, shared mailboxes, rooms, equipment, service accounts), a searchable list in the middle and the selected user on the right. Guests, GUID-named accounts and HealthMailbox and other system mailboxes fold away, so the people aren't buried.
  - **Message trace** (Get-MessageTraceV2, Get-MessageTrace): a status bar and chips over a newest-first table, with failed and quarantined messages marked. Click a message for its details and the command that shows its delivery events.
  - **Licenses** (Get-MgSubscribedSku): product names instead of part numbers, a warning for each subscription that is suspended, over-assigned, full or nearly full, and a table of every SKU with how much of it is used. Free and trial SKUs are hidden until you ask for them.
  - **Mailbox size** (Get-MailboxStatistics, Get-EXOMailboxStatistics): filter by mailbox type and archive state, sort by size, and see each mailbox against its send limit. One mailbox shows its primary and archive side by side.
  - **Groups** (Get-UnifiedGroup, Get-DistributionGroup, Get-DynamicDistributionGroup, Get-MgGroup): group types and "needs a look" filters (no owner, empty, accepts external senders, has guests), a searchable list, and the selected group with its welcome message (On, Off or Doesn't apply) first, then its settings and owners. A button inserts the command that lists its members.
  - **Group members** (Get-DistributionGroupMember, Get-UnifiedGroupLinks, Get-MgGroupMember): members counted and filtered by kind: users, guests, nested groups, mailboxes and contacts.

#### Changed

- Microsoft 365 commands now run in one card. Type `Get-Mailbox` or `Get-MgUser` and the command waits in its own card while BetterTerminal gets it ready, then shows its output there. You no longer run Connect-ExchangeOnline yourself or click Run again.
  - Installing a pack, or Windows' RSAT tools, still asks first: click Install, or Not now to cancel the command.
  - Stop cancels the command at any step, including while it waits for you to sign in.
  - Signing in happens by itself when a command needs it, for Exchange Online, Microsoft Graph, Entra, Teams, SharePoint, PnP, Azure, Power BI and AIP. Microsoft Graph asks only for the permissions the command needs. Exchange Online's welcome banner no longer fills the card.
  - SharePoint Online and PnP ask for your tenant name once and remember it.
  - Graph and Azure modules outside the pack are added without asking. A pack whose commands weren't set up repairs itself.
  - If you decline, or the sign-in doesn't finish, the command fails with the reason instead of "not recognized".

#### Fixed

- Signing in to Exchange Online, Microsoft Graph or Azure no longer fails with "A window handle must be configured". The Windows sign-in window now opens over BetterTerminal and stays in front until you finish, instead of opening behind other windows.
- Microsoft 365 output now includes the fields that come late in each object, such as a user's recipient type and UPN, and license seat counts, which used to arrive as a type name.

### 1.12.1 - 2026-10-28

#### Fixed

- Microsoft Graph, Graph beta, Microsoft Entra, Azure and Power BI commands now work after their pack is installed. Before, only the pack's first module was set up, so Connect-MgGraph worked but Get-MgUser and most other commands still said "not recognized". Packs installed with 1.12.0 are repaired automatically the next time BetterTerminal starts.
- The Azure pack installs and runs. Az.Resources (Get-AzResourceGroup and other resource commands) failed to load with "manifest definition does not match" because BetterTerminal carried an older copy of a library it needs.
- The install card no longer says "Installed" when the last step of an install failed; it shows what went wrong and offers to try again.
- If an installed pack's command still isn't found, its card now offers Repair instead of showing nothing.
- Graph, Graph beta and Azure commands from modules outside the pack (like Get-MgApplication or Get-AzWebApp) now offer to add their module. BetterTerminal's PSGallery search for them returned no results.

### 1.12.0 - 2026-10-27

#### Added

- See every command that's still running, and stop it, even after its card has scrolled away. Commands out of view get a chip above the prompt with a live timer and a stop button, and a marker on the timeline's scroll bar. Other tabs show how many commands are running in them.
- Know when a long command finishes while you're looking elsewhere. It gets a toast with View, stays flagged in green or red until you look at the result, and sends a Windows notification if BetterTerminal is minimized or in the background.
- Activity (the pulse button in the title bar, or Ctrl+Shift+A) lists everything running or finished on every tab, with Show, Stop and Stop all. Arrow keys select, Enter shows the command and Delete stops it.
- A running command's options can stop it after 10 minutes, 30 minutes or an hour, or notify you when it's done.
- Commands that never end on their own, like ping -t, Get-Content -Wait or tail -f, are marked with ∞. If one has been out of view for 15 minutes you get a reminder to stop it, show it, or keep it running.
- Microsoft 365 modules without Install-Module. Type a command like Connect-ExchangeOnline, Get-MgUser or Get-SPOSite and, if its module isn't installed, a card on that command offers to install it; then run the command again. Or install ahead of time in Settings → Microsoft 365. Packs: Exchange Online (with Security & Compliance), Microsoft Graph, Graph beta, Microsoft Entra, Teams, SharePoint Online, PnP and Azure; optional Power Platform admin, MSCommerce, AIP Service and Power BI; and WinGet.
- Each pack runs in its own background PowerShell session for the tab, so modules that clash with each other (Exchange and Teams, SharePoint and PnP) work side by side, and Windows PowerShell-only modules (Power Platform admin) work from a PowerShell 7 tab. Graph, Graph beta and Entra share one session and sign-in.
- BetterTerminal installs the module versions it has tested and checks every download against them. Updates appear in Settings → Microsoft 365. "Always install the newest versions" is available if you'd rather follow PSGallery.
- Retired commands get a pointer to their replacement: Get-MsolUser and Get-AzureADUser point to Microsoft Entra, New-CsOnlineSession to Teams, the Intune Graph module to Microsoft Graph, AADRM to AIP Service.
- Active Directory, Group Policy, DNS and DHCP commands offer to install the missing RSAT tools through Windows when they aren't there.

#### Changed

- Pressing Enter while a command that never ends is running no longer queues the next command forever. You choose to run it alongside, stop the running command first, or queue it anyway.
- Closing a tab while commands are still running in it asks first and lists them.

### 1.11.0 - 2026-10-27

#### Added

- Settings: the gear button in the title bar (or Ctrl+,) opens one place for every preference: output font and text size, the metrics strip, the alerts drawer side and ignored alerts, AI questions, nudges and the wait game, and sign-in and keys.
- An ⓘ menu in the title bar with Keyboard shortcuts, the Command palette, and About and updates. It shows a dot when an update is ready to install.
- Keep working while a command runs. Press Enter to queue the next command: queued commands wait above the prompt and run in order in the same tab when the one before finishes. You can reorder them, remove them, or clear the queue. Press Ctrl+Enter to run a command right away, in parallel, in a side shell. It starts in the tab's folder but doesn't share the tab's variables, and its card is marked Parallel.
- Show or hide the master password and confirmation while setting up or changing the vault password.
- Open vault settings from the key entry in the dropdown beside the vault lock. The lock still locks or unlocks the vault directly.
- robocopy gets its own card. While a copy runs on this computer, the card shows how much is copied out of the total, the time left and when it should finish, the last file and whether it copied, and the files being copied right now with their progress. Copies on remote computers show the same card without the total and time left, which robocopy doesn't print.
- When robocopy finishes, the card lists everything that failed, grouped by reason, with the reason for each file or folder in plain words: a folder renamed or deleted during the copy, a file open in another program, access denied, Revit backup files, Office lock files and more. Copy the list, or run the copy again leaving out the lock, temp and backup files that don't matter.

#### Changed

- The title bar's Command palette and Keyboard shortcuts buttons moved into the ⓘ menu. Ctrl+Shift+P, Ctrl+K and F1 work as before.
- Keyboard shortcuts now uses a keyboard icon in the ⓘ menu, the command palette and the shortcuts dialog.
- "Nudges and wait game settings…" in the command palette now opens Settings on Nudges and game.

#### Fixed

- Network metrics now show a green status when readings are available instead of remaining grey.

- Esc now closes a dialog after you close another dialog opened from it (for example Ignored alerts opened from Settings). Before, focus was lost and Esc did nothing.
- Opening a password-protected vault for the first time now asks you to create and confirm a master password instead of asking for one you have not set up.
- A robocopy that copied files no longer shows as failed. robocopy's exit codes 1 to 7 mean success.
- A very large robocopy copy keeps its card when it finishes, however many lines it printed.

### 1.10.0 - 2026-10-25

#### Added

- Play while you wait: when a command runs for 20 seconds or more, a button on its card opens a game of Command Breaker inside the card. It pauses whenever you click away, Esc returns to the prompt, and when the command ends the game pauses and shows the result.
- Timed nudges: turn on friendly reminders to hydrate and stretch, shortcut tips, sysadmin jokes and a few hidden easter eggs. Choose how often and which kinds in "Nudges and wait game settings…" in the command palette. Nudges wait while you type, while you're recording an incident, or while the window is minimized.

### 1.9.1 - 2026-10-24

#### Fixed

- The Alerts toolbar icon now keeps its alert count visible when only the active tab has alerts, including after closing a duplicate tab.

### 1.9.0 - 2026-10-23

#### Added

- Shared credentials: save one password in the vault and use it for several hosts that sign in with the same account. Choose "Also use it for other hosts" when you save a host's password, or create one in Settings → Sign-in and keys, then pick it under "Sign in with" in New session.
- Settings → Sign-in and keys lists your shared credentials while the vault is unlocked. You can add or remove hosts, rename or delete a credential, and update its password once for every host. BetterTerminal signs in to a linked host to check a new password before saving it. If that host can't be reached it tries the next one, and a rejection stops the update.
- On Linux hosts, a shared credential can also answer sudo.

#### Fixed

- Saving a password for a host now works when another tab to the same host is already open.

### 1.8.0 - 2026-10-23

#### Changed

- Each session detail now appears once, giving the timeline more room. The tab names the computer, the bar above the charts shows how you're connected along with the OS, shell version, user and uptime, and the working directory moves into the prompt itself, as in PowerShell.
- The local tab and command cards show the computer's name instead of "localhost".
- Incident recording sits in the bar above the charts instead of taking a row of its own, and the 15m/30m/60m range and the collapse and expand buttons sit beside the chart's time axis.
- Sessions, Disconnect, sign-in settings and End session are in the menu on the connection pill (Local, WinRM, SSH). The new-tab menu also offers Manage sessions.
- The alerts bell shows a count only when other tabs have alerts; the active tab's badge already shows its own.

### 1.7.0 - 2026-10-23

#### Added

- Linux bash tabs can switch users with `sudo su`, `sudo -i`, and related shell commands. Subsequent commands and the prompt use the selected user until `exit`; nested switches restore the previous directory and exports. Persistent helper sessions retain the switched user when resumed.

#### Fixed

- Stopping a command in a bash tab keeps the shell alive when it handles the interrupt, including while switched to another user. Ending a helper session also stops switched shells and their terminal programs.
- Resuming a helper session no longer logs duplicate history inserts, and ending active work no longer reports a stale alert refresh as an engine failure.

### 1.6.1 - 2026-10-23

#### Fixed

- Command, script and runbook cards no longer show an empty output box while running silently or after finishing without output.

### 1.6.0 - 2026-10-23

#### Changed

- Session controls now share the host, working directory and shell information row above the command entry, leaving more room for command output. They wrap when the window is narrow.

#### Fixed

- Brief Windows file locks no longer interrupt saving persistent sessions during connect or reconnect.
- Resuming or ending a disconnected WinRM session now uses its original account and offers fresh credentials when Windows cannot reuse the saved logon context, without deleting the saved password or changing the host's sign-in setting.
- Session errors display readable messages instead of raw WinRM XML, and errors already shown in a session dialog no longer also appear as oversized notifications.

### 1.5.0 - 2026-10-22

#### Added

- Remote connections now offer persistent sessions that keep shell state and running work through app closure or a network drop. Choose native WinRM persistence without installing anything, an optional per-user session helper, or a temporary session. Helper setup asks for permission and can provision its own verified runtime.
- A Sessions button above the command entry lets you find, switch, resume, and create sessions on the same host. Disconnect keeps persistent sessions available; End session explicitly stops their work and discards shell state.

#### Fixed

- First-connect sign-in settings now open in a floating dialog instead of appearing inside the command timeline.

### 1.4.0 - 2026-10-22

#### Added

- `ifconfig` on a Linux or macOS server now shows each interface as a card, with its address, prefix and MAC
  address, and its flags, MTU, traffic and any errors or drops when you open it. This also works for the
  older BusyBox layout in Alpine containers. `ifconfig -s` shows packet counters for each interface, the same
  way `netstat -i` does.
- Tab completion now works in bash sessions over SSH. Press Tab or Ctrl+Space to complete commands, file and
  folder paths, options, `$` variables, and arguments such as `systemctl` units, `git` subcommands or `apt`
  packages, using the completions installed on the server. Names with spaces are escaped for you, and it
  works while a command is still running.
- Choose how you sign in to each server. The first connection to a server always uses its password. After
  that you can pick a password each time, a saved password, or an SSH key that BetterTerminal creates for that
  server alone, and change it later from **Host settings**. Windows servers can use SSH keys too: BetterTerminal
  can turn on OpenSSH Server and PowerShell remoting over SSH for you (PowerShell 7 must be installed).
- SSH keys are rotated automatically on a schedule you set (90 days by default, adjustable per server, with an
  optional machine-wide limit). A due key is replaced the next time you connect, and **Rotate now** does it on
  demand.
- On Linux servers, `sudo` can use a saved sudo password, or a passwordless sudo rule that BetterTerminal
  installs and checks for you, so elevated commands don't keep asking.
- Servers that refuse passwords can still be connected the first time by confirming that your existing SSH
  keys should be used.

#### Changed

- `top -b` output on a Linux server now shows the same process card as `ps`: the top memory and CPU users with
  the full list behind **Show all**, or a bar chart when you sort with `-o %MEM` or `-o %CPU`. The load, CPU
  and memory summary lines are no longer shown on the card.
  `top`, `htop` and `btop` on their own still open full-screen as before.

#### Security

- Saved passwords and SSH keys are now kept in an encrypted vault protected by the PC's TPM and Windows Hello,
  or by a master password on PCs without them. SSH keys never leave the TPM unencrypted, and each key only
  works with the server it was made for. Passwords saved by earlier versions move into the vault the first
  time you unlock it.

### 1.2.0 - 2026-10-21

#### Added

- Connect to Linux servers over SSH with a normal bash shell. Choose **SSH** in the new-session dialog and enter
  `user@host` or a host alias from your SSH config. Your SSH config, agent and keys are used, and BetterTerminal
  asks for a password or passphrase only when needed. Unknown host keys ask for confirmation, and a changed host
  key is always refused.
- Linux tabs keep your working folder and exported variables between commands, stop commands with Ctrl+C, ask for
  your sudo password when a command needs it, and open full-screen programs such as `top`, `htop`, `vim` and
  `less` in a terminal card.
- Linux tabs have the metrics strip, top consumers, file manager (over SFTP), file transfers and alerts for failed
  services, full disks and pending reboots.
- Cards for everyday Linux commands, including `ps`, `top`, `pstree`, `ip`, `ss`, `ping`, `traceroute`, `dig`,
  `systemctl`, `journalctl`, `df`, `du`, `lsblk`, `free`, `fdisk`, LVM, `apt`, `dpkg`, `ufw`, `iptables`, `nft`,
  `fail2ban`, `docker`, `last`, `sudo -l`, `crontab`, `ls -l`, `grep`, `find`, web server access logs and
  `curl -v`.
- Any command that prints JSON gets a collapsible, searchable JSON view.

#### Changed

- The new-session dialog offers **WinRM**, **SSH** and **PowerShell over SSH**. The previous SSH option, which
  needs PowerShell on the server, is now called PowerShell over SSH.

### 1.1.0 - 2026-10-21

#### Added

- Feedback on cards. Each command, terminal and script card has a feedback button where you can say how
  useful the card was or how its formatting could be better, rate it, and paste or attach screenshots.
  Feedback goes to the developers privately. The command and its output are left out unless you choose to
  include them after reviewing a preview.

### 1.0.5 - 2026-10-20

#### Fixed

- Follow-up questions to Codex in Ask AI no longer fail when the session's working folder isn't a Git repository.

### 1.0.4 - 2026-10-20

#### Added

- In-app updates. Installed copies check for new versions and show available updates in the title bar and
  under **Check for updates** in the command palette. The update downloads, is checked against its published
  SHA-256 and installs silently, then BetterTerminal reopens. Portable copies link to the release page.
  This version has to be installed by hand; later versions arrive in the app.

### 1.0.3 - 2026-10-20

#### Added

- The title bar shows the installed app version.

#### Changed

- Releases are built and published automatically, with a `SHA256SUMS.txt` covering every download.
- Updated third-party dependencies.

### 1.0.2 - 2026-10-20

First published release: local, WinRM and SSH tabs, live host metrics, the command timeline with visual
output cards, paste-as-cards with the offline HTML viewer, alerts and Windows updates, the file manager and
viewer, the script and runbook library, incident recording, Ask AI with Claude Code or Codex, and the
command palette.

