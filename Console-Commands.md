# This page will teach you about all working Console Commands, and everything you can do with them.
**This page does get updated as time goes on with new commands so you may need to revisit this page if a command you know has stopped working in your recent update.**


# All Working Commands

- ### Discord Invite Command
  Opens a direct invite to the PvP Helper discord server.

  Usage: `/discord`

  Example: `/discord`

  Has Parameters: **No**

  Requires Parameters: **No**

  Parameter Usage: **None**

- ### Hook Command
  Starts or Stops attempting to Hook to Elden Ring.

  Usage: `/hook state`

  Example: `/hook t`

  Has Parameters: **Yes**

  Requires Parameters: **Yes**

  Parameter Usage: that `state` parameter requires either a **t** or **f**. Both standing for **True** and **False**. The hook will attempt hooking when it is **True** and will stop attempting when it is **False**.

- ### Set Stats Command
  Will set the value of a supported stat

  Usage: `/set stat value`

  Example: `/set hp 100`

  Has Parameters: **Yes**

  Requires Parameters: **Yes**

  Parameter Usage: the `stat` parameter only works for supported stats. the `value` parameter only accepts **Integer Values**. Valid **Integer Values** look like { 0, 1, 2, 3, 4 }. Invalid **Integer Values** look like { 1.1, 2.2, 0.3, "hello" }. Supported Stats Include: hp, and fp.

- ### Hitbox Command
  Will show or hide active hitboxes.

  Usage: `/hitbox state`

  Example: `/hitbox` or `/hitbox show`

  Has Parameters: **Yes**

  Requires Parameters: **No**

  Parameter Usage: Valid `state` values include, { show, hide, s, h }. They will show or hide active hitboxes respectively.

- ### Custom FOV Command
  Set your FOV to a specified value.

  Usage: `/fov number`
 
  Example: `/fov 100`
 
  Has Parameters: **Yes**

  Requires Parameters: **Yes**

  Parameter Usage: the `number` parameter mostly only accepts valid Integer Values, but it will also accept the value **"reset"**. By inputting "reset" as the parameter, it will reset the fov back to its default.

- ### Custom FPS Command
  Set your FPS to a specified value.

  Usage: `/fps number`
 
  Example: `/fps 100`

  Has Parameters: **Yes**

  Requires Parameters: **Yes**

  Parameter Usage: the `number` parameter mostly only accepts valid Integer Values, but it will also accept the value **"reset"**. By inputting "reset" as the parameter, it will reset the fps back to its default.

- ### Update Command
  Update to the latest version.

  Usage: `/update`

  Has Parameters: **No**

  Requires Parameters: **No**