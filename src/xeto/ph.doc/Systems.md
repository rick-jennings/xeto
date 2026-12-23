<!--
title:      Systems
author:     Mike Melillo
created:    30 Jan 2023
copyright:  Copyright (c) 2023, Project-Haystack
-->

# Systems
Systems are modeled with the [ph::System] spec. Systems are the logical structure
of buildings meant to group multiple [equips](Equips.md) that serve a similar purpose.
The members of a system do not necessarily have to be in the same physical
[ph::Space]. For example, a Chilled Water System may consist of equipment within
the Chilled Water Plant, but also Air Handlers with Chilled Water Coils fed
by that plant. Systems do not represent a physical structure unless also paired
with an [ph::PhEntity.equip] tag (e.g., if [ph::PhEntity.system] is used in
conjunction with a `plant-equip`).

# Tags
System entities should define a `siteRef` tag for their parent site. All systems
subtype from [ph::System] and are then kebab cased with other valid tags to create
the conjunct (e.g., [ph::ChilledWaterSystem]).

It is also valid for systems to define a `systemRef` tag to describe a sub-system
or primary/secondary relationship. This relationship would imply logical containment,
i.e., all members of a sub-system automatically belong to the referent system as well.


# Examples
Here are examples of a properly tagged system and member equipment:

    //chilled water system for a building
    id: @chwSys
    dis: "Chilled Water System"
    chilled
    water
    system
    siteRef: @site


    //condenser water system for a building
    id: @cwSys
    dis: "Condenser Water System"
    condenser
    water
    system
    siteRef: @site


    //chilled water plant
    id: @chwPlant
    dis: "Chilled Water Plant"
    chilled
    water
    plant
    equip
    siteRef: @site
    systemRef: @chwSys


    //condenser water plant
    id: @cwPlant
    dis: "Condenser Water Plant"
    condenser
    water
    plant
    equip
    siteRef: @site
    systemRef: @cwSys


    //water cooled chiller, co-membership in both systems
    id: @chiller
    dis: "Chiller ##"
    chiller
    equip
    siteRef: @site
    systemRef: [@chwSys, @cwSys]
    equipRef: @chwPlant
    chilledWaterRef: @chwPlant
    condenserWaterRef: @cwPlant


    //heat exchanger, co-membership in both systems
    id: @hx
    dis: "Heat Exchanger ##"
    heatExchanger
    equip
    siteRef: @site
    systemRef: [@chwSys, @cwSys]
    equipRef: @chwPlant
    chilledWaterRef: @chwPlant
    condenserWaterRef: @cwPlant


    //chilled water pump
    id: @chwp
    dis: "Chilled Water Pump ##"
    chilled
    water
    pump
    motor
    equip
    siteRef: @site
    systemRef: @chwSys
    equipRef: @chwPlant
    chilledWaterRef: @chwPlant


    //condenser water pump
    id: @cwp
    dis: "Condenser Water Pump ##"
    condenser
    water
    pump
    motor
    equip
    siteRef: @site
    systemRef: @cwSys
    equipRef: @cwPlant
    condenserWaterRef: @cwPlant


# Electrical Systems
An [ph::ElecSystem] groups the equipment, circuits, and meters supplied by
one AC electric power system, such as the 480Y/277V distribution of a
building. The system's configuration is defined once, on the system, with
the markers of a [ph.elec::ElecSystemConfig] choice. Members reference the
system with `systemRef` instead of repeating the configuration. The
system's nominal voltage is recorded once on the system too, with the
[ph.elec::ElecAcLineToLineVoltageDesignAttr] and
[ph.elec::ElecAcLineToNeutralVoltageDesignAttr] attributes.

Each member describes the conductors it connects to with the markers of an
[ph.elec::ElecConnection] choice. Read together, the system configuration
and the connection describe how the member is supplied. For example, a
motor with an [ph.elec::ElecThreePhaseConnection] in a 480Y/277V wye
system is a 480V three-phase load.

A transformer starts a new electrical system with its own configuration.
Model the system it supplies as a separate system, not as a sub-system
with `systemRef` to the upstream system. A sub-system's members also belong
to the referenced system, which would give them two configurations. Use
`elecRef` to show which equipment feeds which.

The two systems below are written as Xeto instances to show their design
voltage attributes. The `elec` and `system` markers are implied by
[ph::ElecSystem].

```xeto
// 480Y/277V electrical system
@elec480Sys: ElecSystem {
  dis: "480Y/277V Electrical System"
  threePhase
  elecWye
  siteRef: @site
  attrs: {
    ElecAcLineToLineVoltageDesignAttr { val: 480V }
    ElecAcLineToNeutralVoltageDesignAttr { val: 277V }
  }
}

// 208Y/120V electrical system, supplied by a transformer
@elec208Sys: ElecSystem {
  dis: "208Y/120V Electrical System"
  threePhase
  elecWye
  siteRef: @site
  attrs: {
    ElecAcLineToLineVoltageDesignAttr { val: 208V }
    ElecAcLineToNeutralVoltageDesignAttr { val: 120V }
  }
}
```

Members of the systems:

    //main meter, measuring all three line conductors and the neutral
    id: @mainMeter
    dis: "Main Meter"
    ac
    elec
    meter
    siteMeter
    equip
    siteRef: @site
    systemRef: @elec480Sys
    threePhase
    neutral


    //chilled water pump motor, three-phase 480V,
    //co-membership in the chilled water and electrical systems
    id: @chwpMotor
    dis: "Chilled Water Pump Motor ##"
    chilled
    water
    pump
    ac
    motor
    equip
    siteRef: @site
    systemRef: [@chwSys, @elec480Sys]
    threePhase


    //exhaust fan motor, single-phase 208V between L1 and L2
    id: @efMotor
    dis: "Exhaust Fan Motor ##"
    exhaust
    fan
    ac
    motor
    equip
    siteRef: @site
    systemRef: @elec208Sys
    elecLineToLine
    elecL1L2
