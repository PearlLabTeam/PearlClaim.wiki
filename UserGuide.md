# PearlClaim User Guide

If you are a player on a server that utilizes PearlClaim, a land claiming plugin that may be new or unfamiliar to you,
you may find it challenging to use at first. However, there is no need to worry, as we are here to provide a
step-by-step guide on how to use this system effectively. To navigate through the guide, please refer to the table of
contents provided below. Our aim is to ensure that you can make the most out of PearlClaim and enjoy a seamless gaming
experience.

## Table of Contents

- [Claiming Land with a Command](#claiming-land-with-a-command)
- [Claiming Land with a Block](#claiming-land-with-a-block)
- [Accessing Claim Menu](#accessing-your-claims-menu)
- [Claim Flags](#claim-flags)
- [Copying Claim Data](#copying-claim-data)
- [Modifying Claim Members](#modifying-claim-members)
- [Modifying Claim Roles](#modifying-claim-roles)
- [Access Claim Storage](#accessing-claim-storage)
- [Deleting a Claim](#deleting-a-claim)
- [Storing a Claim](#storing-a-claim)
- [Upgrading a Claim Size](#upgrading-a-claim-size)

<br><br>
___

# Claiming Land with a Command

PearlClaim provides a command that allows you to claim land with ease. To claim land, you must first open chat
and type the following command:

```
/claim create
```

This will open a GUI that will contain the claim presets that are available to you. You can select a preset by clicking
on it. Once you have selected a preset, you will be prompted, with an animation block that will follow you around, to
establish
a center point for your claim. You can do this by simply standing on the block that you wish to be the center of your
claim, and sneaking
on top of it. If you want to cancel the creation of the claim, you can do so by left clicking on any other block. If
your claim doesn't
overlap with any other or interact with any restricted areas, you will be prompted with a confirmation message saying
you have
successfully created a claim.

<br><br>
___
# Claiming Land with a Block
To claim land with a block is much simpler than using a command. All you have to do is hold the claim block in your hand
and place it where you want the center of the claim to be. If evrything goes well, you will be prompted with a message saying
you have successfully created a claim. Keep in mind that if you want to store your claim to place it somewhere else, it will 
go to your claim preset storage. It won't go back to a claim block. Next time you want to place it, you will have to use the
command to do so.

<br><br>
___

# Accessing Your Claims Menu
To access your claims menu, you must first open chat and type one of the following commands:

```
/claim
/claim config
```

If you are inside a claim, and you have permission to modify it, you will be prompted with a GUI that will allow you to
modify the claim. If you are not inside a claim, you will be prompted with a message saying you are not inside a claim.
PearlClaim comes with a default GUI view but if the server owner has configured a custom GUI view, you will be prompted
with that instead. The GUI will looking something like this:

![Claim Menu](https://imgur.com/OLgu5Oa.png)

<br><br>
___

# Claim Flags
PearlClaim comes with a variety of flags that can be used to modify the behavior of a claim. These flags can be found
either inside the menu or by typing the following command:

```
/claim flags
```

This will open a GUI that will contain all the flags that are available to you. You can select a flag by clicking on it.
You can toggle a flag by clicking on it. If you want to see what a flag does, you can hover over it with your mouse and 
a description will appear. If the flags GUI hasn't been modified, it should look something like this:

![Claim Flags](https://imgur.com/JJVbYae.png)

<br><br>

___

# Copying Claim Data

PearlClaim allows you to copy claim data from one claim to another. To do this, you can access it through the GUI or by typing the
following command:

```
/claim copy
```

This will open a GUI that will contain all the claims that are available to you. You can select a claim by clicking on it.
Once you have selected a claim, you will be prompted with a message saying you have successfully copied the claim data from
the claim you selected. Keep in mind that you can only copy claim data from a claim that you own. 

<br><br>
___

# Modifying Claim Members

PearlClaim allows you to modify the members of a claim. To do this, you can access it through the GUI or by typing the
following command:

```
/claim members
```

This will open a GUI that will contain all the members of the claim you are currently in. You can toggle a member's
role by clicking on it. Currently, there is only two roles to switch between: member and admin. If the members GUI hasn't
been modified, it should look something like this:

If you wish to either add, remove, or clear all members, you can do so by typing the following commands:

```
/claim members + <player> 
/claim members - <player>
/claim members clear
```

<br><br>

___

# Modifying Claim Roles

PearlClaim allows you to modify the roles of a claim. To do this, you can access it through the GUI or by typing the
following command:

```
/claim role <member/admin>
```

This will open a GUI that will contains all the permissions that are available for that role. You can toggle a permission
by clicking on it. If the roles GUI hasn't been modified, it should look something like this:

![Claim Roles](https://imgur.com/jnXP5gK.png)

<br><br>

___

# Accessing Claim Storage

PearlClaim allows you to have virtual storages inside your claims. To access your claim storage, you can either access it
through the GUI or by typing the following command:

```
/claim storage
```

This will open a GUI that will contain all the storages that are available to you. You can select a storage by clicking on it.
Once you have selected a storage, the storage itself will open. 

![Claim Roles](https://imgur.com/hUdPhL3.png)
![Claim Roles](https://imgur.com/30qvhWM.png)

<br><br>

___

# Deleting a Claim

PearlClaim allows you to delete a claim. To do this, you can access it through the GUI or by typing the following command:

```
/claim delete
```

If you used the command, you will need to retype the command to confirm the deletion of the claim. If you used the GUI,
it will delete the claim immediately.

![Claim Roles](https://imgur.com/cJMmty6.png)

<br><br>

___

# Storing a Claim

PearlClaim allows you to store a claim. To do this, you can access it through the GUI or by typing the following command:

```
/claim store
```

By storing a claim, you avoid the complete deletion of your claim. It will, instead, be stored in your claim presets along
with all its data from the storage. If you want to retrieve your claim, you will have to use the `/claim create` command again.

![Claim Roles](https://imgur.com/JhFeGgR.png)

<br><br>

___

# Upgrading a Claim Size

PearlClaim allows you to upgrade the size of a claim. To do this, you can access it through the claim's menu. If you are
inside a claim, and you have permission to modify it, you will be prompted with a GUI that will allow you to modify the
claim's radius. If you are not inside a claim, you will be prompted with a message saying you are not inside a claim. PearlClaim
comes with a default GUI view but if the server owner has configured a custom GUI view, you will be prompted with that
instead. The GUI will looking something like this:

![Upgrade GUI](https://imgur.com/viPXbyC.png)

<br><br>