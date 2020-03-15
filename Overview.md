# Overview

This repository contains the port of Yocto Linux to Axxia.

## Branches

Some branches are duplicates of the branches with the same name from
the Yocto Linux branch at git://git.yoctoproject.org/linux-yocto-4.1.
Those branches are

* master
* standard/base
* standard/preemp-rt
* standard/axxia/base
* standard/preempt-rt/axxia/base

The following local development branches contain commits that have not
yet been accepted by the Yocto project.

* standard/axxia-dev/base
* standard/preempt-rt/axxia-dev/base

Occasionally, some of the branches get renamed or recreated to clean
up the commit history.  This makes it impossible to update clones.
When this happens, existing clones can no longer be used.  An attempt
is made to communicate this, but because there is no connection
between clones and the repository, it is not possible to be sure
everyone gets notified.  If 'git pull' fails, try a fresh clone.

The original branch is saved in case commit history etc. is needed.
Here are the changes and the names of the saved branches.

For releases through axxia_1.12/axxia_2.12/axxia_rt_1.12/axxia_rt_2.12, use

    standard/axxia-dev/base_axxia_1.12
    standard/axxia-dev/base-2.x_axxia_2.12
    standard/axxia-dev/preempt-rt_axxia_rt_1.12
    standard/axxia-dev/preempt-rt-2.x_axxia_rt_2.12

For axxia_1.13/axxia_2.13/axxia_rt_1.13/axxia_rt_2.13, use

    standard/axxia-dev/base_axxia_1.13
    standard/axxia-dev/base-2.x_axxia_2.13
    standard/axxia-dev/preempt-rt_axxia_rt_1.13
    standard/axxia-dev/preempt-rt-2.x_axxia_rt_2.13

For releases after axxia_1.13/axxia_2.13/axxia_rt_1.13/axxia_rt_2.13 through
axxia_1.20/axxia_2.20/axxia_rt_1.20/axxia_rt_2.20, use

    standard/axxia-dev/base_axxia_1.20
    standard/axxia-dev/base-2.x_axxia_2.20
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.20
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.20

For releases after axxia_1.20/axxia_2.20/axxia_rt_1.20/axxia_rt_2.20 through
axxia_1.22/axxia_2.22/axxia_rt_1.22/axxia_rt_2.22, use

    standard/axxia-dev/base_axxia_1.22
    standard/axxia-dev/base-2.x_axxia_2.22
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.22
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.22

For releases after axxia_1.22/axxia_2.22/axxia_rt_1.22/axxia_rt_2.22 through
axxia_1.24/axxia_2.24/axxia_rt_1.24/axxia_rt_2.24, use

    standard/axxia-dev/base_axxia_1.24
    standard/axxia-dev/base-2.x_axxia_2.24
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.24
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.24

For releases after axxia_1.24/axxia_2.24/axxia_rt_1.24/axxia_rt_2.24 through
axxia_1.33/axxia_2.33/axxia_rt_1.33/axxia_rt_2.33, use

    standard/axxia-dev/base_axxia_1.33
    standard/axxia-dev/base-2.x_axxia_2.33
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.33
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.33

For releases after axxia_1.33/axxia_2.33/axxia_rt_1.33/axxia_rt_2.33 through
axxia_1.35/axxia_2.35/axxia_rt_1.35/axxia_rt_2.35, use

    standard/axxia-dev/base_axxia_1.35
    standard/axxia-dev/base-2.x_axxia_2.35
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.35
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.35

For releases after axxia_1.35/axxia_2.35/axxia_rt_1.35/axxia_rt_2.35 through
axxia_1.36/axxia_2.36/axxia_rt_1.36/axxia_rt_2.36, use

    standard/axxia-dev/base_axxia_1.36
    standard/axxia-dev/base-2.x_axxia_2.36
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.36
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.36

For releases after axxia_1.36/axxia_2.36/axxia_rt_1.36/axxia_rt_2.36 through
axxia_1.43/axxia_2.43/axxia_rt_1.43/axxia_rt_2.43, use

    standard/axxia-dev/base_axxia_1.43
    standard/axxia-dev/base-2.x_axxia_2.43
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.43
    standard/preempt-rt/axxia-dev/base-2.x_axxia_rt_2.43

For releases after axxia_1.43/axxia_rt_1.43 through axxia_1.49/axxia_rt_1.49,
use

    standard/axxia-dev/base_axxia_1.49
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.49

For releases after axxia_1.49/axxia_rt_1.49 through axxia_1.54/axxia_rt_1.54,
use

    standard/axxia-dev/base_axxia_1.54
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.54

For releases after axxia_1.55/axxia_rt_1.55 through axxia_1.59/axxia_rt_1.59,
use

    standard/axxia-dev/base_axxia_1.59
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.59

For release axxia_1.60/axxia_rt_1.60, use

    standard/axxia-dev/base_axxia_1.60
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.60

For releases after axxia_1.61/axxia_rt_1.61 through axxia_1.65/axxia_rt_1.65,
use

    standard/axxia-dev/base_axxia_1.65
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.65

For releases after axxia_1.65/axxia_rt_1.65 through axxia_1.68/axxia_rt_1.68,
use

    standard/axxia-dev/base_axxia_1.68
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.68

For release axxia_1.69/axxia_rt_1.69, use

    standard/axxia-dev/base_axxia_1.69
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.69

For releases after axxia_1.69/axxia_rt_1.69 through axxia_1.74/axxia_rt_1.74,
use

    standard/axxia-dev/base_axxia_1.74
    standard/preempt-rt/axxia-dev/base_axxia_rt_1.74

For releases after axxia_rt_1.74 through axxia_rt_1.78, use

    standard/preempt-rt/axxia-dev/base_axxia_rt_1.78

NOTE: Only the preempt-rt branch changes in a non-fastforwardable way
from 1.78 to 1.79.  After 1.78, the standard/preempt-rt/axxia-dev/base
branch reverts to the previous version of Linux (4.1.49).  This is
necessary because something in the Preempt-RT update from Yocto breaks
the iomem resource that the srio driver uses.

After that, use

      standard/axxia-dev/base
      standard/preempt-rt/axxia-dev/base

## Versions

The first number in the Axxia version number is the branch.  The 2.x
branches implement a work-around for an issue in simulation.  The
work-around is necessary to allow running multiple cores in
simulation.  Use the standard/axxia-dev/base-2.x branch or the
standard/preempt-rt/axxia-dev/base-2.x branch.  Version numbers (the
last value) on the 2.x branch match version numbers on the primary, or
1.x, branches.  Note that this only applies up to version 1.44.  From
that point on, use 1.x for simulation as well as hardware.

Yocto does not allow tags.  That being the case, here is how to git
particular versions of the Yocto kernel (from the Yocto repository, or
the Intel Github repositories on standard/axxia/base or
standard/preempt-rt/axxia/base) using commit IDs.

Note that not all tags get pushed to Yocto, so only some tagged
versions are available.

| Axxia Tag | Commit ID |
| :-------- | :-------- |
| axxi_1.1 | ? |
| axxia_rt_1.1 | ? |
