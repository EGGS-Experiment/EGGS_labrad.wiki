# The Problem

Since many groups have a lot of code already in LabRAD, it is easier to integrate the two than to migrate their entire system into ARTIQ.
However, ARTIQ doesn't directly support use of the hardware outside of experiment files. For example, DDSs cannot be individually set via some GUI, and have to be set inside an experiment.
There are two real solutions: the first is to write an experiment with a main event loop inside of run() that responds to events. The other is to directly access the hardware in the same way artiq_master would. The former approach is fairly straightforward and can be done without looking too closely at ARTIQ. The latter approach requires a lot of digging through ARTIQ to understand how the backend allows experiments to use ARTIQ devices.