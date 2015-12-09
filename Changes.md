# Axxia Linux Changes

# Linux 1.19/2.19 Changes

* Enable the Axxia GPDMA driver in 5600 and XLF.
* Suppport for DDR retention resets on 5600 and XLF.
* In the FEMAC driver, call disable_irq() to synchronize with pending
  and active interrupt threads before calling free_irq() to avoid a
  possible dead lock.
* Replace the use of __this_cpu_ptr() (now depricated) with
  raw_cpu_ptr() in the Axxia 5500 gic driver.
* Make AXXIA_NCR_RESET_CHECK a Kconfig option and define it in the
  Axxia configurations.
* Clean up the mapping of dickens.
* Move the Axxia NCR driver's header file to include/linux.
* Backport an update to the pl011 serial driver to avoid a console
  lockup in simulation.

# Linux 1.18/2.18 Changes

* Add configurations with SMP disabled, and fix build problems when
  SMP is disabled.
* Enable the MTC and TRNG drivers for XLF.

# Linux 1.17/2.17 Changes

* Cleaned up the NCR driver and removed unneccesary locks.
* Turn off auto localversion in 5500 configurations.
* Remove big-endian ARM configurations (no longer supported).

# Linux 1.16/2.16 Changes

* Updated XLF device trees to boot 12 cores on XLF emulation.

# Linux 1.15/2.15 Changes

* Updated PCIe funciton calls for 5500.

# Linux 1.14/2.14 Changes

* Rebased to the Yocto branches that got accepted.

# Linux 1.13/2.13 Changes

* Rebase to the latest Yocto, Linux 4.1.2 to 4.1.8.

# Linux 1.12/2.12 Changes

* Add spidev generic device entry.
* Use all 12 avaialble cores in XLF emulation.

# Linux 1.11/2.11 Changes

* Clear legacy interrupts in the X9 PCIe driver.

# Linux 1.10/2.10 Changes

* Remove mmc in X9/XLF simulation as it isn't supported.

# Linux 1.9/2.9 Changes

* Add mdio support.

# Linux 1.8/2.8 Changes

* Add CONFIG_GPIO_SYSFS and CONFIG_SPI_SPIDEV to the X9/XLF
  configurations.

# Linux 1.7/2.7 Changes

* Remove PCIe support from the simulation device trees for 5500.  PCIe
  will be enabled when it boots.

# Linux [11.8.]1.6/[11.8]2.6 Changes

* Add support for 5500.
* Update the version number scheme.  The first two values (11 and 8 in
  this case) don't provide any useful information -- and when
  LOCALVERSION is too long, it gets truncated.

# Linux 11.8.1.5/11.8.2.5 Changes

* Add a device tree for XLF simulation with 16 cores.
* Only boot 8 cores on XLF emulation when using the 12 cores device trees.

# Linux 11.8.1.4/11.8.2.4 Changes

* Configuration file updates for XLF.

# Linux 11.8.1.3 Changes

* Default and debug configurations for Preempt-RT.

# Linux 11.8.1.2 Changes

* Added PCIe DW MSI support to X9.
* Device tree and config file updates.

# Linux 11.8.1.1 Changes

* Original Axxia port.
