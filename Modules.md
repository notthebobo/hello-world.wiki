# Modules

Code-wise, MKS parts contain specific modules that implement the different capabilities. This page lists the different modules used by MKS and provides a brief description of their capability.  In addition, each section also identifies which parts implement that module, so, for example, you could find all part [Habitation](#habitation) modules to see which ones should be included to ensure you can make a trip of specific duration.

The Modules are divided into the following functional groups:

* [Animation](#animation)
* [Core](#core)
* [Experience](#experience)
* [Ground Construction](#ground-construction)
* [Heat](#heat)
* [KIS](#kis)
* [Life Support](#life-support)
* [Logistics](#logistics)
* [Power](#power)
* [Resource Management](#resource-management)
* [Science](#science)
* [Weight Distribution](#weight-distribution)
* [Miscellaneous](#miscellaneous)

## Animation 

Animation modules affect how the apart is animated. 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleAnimateGeneric | This module controls animation items. It's primarily used for turning on/off lights and raising antennas. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleAnimationGroup | This module controls complex groups of animation. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab), [MKS Ranger Regolith Sifter](Parts-%28Ranger-Series%29#mks-ranger-regolith-sifter),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

USIAnimation | This module provides USI-specific animation capabilities associated with the Deploy action. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Habitation Ring](Parts-%28Tundra-Series%29#mks-tundra-habitation-ring), [MKS Tundra Inflatable Storage Module](Parts-%28Tundra-Series%29#mks-tundra-inflatable-storage-module),  | 


## Core 

Core modules are associated with core KSP capabilities 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleCommand | This module provide the Command capability, allowing control of the craft. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleDataTransmitter | This module allows parts to transmit data.  Primarily related to antennae. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Power Distribution Unit](Parts-%28Duna-Series%29#mks-duna-power-distribution-unit), [MKS Tundra Power Distribution Unit](Parts-%28Tundra-Series%29#mks-tundra-power-distribution-unit), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleDecouple | This module allows for the separation of parts of a craft. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Power Distribution Unit](Parts-%28Duna-Series%29#mks-duna-power-distribution-unit), [MKS Tundra Power Distribution Unit](Parts-%28Tundra-Series%29#mks-tundra-power-distribution-unit), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab), [MKS Ranger 2.5m stack adapter](Parts-%28Ranger-Series%29#mks-ranger-2.5m-stack-adapter),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleKerbNetAccess | This module allows the user to access the KerbalNet. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleLight | This module is associated with a prt that generates light. | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Inflatable Workshop](Parts-%28Ranger-Series%29#mks-ranger-inflatable-workshop), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleOverheatDisplay | This module allows the part to display visual cues to the occurrence of overheating. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Power Distribution Unit](Parts-%28Duna-Series%29#mks-duna-power-distribution-unit), [MKS Tundra Power Distribution Unit](Parts-%28Tundra-Series%29#mks-tundra-power-distribution-unit),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleProbeControlPoint | This module allows for a Pilot in the associated part to control other command modules. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleStructuralNode | This module allows for the attachment of other parts. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleToggleCrossfeed | This module allows the disabilling and re-enablement of the flow of resources across the part. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)), [MKS Duna Agriculture Module](Parts-%28Duna-Series%29#mks-duna-agriculture-module), [MKS Ranger 2.5m stack adapter](Parts-%28Ranger-Series%29#mks-ranger-2.5m-stack-adapter),  | 


## Experience 

Expperience modules affect how experience is accumulated and reported. 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleExperienceManagement | This module allows for changing the experince of Kerbals in the associated part. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Training Akademy](Parts-%28Tundra-Series%29#mks-tundra-training-akademy), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

SpaceAcademy | This module allows for the enhancing of Kerbals experience. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Ranger Anchor Hub](Parts-%28Ranger-Series%29#mks-ranger-anchor-hub), [MKS Tundra Training Akademy](Parts-%28Tundra-Series%29#mks-tundra-training-akademy),  | 


## Ground Construction 

Ground Construction are associated with the ehavior of the Ground Construction modules, such as providing the command Workshop required to deploy GC kits 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

GroundWorkshop | GC workshops are required to deploy GC shipping containers. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Assembly Plant](Parts-%28Tundra-Series%29#mks-tundra-assembly-plant), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


## Heat 

Heat modules affect how heat is calculated and dissipated within a part 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleCoreHeat | This module controls the generation, removal, and calculation of heat related to a part of craft. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Power Distribution Unit](Parts-%28Duna-Series%29#mks-duna-power-distribution-unit), [MKS Tundra Power Distribution Unit](Parts-%28Tundra-Series%29#mks-tundra-power-distribution-unit),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleHeatPump | This module is used by the Ranger Heatpump to remove massive amounts of excesive heat. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Kerbitat (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-kerbitat-(2.5m)), [MKS Tundra Kerbitat (3.75m)](Parts-%28Tundra-Series%29#mks-tundra-kerbitat-(3.75m)), [MKS Ranger Thermal Control System](Parts-%28Ranger-Series%29#mks-ranger-thermal-control-system),  | 


## KIS 

KIS modules are associated with behavior from the Kerbal Inventory System (KIS) 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleKISItem | This module allows parts to interact with the Kerbal Inventory System [(KIS)](http://forum.kerbalspaceprogram.com/index.php?/topic/101928-112-kerbal-inventory-system-kis-129/). | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Mini-Habitation Module](Parts-%28Ranger-Series%29#mks-ranger-mini-habitation-module), [MKS Ranger Inflatable Workshop](Parts-%28Ranger-Series%29#mks-ranger-inflatable-workshop),  | 


## Life Support 

Life support modules affect how Supplies, Habitation, and Homesickness values are determined. 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleColonyRewards | Parts with this module contribute to the calculation and generation of Colony Rewards. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleEfficiencyPart | This moduleimproves the efficiencies of part associates with Greenhouse, Crusher, Smelter, and Workshop converters. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Habitation Ring](Parts-%28Tundra-Series%29#mks-tundra-habitation-ring), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleHabitation | Increases the Habitation counter. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Kerbitat (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-kerbitat-(2.5m)), [MKS Tundra Kerbitat (3.75m)](Parts-%28Tundra-Series%29#mks-tundra-kerbitat-(3.75m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleLifeSupport | This module allows for the part to contribute to the calculation of available and remaining Life Support, which is [USI-LS](http://forum.kerbalspaceprogram.com/index.php?/topic/105202-12-usi-life-support-050/) factor. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleLifeSupportExtender | This module allows increasing of values associated with the Living Module and MedBay factors of [USI-LS](http://forum.kerbalspaceprogram.com/index.php?/topic/105202-12-usi-life-support-050/). | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Medical Bay (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-medical-bay-(2.5m)), [MKS Tundra Medical Bay (3.75m)](Parts-%28Tundra-Series%29#mks-tundra-medical-bay-(3.75m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleLifeSupportRecycler | This module allows the associated part to act as a Purifier or Recycler, which are  [USI-LS](http://forum.kerbalspaceprogram.com/index.php?/topic/105202-12-usi-life-support-050/). Factors. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Kerbitat (3.75m)](Parts-%28Tundra-Series%29#mks-tundra-kerbitat-(3.75m)), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


## Logistics 

Logistics modules affect how the part interacts with the local, planetary, and orbital logistics systems 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleAutoRepairer | Parts with this module automatically repair the other partsaround them, replacing the need to EVA an engineer and manually repair the individual items. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Assembly Plant](Parts-%28Tundra-Series%29#mks-tundra-assembly-plant), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleBulkConverter | This module allows the associated part to extract all available resources into whatever containiners are available.  Used by the Sifter parts. | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Regolith Sifter](Parts-%28Ranger-Series%29#mks-ranger-regolith-sifter), [MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleOrbitalLogistics | This module allows the part to participate in Orbital Logistics. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Logistics Center](Parts-%28Duna-Series%29#mks-duna-logistics-center), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModulePlanetaryLogistics | This module allows the part to participate in [Planetary Logistics](Functions-%28Logistics%29#planetary-logistics-surface-wide). | 

Used In Part(s) | 
:-------------| 
[MKS Duna Logistics Center](Parts-%28Duna-Series%29#mks-duna-logistics-center), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

USI_ModuleFieldRepair | This module allows the :gear:`Machinery` to be manually replaced/filled by an Engineeron EVA or automatically by parts with the ModuleAutoRepairer module. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

USI_ModuleRecycleBin | This module allow the part to convert input resources back into their component resources. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Nuclear Fuel Plant](Parts-%28Tundra-Series%29#mks-tundra-nuclear-fuel-plant), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

USI_ModuleResourceWarehouse | This module allows the storing of USI resources.  Used by the inflatable storage modules (iSM). | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Inflatable Storage Module](Parts-%28Ranger-Series%29#mks-ranger-inflatable-storage-module), [MKS Tundra Inflatable Storage Module](Parts-%28Tundra-Series%29#mks-tundra-inflatable-storage-module),  | 


## Miscellaneous 

Logistics modules affect how the part interacts with the local, planetary, and orbital logistics systems 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

MKSModule | Command Module | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


## Power 

Power Modules affect how power consumption and generation are determined 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModulePowerCoupler | This module allows the associated part to accept or passon :zap:`ElectricCharge`. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModulePowerDistributor | This module allows parts to tranmist or pass on :zap:`ElectricCharge`. | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Scout-200 Power Pack](Parts-%28Ranger-Series%29#mks-ranger-scout-200-power-pack), [MKS Tundra Power Distribution Unit](Parts-%28Tundra-Series%29#mks-tundra-power-distribution-unit),  | 


## Resource Management 

Resource Management Modules affect how resources are produced and consumed 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

FSfuelSwitch | Allows storage of different combinations of resources that can be changed in the VAB/SPC or in-game | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Inflatable Storage Module](Parts-%28Ranger-Series%29#mks-ranger-inflatable-storage-module), [MKS Tundra Inflatable Storage Module](Parts-%28Tundra-Series%29#mks-tundra-inflatable-storage-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

FStextureSwitch2 | Allows the decals and skis to be changed in the VAB/SPC or in-game | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Inflatable Storage Module](Parts-%28Ranger-Series%29#mks-ranger-inflatable-storage-module), [MKS Tundra Inflatable Storage Module](Parts-%28Tundra-Series%29#mks-tundra-inflatable-storage-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleResourceConverter_USI | This module allows for the conversion of specific USI resources. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleResourceDistributor | This module allow the part manned part to extract materials from the planetary logisitics 'warehouse'. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleResourceSurveyor | This module allows the part to survey planets or asteroids for resources. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Tundra Pioneer + Logistics Module](Parts-%28Tundra-Series%29#mks-tundra-pioneer-+-logistics-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleSwapOption | This module provides a means to change the functionality associated with the part. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)), [MKS Duna Agriculture Module](Parts-%28Duna-Series%29#mks-duna-agriculture-module), [MKS Duna Agriculture Module](Parts-%28Duna-Series%29#mks-duna-agriculture-module),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleSwappableConverter | This module allows the functionality of the various 'bays' to be changed in the field, at a cost. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleSwappableConverterNew | This module allows the functionality of the various 'bays' to be changed in the field, at a cost. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)), [MKS Duna Agriculture Module](Parts-%28Duna-Series%29#mks-duna-agriculture-module),  | 


## Science 

Science Modules affect how science is produced, collected, and reported. 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleScienceContainer | This module allows the part to store Science. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleScienceConverter | This module convert science into data. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleScienceLab | This module allows the part to process Science. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Refinery](Parts-%28Tundra-Series%29#mks-tundra-industrial-refinery), [MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab), [MKS Ranger Comm-Lab](Parts-%28Ranger-Series%29#mks-ranger-comm-lab),  | 


## Swap 

Science Modules affect how science is produced, collected, and reported. 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleSwapControllerNew | This module provides a means to change the functionality associated with the part. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)), [MKS Duna Agriculture Module](Parts-%28Duna-Series%29#mks-duna-agriculture-module),  | 


## Weight Distribution 

Weight Distribution modules affect how parts interact (or don't) with the KSP physics model 

Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleWeightDistributableCargo | This module allows the part to have its mass  dynamically redistributed across the craft. | 

Used In Part(s) | 
:-------------| 
[MKS Ranger Inflatable Workshop](Parts-%28Ranger-Series%29#mks-ranger-inflatable-workshop), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

ModuleWeightDistributor | This module allows the part to dynamically redistribute the mass to that it is centered in the craft. | 

Used In Part(s) | 
:-------------| 
[MKS Duna Pioneer Module](Parts-%28Duna-Series%29#mks-duna-pioneer-module), [MKS Ranger Anchor Hub](Parts-%28Ranger-Series%29#mks-ranger-anchor-hub),  | 


Module Name | Description | Used In Part(s) | 
:----------- |:------------|:-----------------| 

USI_InertialDampener | This module allows for the mass to be 'discounted' when physics is initiate, resulting in a stable craft on the ground upon resumption of a scene. | 

Used In Part(s) | 
:-------------| 
[MKS Tundra Industrial Regolith Sifter](Parts-%28Tundra-Series%29#mks-tundra-industrial-regolith-sifter), [MKS Tundra Mobile Workshop (2.5m)](Parts-%28Tundra-Series%29#mks-tundra-mobile-workshop-(2.5m)),  | 


