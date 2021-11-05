# Resources

Helpful resources to get started.

## LabRAD

### Code
* Official LabRAD Repositories:
    * https://github.com/labrad
    * LabRAD manager: https://github.com/labrad/scalabrad
    * LabRAD Web GUI: https://github.com/labrad/scalabrad-web
    * Helpful LabRAD Servers: https://github.com/labrad/servers

        Contains Data Vault, Direct Ethernet Server, GPIB Device Manager, GPIB Server and Serial Server.
        Note: still written in Python 2.

* Haeffner group (UC Berkeley): https://github.com/HaeffnerLab/Haeffner-Lab-LabRAD-Tools

    Contains ScriptScanner and RealSimpleGrapher.

* Campbell Group (UCLA): https://github.com/CampbellGroup/common/tree/master/lib
* Hudson Group (Barium Experiment, UCLA): https://github.com/barium-project/barium
* TreeDict (maintained by Jayich Group, UCSB): https://github.com/Jayich-Lab/treedict
    Needed to run ScriptScanner.
    Requires Cython.

### Documentation

* LabRAD documentation by the UCs: https://github.com/AMOLabRAD/AMOLabRAD/wiki
* Markus Ansmann thesis: https://web.physics.ucsb.edu/~martinisgroup/theses/Ansmann2009.pdf

## ARTIQ

### Code
* Official ARTIQ Repositories:
    * M-Labs Github: https://github.com/m-labs/artiq/
    * Sinara Github: https://github.com/sinara-hw
    * QUARTIQ Github: https://github.com/quartiq
    * SiPyCo: https://github.com/m-labs/sipyco

        M-Labs' in-house networking protocol. Started off as artiq.protocols and spun off in ARTIQ v5.

* ndscan (Oxford): https://github.com/OxfordIonTrapGroup/ndscan

    Used to scan experiments over an arbitrary number of variables.

* oxart-devices (Oxford): https://github.com/OxfordIonTrapGroup/oxart-devices

    Device drivers for ARTIQ using SiPyCo.

* DAX (Duke): https://gitlab.com/duke-artiq/dax/

    Duke ARTIQ eXtensions (DAX). Comprehensive library that extends ARTIQ's capabilities.

* Haeffner Group (UC Berkeley): https://github.com/HaeffnerLab/artiq-work-lattice

    Useful reference in integrating ARTIQ with LabRAD.

* Jayich Group (UCSB): https://github.com/Jayich-Lab/artiq

    Another useful reference in integrating ARTIQ with LabRAD.

* Hemmerling Group (UC Riverside): https://github.com/hemmerlinglab

### Documentation
* M-Labs Github Issues: https://github.com/m-labs/artiq/issues
* M-Labs Forum: https://forum.m-labs.hk/
* General M-Labs Resources: https://m-labs.hk/experiment-control/resources/
* ARTIQ Manual: https://m-labs.hk/artiq/manual/
* SiPyCo Manual: https://m-labs.hk/artiq/sipyco-manual/
* Oxford: https://oxfordiontrapgroup.github.io/
* Jayich Group (UCSB): https://github.com/Jayich-Lab/artiq/wiki

## Tools
* Package Managers:

    * Conda Basics: https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf

    Needed for ARTIQ.

    * Nix Basics: https://nixos.org/manual/nix/stable/

    Needed for ARTIQ.


* Git Basics: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
* Batch Scripting: https://www.tutorialspoint.com/batch_script/batch_script_commands.htm
* PyQt5 Documentation: https://doc.qt.io/qtforpython-5/contents.html

    Needed to create Clients/GUIs.

* Markdown Basics: https://www.markdownguide.org/basic-syntax/

    Helpful for editing/creating wikis.

## Hardware

### General
* Basics of GPIB: https://www.contec.com/support/basic-knowledge/daq-control/gpib-communication/
* Choosing the right device interface:
    * https://www.microlink.co.uk/link.html
    * https://www.ni.com/pdf/testsummit/us/Bus.pdf

### Devices
* Toptica Python SDK: https://toptica.github.io/python-lasersdk/index.html#toptica-python-laser-sdk-documentation

### Berkeley Pulse Sequencer
* Github Repository: https://github.com/HaeffnerLab/Haeffner-Lab-FPGA
* Thaned Pruttivarasin Thesis: https://ions.berkeley.edu/publications/pruttivarasin-thesis.pdf

    Thaned Pruttivarasin created an FPGA Pulse Sequencer in use at UC Berkeley, RIKEN, and UCLA

* Publication: https://arxiv.org/abs/1507.03122 
* Opal Kelly FPGA SDK Documentation: https://docs.opalkelly.com/display/FPSDK/System+Design

    Needed to interface with FPGA.


