# Systems recovery field notes

## Windows storage migration

**Goal.** Move a Windows installation to a 2 TB SSD and restore normal startup.

**Investigation.** After cloning the drive, I investigated file system recognition and EFI startup issues. I reviewed boot configuration entries and ran DISM and System File Checker to assess Windows integrity.

**Result.** I restored Windows operation on the replacement drive. The available record supports the recovery outcome but does not isolate a single root cause.

**Takeaway.** Treat storage visibility, boot configuration and operating system integrity as separate checks. A completed clone alone does not demonstrate a successful migration.

## Legacy hardware and Linux

**Goal.** Restore the loading mechanism on a PlayStation 2 and explore Linux compatibility.

**Work.** I restored the mechanism, replaced the optical assembly and investigated read failures. I identified the hardware with PS2Ident, used Free McBoot and booted PS2 Linux 1.0.

**Result.** The loading mechanism worked and Linux booted. Reliable optical reads remained unconfirmed.

**Takeaway.** Validate mechanical operation, media access and system startup separately. Each provides evidence about a different part of the system.
