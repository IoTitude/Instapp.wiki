# Instapp and BaasBox

## Instapp

Instapp was a mobile application that was used by the [Field Installer](https://github.com/IoTitude/IOTCity/wiki/personas#field-installer) to install new metering units. It was programmed by using Ionic Framework.

The point of Instapp was to provide a tool that the Field Installer could use in order to activate and enable the just installed [KaMU](https://github.com/IoTitude/KaMU) metering unit for reading. This was done by setting the `enabled` [parameter](Data-specification) of a metering unit entry to `true`. Then the [SDN](https://github.com/OverFlowJAMK/General/wiki) controller could check if the traffic from the KaMU should be passed down the SDN network or not.

The Instapp also provided means of uninstalling a KaMU by setting `enabled` to `false`.

## BaasBox

BaasBox provided the back-end for Instapp. It was responsible for storing the installation information of the metering units.

It was also the backend for other services. KaMUs got their AdminKaMU endpoints from the BaasBox's OrientDB database and SDN controller checked the enabled status of a metering unit through a provided REST API.
