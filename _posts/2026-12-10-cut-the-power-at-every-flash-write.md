---
layout: post
title: "Cut the power at every flash write: two data-loss bugs in Zephyr ZMS and Eclipse ThreadX LevelX"
description: "A simple test, cutting the power before every flash operation and then writing again, found the same class of data-loss bug in two widely used embedded flash stores."
date: 2026-12-10
---

Embedded flash stores promise one thing above all: if the power fails in the middle of a write, you lose at most
that write, and everything already stored survives. Both stores below have power-loss tests. Both lost data anyway,
in a case those tests did not cover: **what happens on the write *after* the reboot**.

I found the first bug while building a battery-powered sensor whose event log lives in flash. The second came from
applying the same test to another store. Both fixes are open pull requests, under review at the time of writing.

## The test

The idea is old and simple. Wrap the flash driver so that it counts operations, and "cut the power" before
operation N: from then on, nothing reaches the flash. Then reopen the store as after a reset and check it. Repeat
for every N until the write completes.

```c
/* Every write, erase or status update goes through this check. */
static bool power_cut_operation_allowed(void)
{
    if (!armed)
        return true;
    if (operations_left == 0) {
        power_cut_happened = true;   /* nothing reaches the flash from now on */
        return false;
    }
    operations_left--;
    return true;
}

for (cut = 0; ; cut++) {
    format_and_fill();               /* known content, store full enough to force a copy/GC */
    arm(cut);                        /* power fails before operation `cut` */
    write_one_record();
    disarm();
    remount();                       /* as after the reset */
    check_old_records();             /* everything stored before must be intact */
    write_and_read_back_new_record();/* the step most tests leave out */
    if (!power_cut_happened)
        break;                       /* the write completed: every cut point covered */
}
```

Two refinements found more than the basic version:

- **Cut in the middle of a write**, not only between writes: let the Nth write program only its first few bytes.
  Real flash tears writes.
- **Write again after the reboot**, and read it back. A store can survive the cut and still be broken for the next
  write.

The checks are the store's own promises: every record committed before the cut is intact, at most the record in
flight is lost, and the store still accepts and returns new data.

## Bug 1: Zephyr ZMS writes over torn data

[ZMS](https://docs.zephyrproject.org/latest/services/storage/zms/zms.html) is Zephyr's newer key-value store for
flash and RRAM. It writes an entry's data first, then a small allocation table entry (ATE) that makes it valid.

If the power fails during the data write, the ATE never lands. At the next mount ZMS sets its data write pointer to
the end of the last *valid* entry, which is exactly where the torn, partly programmed bytes start. It checks that
the next ATE slot is erased, but not the data area. So the next write programs over bytes that are not erased:

| Flash | The write after the reboot |
| --- | --- |
| Flash simulator (default) | fails with `-EIO`, and keeps failing on every retry |
| NOR-like (programming can only clear bits) | **reports success, reads back wrong data** |
| NOR-like with data CRC on | reports success, then the read fails its CRC |

The middle row is the bad one: a write the application was told succeeded is silently lost.

This was reported in October as
[zephyr#121747](https://github.com/zephyrproject-rtos/zephyr/issues/121747), with a clear analysis, and confirmed on
nRF52840-style word-write flash by a second user. It was then closed by the stale bot without a fix. Zephyr's
older store, NVS, already handles the case: at mount it skips past any programmed bytes after the last entry.

**The fix** ([zephyr#128922](https://github.com/zephyrproject-rtos/zephyr/pull/128922)) does the same for ZMS. On
devices that need an erase, the mount scans the free area once, from the top down, and moves the data write pointer
past the last programmed byte. Devices without erase (such as the nRF54L15's RRAM) are unchanged. The new test
fails on `main` in three configurations and passes with the fix; the whole ZMS suite (9 configurations, 395 test
cases) passes.

## Bug 2: Eclipse ThreadX LevelX erases a block it still uses

[LevelX](https://github.com/eclipse-threadx/levelx) is the NAND and NOR wear-levelling layer of Eclipse ThreadX
(formerly Azure RTOS), and it ships inside STM32Cube. When a sector write hits a full block, LevelX copies the block to
a new one. It wrote the new block's **mapping** first and its **status** (allocated) only at the end of the copy.

A reset in between leaves the new block mapped, holding the logical block's data, but marked FREE. At the next open,
LevelX puts it on the free list. The next write to that logical block can pick that same block as its copy target
and erase it. The sectors then read back as `0xFF` with `LX_SUCCESS`. On a FileX volume this usually shows up as the
file system failing to mount after the next reboot.

This was reported as [levelx#103](https://github.com/eclipse-threadx/levelx/issues/103) (ST tracks it internally
for its own copy). LevelX's other two block movers already write the status first.

**The fix** ([levelx#106](https://github.com/eclipse-threadx/levelx/pull/106)) moves the mapping write after the
status write. A reset before the mapping now leaves the old block mapped with all its data. The new block is
leaked until the next reclaim, but nothing is lost. The new `levelx_nand_power_loss_test` cuts the power before each
of the 12 flash operations of such a write: without the fix, three cut points lose data; with it, all 12 pass, in
all 10 of LevelX's regression configurations.

The same test exposed a second, independent problem: a reset early in the copy leaves a FREE block whose first pages
are already programmed, and LevelX hands it out again without erasing it. That one gets its own issue.

## What to take from it

- **Order of metadata writes is the whole game.** In both stores the data was fine; the bug was which small record
  was written first. Write the record that makes something *usable* last.
- **Test the write after the reboot.** Both projects had power-loss tests that checked the old data survived. Neither
  wrote again afterwards, and that is where both bugs were.
- **Simulate the flash you actually ship on.** ZMS on RRAM was never affected; on NOR it silently lost data. A
  simulator option that makes re-programming AND the bits (as NOR does) turned an `-EIO` into the real failure.
- **Stale is not fixed.** A well-analysed bug report closed by a bot is still a bug, and often the cheapest one to fix.

## Status

Both pull requests are open and waiting for review: [zephyr#128922](https://github.com/zephyrproject-rtos/zephyr/pull/128922)
and [levelx#106](https://github.com/eclipse-threadx/levelx/pull/106). I'll update this post when they are merged.

<small>The fixes and tests were written with AI assistance (Claude Code), reviewed by me, and declared in each
commit as the projects require. All numbers above come from test runs on the simulators named, not from hardware.</small>
