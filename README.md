# Maskless Photolithography

In-progress attempt to create an open source maskless lithography system for less than 2,000 USD. We are presently wrapping up the design stage and will soon begin prototype construction.

## ⚠️Operational Hazards ⚠️
Like all lithography systems, this device emits UV light. Guards will be installed to prevent UV exposure, but caution must still be exercised. Do not look directly at UV light, as it may be harmful to your eyes. Additionally, do not look into the objective output under any circumstances. The intensity may be high enough to cause damage regardless of the wavelength.

Note that while the primary UV LED has a peak at 405nm, which is generally considered to be visible, the profile of this LED is such that it can emit light as low as 370nm (but at a much lower intensity).

## ⚠️ESD Hazard ⚠️
A large number of components on this device are sensitive to damage from ESD, particularly the LEDs and DMD chipset. Note that only external ports such as the USB and power supply have ESD protection diodes. You should wear a wristband or ESD shoes when assembling the project.

## Project Sponsor & Acknowledgments
- Our budget was primarily sponsored by the [General Motors Enterprise Manufacturing Initiative](https://www.mtu.edu/enterprise/involved/enterprise-manufacturing-initiative/).
- We also used free samples which were provided by [Neoconix](https://neoconix.com/) and [Molex](https://www.molex.com/).
- Our lab space is provided by the Michigan Tech ECE Department

![GM Foundation Logo](https://www.mtu.edu/enterprise/involved/enterprise-manufacturing-initiative/images/gm-logo-350sidebar.jpg)

## Repository Overview
Our project is outlined as follows:
- `projector-board`: PCB which contains the main projector control chipset
- `led-interposer`: Aluminum PCB which contains the projector LEDs
- `dmd-interposer`: PCB for the DMD to be mounted to.
- `micromanipulator-board`: Board which contains the control circuitry for the micro manipulator.
- `power-board`: Contains a few buck converters to step down to logic levels
- `litho-part-lib`: KiCAD Library for non-standard parts used in this project.
- `optics-simulation`: Simulations of the optics train (unfortunately) using Ansys Zemax. Not needed to replicate the project, but useful if you want to modify the optics.
- `model-files`: STEP and other CAD files for all relevant components

A brief overview about how the different PCBs connect:
![Block Diagram Showcasing How the different PCBs Connect](./docs/electronics-block-diagram.png)

Mechanical design was conducted using Onshape. A work-in-progress model of the device can be found [here](https://cad.onshape.com/documents/e524ce6a261d161e1bc7c6df/w/f3abb14071970a30b045e269/e/14fc8b3599832e80162bf7e9?renderMode=0&uiState=6b2085c0a4559f2ce3059bb5), with relevant STEP files in TODO: ORGANIZE FOLDERS WITH STEP FILES.

## Documentation

Usage documentation will be provided in the repository once the project is complete.

Design history and progress for the micromanipulator can be found in the [Micromanipulator Subsystem Design and Development Report](https://docs.google.com/document/d/1YeQjQ7Fv_ZN-7Qjj036JHdM8M0WB_WJGEkCMTpWNBvc/edit?usp=sharing)

### Bill of Materials

We use Google Sheets to track our BOM. It can be found [here](https://docs.google.com/spreadsheets/d/1Og36Nu4-EQ78-ACEfe_htZpwiX-J9JZkzaQN42hvYkY/edit?gid=268323435#gid=268323435). Please email the authors for a CSV or XLSX export if you are not willing to run non-free javascript.

## Project Authors
- Andrew Kroll <[ajkroll@mtu.edu](mailto:ajkroll@mtu.edu)>
- Seth Gaboury <[srgabour@mtu.edu](mailto:srgabour@mtu.edu)>
- Brandon Lam
- Preston Butcher
- Isaac Pontier <[dipontie@mtu.edu](mailto:dipontie@mtu.edu)>

## Copyright

Copyright (C) 2026 Maskless Photolithography Authors

- All code and simulations are licensed under the GPL 3.0 or later. You can view a copy of this license in LICENSE.code.
- All hardware computer aided design "CAD files" are licensed under the CERN-OHL-S license. A copy of this license can be found in LICENSE.cad
    - All kicad, STEP, FreeCAD, etc files are covered by this license.
- Some footprints are provided by the manufacturer or a third party source. They are licensed under their respective licenses. Mainly the Ultralibrarian, SnapMedia, and TI Terms of Service. Note that the DLP series footprints were modified by us and our modifications are released under the CERN-OHL-S license except where the provisions conflict with TI Terms of Service.
    - All of these files are located in the `litho-part-lib` directory.

If you are unsure about anything, please contact the project authors.

### Additional Credits

Our design incorporates elements inspired by:
- [Carnegie Mellon Hacker Fab Stepper v2.1](https://docs.hackerfab.org/home/fab-toolkit/lithography-stepper/lithography-stepper-v2.1+-build): General concept and DMD Selection.
- [Open MLA Faos MLA](https://codeberg.org/openMLA/faos-MLA): Starting point for the optics train
