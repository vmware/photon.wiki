A central motivation behind the development of Photon OS is producing a minimalist operating system that delivers performance in a cloud-native stack.

The performance gains from Photon OS are particularly acute when Photon OS runs on VMware ESXi, which can be part of either Photon Platform or a vSphere private cloud. 

In the version of Photon OS that comes in the OVA format, the Linux kernel is optimized to run in VMware ESXi. The package name of the kernel is `linux-esx`. Paravirtualized features, improved boot times, enhanced run-time performance, and general kernel optimizations turn Photon OS into a hyperfast virtual machine on the ESXi hypervisor. Photon OS is also built with open-vm-tools, which makes it optimized for ESXi out of the box. 

To achieve these gains in performance, VMware engineers modified Linux kernel configurations, boot parameters, and kernel source code. This section presents an overview of these modifications and briefly discusses their effect on performance when the OVA version of Photon OS runs in ESXi. 

## Optimizations Using Paravirtualization

Paravirtualization, or PV, optimizes Photon OS for ESXi by making the operating system virtualization-aware. The paravirtualized features in Photon OS include stolen time accounting, the PV scheduler clock, and the PV clocksource. 

Stolen time is the time stolen from the guest process when the vCPU is scheduled out of the physical CPU to run other tasks. Stolen time is defined as the time a vCPU would have spent running guest code, but was unable to because CPU resources were unavailable. Stolen time accounting keeps track of this time to improve process accounting and scheduler fairness in a guest. The stolen time information is used by the guest OS scheduler and reported to the guest user space processes on demand. The virtual machine monitor checks for any accumulated stolen time and updates the clock before resuming guest execution, ensuring the guest always has an up-to-date stolen time value.

The scheduler clock is one of the hottest code paths in a Linux kernel. The `sched_clock` path is mostly used in scheduling and time stamping. The native scheduler clock starts working in the middle of an architecture initialization code, after the hardware timer is set up. The native scheduler clock also includes code to handle CPU frequency updates---code that is superfluous in a virtualized scenario. To avoid these drawbacks, Photon OS implements a PV `sched_clock` to deliver accurate kernel boot time reporting by eliminating time drifting during boot process. The PV scheduler clock also reduces context switching overhead to improve performance. 

The clock source provides a timeline for the system that tells you where you are in time. In Linux, it is used by monotonic and real-time clocks. Systems with existing clock-source implementations contain several disadvantages: an invalid zero point; time drifting; and a propensity to switch clock sources during the boot process to find the best one. Each clock switch increases boot time. The paravirtualized version of the clock source in Photon OS always takes priority during the boot process and it contains a proper zero point. The result: slightly faster boot times. 

## Boot Time Improvements

Boot time improvements stem from removing all device drivers and kernel subsystems that go unused when Photon OS runs in ESXi--for example, power management, suspend to RAM, hibernate, CPU frequency scaling, and most of the ACPI features. 

Photon OS also refrains from probing known PCI devices, instead scanning the list of existing devices. In addition, the asynchronous root file system mount does not wait for known devices to complete their probing. 

Photon OS removes unnecessary timeouts dictated by hardware and neither reseeds nor verifies RDRAND instructions when ESXi supports it. 

Finally, some device drivers, such as the vmxnet3 serial port, are built as modules instead of as part of the kernel so that they load in parallel during system boot.

## General Kernel Optimizations

General kernel optimizations include changes to the default settings for kernel preemption, TTY-based group scheduling, timer tick handling, transparent huge page, and the I/O scheduler. 

Kernel preemption is the ability to schedule out a task while it is running in kernel mode. Although kernel preemption improves response time, it affects throughput and slows down critical paths in the Linux kernel because of the increased overhead. Since preemption is typically discouraged in server workloads, Photon OS disables preemption using the kernel configuration option set as `PREEMPT=n`. 

Another feature that can dramatically impact forking servers is task auto-grouping. It groups tasks by TTY, to improve perceived responsiveness on an interactive system. On a server with a long running forking daemon, this will tend to keep child processes from migrating away as soon as they should. Photon OS disables the `SCHED_AUTOGROUP` option in the kernel configuration to improve performance. 

Photon OS uses the idle tickless mode with the timer frequency scaled down to 250Hz to improve performance in virtualized environments. 

Photon OS updates the `TRANSPARENT_HUGEPAGE` kernel option so it is always enabled. The transparent huge page kernel option automatically starts using large pages for dynamically allocated memory to enhance performance by reducing the pressure on the system's translation look-aside buffer (TLB), which speeds up memory access when Photon runs in a hypervisor.  

VMware ESXi uses an asynchronous intelligent IO scheduler. Since ESXi does its own sorting, into its own disk queues, there's little point in a guest OS attempting the same work--it can introduce latency,  waste some CPU cycles, or slow down IO operations between the hypervisor and its back-end storage. Photon OS uses the NOOP IO scheduler to add IO requests to a FIFO queue and assumes IO performance optimization will be handled by the hypervisor, boosting run-time performance.

