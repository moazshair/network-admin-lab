# Active Directory lab: OU, user, and a Group Policy that blocks Control Panel

A college lab I ran in my own lab environment, written up end to end so the steps, the reasoning and the result are all visible.

## Goal

Create an organisational unit in Active Directory, put a user in it, use Group Policy to stop that user from opening Control Panel and Settings, then sign in as that user and prove the restriction works.

## Environment

| Part | What I used |
| --- | --- |
| Server | Windows Server 2025 in VMware Workstation |
| Roles | Active Directory Domain Services, DNS |
| Domain | `moazlab.local` |
| Client for the policy test | A domain user account, signed in on the server |
| Tools | Active Directory Users and Computers, Group Policy Management Console |

## Steps

### 1. Create the OU

In **Active Directory Users and Computers**, I created an organisational unit called `it-users` under the domain. An OU is the container the policy is linked to, so every user inside it gets the policy without me touching each account.

### 2. Create the user

Inside `it-users` I created a user account (`moaztask`) and set the logon name. I put the account in the OU rather than in the default Users container, because the default container cannot have a Group Policy linked to it.

### 3. Create and link the GPO

In **Group Policy Management**, I created a policy (`IT-Policy`) and linked it to `it-users`, then edited it:

`User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings` → **Enabled**

This is a user setting, so it follows the user to whatever machine they sign in on, not just the one I configured it on.

### 4. Apply the policy

Ran `gpupdate /force` on the server to apply it immediately instead of waiting for the refresh cycle.

Because the server is also a domain controller, domain users cannot sign in to it by default. I added the account to **Allow log on locally** in the Default Domain Controllers Policy so the test login would work.

### 5. Test as the user

Signed in as the task user and tried to open Control Panel. Windows showed the restriction message instead, and `Win+R` followed by `control` was blocked the same way.

## What I learned

- The link target matters as much as the policy: a GPO has to be linked to the OU that holds the users it should affect.
- User Configuration settings follow the account, Computer Configuration settings follow the machine. Choosing the wrong half means the policy silently does nothing.
- `gpupdate /force` saves the wait, and `gpresult /r` shows which policies actually applied to the signed-in user, which is the fastest way to debug a policy that seems to be ignored.
- A domain controller is not a normal client. Testing a user policy on the DC itself needs extra rights such as Allow log on locally.
