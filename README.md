# Active Directory and Group Policy lab

I built a small Windows domain at home to practise the work of an IT support or SOC admin: users and groups, password rules, and pushing settings to the machines with Group Policy. Everything below runs on my own laptop in VMware, and every screenshot is from my lab.

## The lab

| Part | Details |
| --- | --- |
| Domain | test.local |
| Domain controller | PDC, 192.168.1.2 |
| Server | Windows Server 2025 Datacenter Evaluation |
| Clients | PC-10 at 192.168.1.27 (Windows 10) and PC-11 at 192.168.1.15 (Windows 11) |
| Runs on | VMware Workstation on my laptop |

The clients use PDC as their DNS server. That is how a Windows machine finds the domain when it joins it.

## The domain controller

A domain controller is the server that keeps the list of users and decides who can log in to which machine.

![Domain controller properties](images/domain-controller.png)

The picture shows the server is called PDC, it belongs to the domain `test.local`, and its network card has the address 192.168.1.2. I gave the server a fixed address because the clients use it as their DNS server, so the address must not change.

It also says "Not activated". That is only because I am running the free evaluation copy of Windows Server, and it does not stop the lab from working.

## Users, groups and organisational units

An organisational unit (OU) is a folder in Active Directory. I put users and computers in a folder so I can give one rule to the whole folder instead of one user at a time.

![Active Directory structure](images/ad-structure.png)

I made one OU per department (HR, IT and SALES), one OU called `groups`, and one OU called `Computers` with the two clients PC-10 and PC-11 inside it. Each department has two users and one group.

![Group membership](images/group-membership.png)

Each user is a member of their department group. I used those groups later to choose who a policy applies to.

## Password and lockout policy

Windows can enforce the password rules from one place instead of on every machine.

![Password policy](images/password-policy.png)

Passwords must be at least 6 characters, must include upper case, lower case and a number, expire after 60 days, and Windows remembers the last 3 passwords so they cannot be reused straight away. This is in the Default Domain Policy, so it applies to every user in the domain.

![Account lockout policy](images/account-lockout.png)

The lockout part stops someone guessing a password. After 5 wrong tries the account locks for 30 minutes, and the counter of wrong tries goes back to zero after 10 minutes. I also turned on "Allow Administrator account lockout", so the built-in Administrator account can be locked too.

## Hiding parts of Windows with Group Policy

Group Policy lets me change a setting on many machines from the server instead of clicking on each machine.

![Hide Programs and Features](images/gpo-hide-programs-and-features.png)

This policy takes "Programs and Features" out of Control Panel, so a normal user cannot uninstall software. The setting is called "Hide 'Programs and Features' page" and it is set to Enabled.

![Remove Properties from the Computer icon](images/gpo-remove-computer-properties.png)

This one removes the Properties option from the right click menu of the Computer icon, so users cannot open System Properties. The setting is "Remove Properties from the Computer icon context menu" and it is set to Enabled.

## Letting one user out of a policy

The external storage policy stops users from writing to USB drives. Mohamed Zohdy in HR needs a USB stick for his work, so instead of moving him out of the HR folder I kept the policy on the folder and gave him a Deny on the "Apply group policy" permission. Windows then skips that one policy for him and keeps it on for everyone else in HR.

![gpresult for Mohamed Zohdy](images/gpresult-hr-user-denied.png)

This is `gpresult` run as Mohamed Zohdy on his machine. His applied policies are at the top, and "RM external storage" is in the list of policies that were not applied, with "Filtering: Denied (Security)" under it. So the policy is linked and working, and it is only switched off for him.

![gpresult for Salma Mohamed](images/gpresult-hr-user-applied.png)

This is the same command run as Salma Mohamed, the other HR user. Here "RM external storage" is in her applied list, so the block is on for her. The two pictures next to each other show the exception works.

## Pushing a shortcut to every desktop

A Group Policy preference can put a shortcut on the desktop of every user in a folder.

![Shortcut on the Windows 10 client](images/desktop-shortcut-windows-10.png)

I made a shortcut to the HR app and added it in the user settings of the HR policy. After I ran `gpupdate` on the client, the shortcut was on the desktop, and I did nothing by hand on the machine. The red arrows in the picture point at the shortcut and at Microsoft Edge beside it.

![Shortcut on the Windows 11 client](images/desktop-shortcut-windows-11.png)

This is the same policy on my other client, which runs Windows 11. The shortcut showed up there the same way after `gpupdate`. For me the point is not the link itself, it is that one policy put the shortcut on both machines, on two different versions of Windows, with no step on the client.

## Settings for the computer, not the user

Group Policy has two halves. The user settings follow the user to whatever machine they log in to, and the computer settings stay with the machine, whoever logs in.

![gpresult for the computer](images/gpresult-computer-settings.png)

This is `gpresult /r /scope computer` on PC-10, run as the administrator. It shows the machine's own settings: the computer is CN=PC-10 in the Computers OU, and the policies applied to it are Default Domain Policy, addlocaladmin, RM properties, Local admin USER and Allow ping traffic.

Two of those are the usual jobs for a new workstation. "addlocaladmin" adds a domain group to the local Administrators group on the PC, so the IT staff can manage the machine without a local password. "Allow ping traffic" opens the firewall for ping, so the PC answers ping and I can check from the server that it is reachable.

![Local Administrators group](images/local-admins-group.png)

This is `net localgroup Administrators` on the same machine. The members are Administrator, the local account AmedSamir, TEST\Domain Admins and TEST\IT-GROUP. The last line is the important one: TEST\IT-GROUP is a group from the domain, and it is now a member of the local Administrators group on this PC because the policy put it there. That is the difference between a policy that is only applied and a policy that actually changed something.

I did the same job by hand with two small scripts, and they are in the [scripts](scripts) folder.

[`scripts/domain-group.bat`](scripts/domain-group.bat) is one line:

```
net localgroup Administrators IT-GROUP /add
```

`net localgroup` is the Windows command that manages local groups on a machine. `Administrators` is the group on this PC that gives full control of it. `IT-GROUP` is a group from the domain, not a local account, so every member of IT-GROUP gets admin rights on this workstation. `/add` adds it. Nobody has to log in to the machine and click anything: the policy runs the line, and the IT staff have admin rights on the PC from then on.

[`scripts/localadmin.bat`](scripts/localadmin.bat) is two lines and does the same thing with a local account:

```
net user itadmin ******** /add
net localgroup Administrators itadmin /add
```

The first line creates a new local user called itadmin on this machine, with that password. The second line puts that new local account into the local Administrators group, so it can manage the PC. The password was removed before I published this, so put your own in place of the asterisks if you run it.

![Ping from the domain controller](images/ping-firewall.png)

Windows blocks ping by default. These are two pings from the domain controller to the clients: PC-11 answers at 192.168.1.15 and PC-10 at 192.168.1.27, four packets each and no loss. Replies coming back means the firewall rule is really open on the machine, not only that the policy was applied.

## The Command Prompt rule

This policy blocks the Command Prompt for users, so they cannot open it and run commands.

![Command prompt blocked](images/command-prompt-blocked.png)

When the policy is on, opening Command Prompt shows "The command prompt has been disabled by your administrator" and it closes.

I keep the link of this policy switched off most of the time, because I need Command Prompt on my own lab machines to do the work. I turn the link on when I want to test the rule, take the screenshot, and turn it off again. That is why "disable cmd" shows as "Disabled (Link)" in the gpresult output: the policy exists and is linked to the HR folder, but the link is off on purpose. The second policy in that list, "clp fonts only", is switched off for the same reason.

![gpresult showing the policies that are switched off](images/gpresult-hr-user-applied.png)

The picture above also shows where the restriction comes from. It is a Group Policy on the domain, not a setting someone changed by hand on the machine.

## What I learned

- A policy only reaches a user or a computer if the folder they sit in has the policy linked, and the link is enabled. `gpresult` is the fastest way to see what actually reached a machine.
- A Deny on "Apply group policy" is a clean way to make one exception without moving a user out of their department folder.
- Group Policy preferences can push things like shortcuts to many machines at once, and they need no script on the client.
- Some settings belong to the user and some belong to the computer. `gpresult /r` shows the user half by default, and `/scope computer` shows the other half.
- Testing a restriction and then switching it off is normal in a lab. Writing down why it is off is the part that stops it looking like a mistake.
