Unfortunately, Virtual Box doesn't support Wayland currently (see [greenisland/greenisland#136](https://github.com/greenisland/greenisland/issues/136)).

You can use QEMU to run Papyros like this:

    qemu-system-x86_64 -enable-kvm -m 1GB -vga qxl -cdrom /path/to/papyros.iso

Or if you have a disk image with Arch/Papyros installed:

    qemu-system-x86_64 -enable-kvm -m 1GB -vga qxl /path/to/papyros.cow

(Note that at the moment, there's a bug that results in the shell not starting, see [papyros/papyros-shell#179](https://github.com/papyros/papyros-shell/issues/179)).