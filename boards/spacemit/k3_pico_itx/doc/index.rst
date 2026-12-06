.. SPDX-FileCopyrightText: Copyright The Zephyr Project Contributors
.. SPDX-FileCopyrightText: Copyright (c) 2026 Xukai Wang
.. SPDX-License-Identifier: Apache-2.0

.. zephyr:board:: k3_pico_itx

Overview
********

The SpacemiT K3 Pico-ITX board is based on the K3 SoC with eight RV64 X100
harts. This initial port runs in supervisor mode under external SBI firmware.
The UART0 console, APLIC/IMSIC interrupts, SBI timer and eight-hart SMP have
been validated in the K3 QEMU machine. Operation on physical hardware has not
been verified.

Supported Features
******************

.. zephyr:board-supported-hw::

The initial interrupt backend routes wired interrupts to hart 0 and uses SBI
for CPU startup and IPIs. Interrupt source 512 is not mapped because the
backend uses a one-to-one source-to-EIID mapping with IDs 1 through 511.
MSI priorities follow EIID ordering. Masking an APLIC source does not withdraw
an MSI already pending in the IMSIC.

Programming and Debugging
*************************

Firmware requirements
=====================

The firmware must initialize the platform, provide SBI TIME, IPI and HSM,
set up supervisor interrupt delegation and APLIC MSI addressing, and enter
Zephyr on hart 0. The firmware must reserve the 16 MiB RAM window from ``0x102100000``
up to (but not including) ``0x103100000`` for the Zephyr image. This is a payload allocation policy, not
an assertion about the total DRAM size or a verified physical-board firmware
memory map.

UART0 requires firmware-provided clock, reset and pin configuration. If
``clock-frequency`` is absent, firmware must also configure the baud divisor
for 115200 baud before entering Zephyr. Zephyr configures the UART for 8N1.

QEMU validation
===============

The tested environment uses the ``k3-pico-itx`` machine in
`processmission/qemu <https://github.com/processmission/qemu>`_ at commit
``4437f0c7ef333aa97ac5deb7b95aedf377a471a6`` with the bundled OpenSBI v1.8.1.
The firmware DTB passed to QEMU via ``-dtb`` and Zephyr's build-time
devicetree are separate inputs. OpenSBI uses the former to discover the
platform and configure interrupt delegation and MSI addressing. The Zephyr
build uses the latter to configure the kernel and drivers.

Preparing QEMU and OpenSBI
--------------------------

Run the following commands from the Zephyr source directory in an
initialized workspace, with its Python environment and SDK available. Record the Zephyr source directory
before changing directories. Use a separate working directory outside
the Zephyr source tree. Install
the normal QEMU build dependencies, a host C compiler, Git, Ninja and the
devicetree compiler (``dtc``). Build the pinned QEMU revision for RV64:

.. code-block:: console

   export ZEPHYR_SRC="$PWD"
   export K3_WORK="$HOME/k3-qemu-work"
   mkdir -p "$K3_WORK"
   git clone https://github.com/processmission/qemu.git "$K3_WORK/qemu"
   git -C "$K3_WORK/qemu" checkout --detach 4437f0c7ef333aa97ac5deb7b95aedf377a471a6
   mkdir -p "$K3_WORK/qemu/build-k3"
   cd "$K3_WORK/qemu/build-k3"
   ../configure --target-list=riscv64-softmmu
   ninja
   export QEMU="$K3_WORK/qemu/build-k3/qemu-system-riscv64"
   export QEMU_BIOS_DIR="$K3_WORK/qemu/pc-bios"

The ``-bios default`` option uses the firmware bundled with this QEMU
revision. A separate OpenSBI build is not required for the tested setup.

Preparing the firmware devicetree
---------------------------------

Use the Linux K3 devicetree sources at commit
``97d73c8251226cf27cc6656b4c542869bb8c69fa``. Keep the Linux sources
unmodified and apply the following wrapper when compiling the firmware DTB.
The full Linux include directory supplies the devicetree binding headers.

.. code-block:: console

   git clone --filter=blob:none --no-checkout https://github.com/torvalds/linux.git "$K3_WORK/linux"
   git -C "$K3_WORK/linux" checkout --detach 97d73c8251226cf27cc6656b4c542869bb8c69fa
   export LINUX_SRC="$K3_WORK/linux"
   export LINUX_DTS="$LINUX_SRC/arch/riscv/boot/dts/spacemit"
   mkdir -p "$K3_WORK/firmware"

Save the following wrapper as ``$K3_WORK/firmware/k3-pico-itx-qemu.dts``.
It includes the Linux ``k3-pico-itx.dts`` and its SoC and pinctrl definitions.
The RAM and UART clock overrides describe QEMU model differences. The MSWI
compatible fallback is a firmware workaround; the cold-boot hart and AIA
setup are firmware configuration, not general physical K3 hardware claims.
The IMSIC geometry overrides are used for this validated firmware and QEMU
combination; their applicability to physical hardware has not been verified.

.. code-block:: dts

   #include "k3-pico-itx.dts"

   / {
       /*
        * QEMU-ONLY:
        * QEMU models 2 GiB of RAM starting at 0x102000000,
        * whereas the upstream Pico-ITX DTS describes 16 GiB
        * starting at 0x100000000.
        */
       /delete-node/ memory@100000000;

       memory@102000000 {
           device_type = "memory";
           reg = <0x1 0x02000000 0x0 0x80000000>;
       };
   };

   &uart0 {
       /*
        * QEMU-ONLY:
        * Match the reference clock of the QEMU 8250 UART model.
        */
       clock-frequency = <1843200>;
   };

   /*
    * Workaround for OpenSBI's missing K3 ACLINT MSWI compatible.
    *
    * The generic MSWI driver has been validated on QEMU.
    * Its compatibility with real K3 hardware remains unverified.
    *
    * TODO: Remove this fallback once native K3 MSWI support
    * is available in the firmware we use.
    */
   &aclint_mswi {
       compatible = "spacemit,k3-aclint-mswi",
                    "riscv,aclint-mswi";
   };

   /*
    * Zephyr expects the boot hart to match CONFIG_RV_BOOT_HART.
    * Restrict the OpenSBI cold boot hart to hart 0.
    */
   / {
       chosen {
           opensbi-config {
               compatible = "opensbi,config";
               cold-boot-harts = <&cpu_0>;
           };
       };
   };

   /*
    * Allow OpenSBI to initialize the machine interrupt domain
    * and delegate external interrupts to the supervisor domain.
    */
   &maplic {
       status = "okay";
   };

   &mimsic {
       riscv,guest-index-bits = <0>;
       riscv,hart-index-bits = <4>;
       /delete-property/ riscv,num-guest-ids;
   };

   /*
    * Describe the supervisor MSI address geometry to OpenSBI.
    */
   &simsic {
       riscv,guest-index-bits = <6>;
       riscv,hart-index-bits = <4>;
       riscv,group-index-shift = <24>;
   };

Preprocess the wrapper with the host C preprocessor and compile it with
``dtc``. The resulting DTB is the firmware input for QEMU:

.. code-block:: console

   cpp -nostdinc -undef -D__DTS__ \
     -I "$LINUX_DTS" -I "$LINUX_SRC/include" \
     -x assembler-with-cpp "$K3_WORK/firmware/k3-pico-itx-qemu.dts" \
     > "$K3_WORK/firmware/k3-pico-itx-qemu.pp.dts"
   export K3_DTB="$K3_WORK/firmware/k3-pico-itx-qemu.dtb"
   dtc -I dts -O dtb -o "$K3_DTB" \
     "$K3_WORK/firmware/k3-pico-itx-qemu.pp.dts"

Building and booting Zephyr
---------------------------

From the Zephyr source directory, build the sample with the QEMU UART clock
specified by the board's support overlay:

.. code-block:: console

   cd "$ZEPHYR_SRC"
   export K3_OVERLAY="$ZEPHYR_SRC/boards/spacemit/k3_pico_itx/support/k3-qemu.overlay"
   west build -p always -b k3_pico_itx/spacemit_k3 \
     -d "$K3_WORK/build-hello" samples/hello_world -- \
     -DDTC_OVERLAY_FILE="$K3_OVERLAY"

Using the ``QEMU``, ``QEMU_BIOS_DIR`` and ``K3_DTB`` variables set above,
boot the ELF directly:

.. code-block:: console

   "$QEMU" -machine k3-pico-itx -L "$QEMU_BIOS_DIR" -bios default \
     -kernel "$K3_WORK/build-hello/zephyr/zephyr.elf" \
     -dtb "$K3_DTB" -nographic -no-reboot

The expected output includes ``Hello World! k3_pico_itx/spacemit_k3``.
For the interactive shell, build and boot the shell sample in a separate
build directory:

.. code-block:: console

   west build -p always -b k3_pico_itx/spacemit_k3 \
     -d "$K3_WORK/build-shell" samples/subsys/shell/shell_module -- \
     -DDTC_OVERLAY_FILE="$K3_OVERLAY"
   "$QEMU" -machine k3-pico-itx -L "$QEMU_BIOS_DIR" -bios default \
     -kernel "$K3_WORK/build-shell/zephyr/zephyr.elf" \
     -dtb "$K3_DTB" -nographic -no-reboot

The commands ``help``, ``version`` and ``kernel uptime`` can be used to
verify the console and timer. To exit QEMU, press Ctrl-a followed by x.

The QEMU UART input clock is a model-specific setting. It is not a physical
K3 UART clock rate. No automatic QEMU runner or physical board flashing
procedure is provided in this initial port. Twister metadata describes
the physical board target; running it in QEMU requires the manual steps
above.
