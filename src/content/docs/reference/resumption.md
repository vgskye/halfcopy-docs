---
title: Resumption
description: Resuming an interrupted transfer.
---

Halfcopy transfers are resumable.

## CLI
Receiving the same file or directory to the same directory will automatically resume the transfer. To completely cancel the transfer, delete the directory starting with `.halfcopy-recv-`.

## GUI
Receiving the same file or directory will automatically resume the transfer.
:::note
There's currently no easy way to completely cancel a transfer to halfcopy GUI. You can try deleting `.halfcopy-recv-` in the cache directory for the halfcopy app, if you can find it.
:::