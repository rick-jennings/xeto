<!--
title:      Weather
author:     Brian Frank
created:    13 Apr 2021
copyright:  Copyright (c) 2021, Project-Haystack
-->

# Overview
Haystack standardizes the modeling of weather stations and their
associated observations.  The stations themselves are modeled using
the [ph::WeatherStation] spec.  The observations are modeled as
normalized [points](Points) that reference their station with the
[ph::PhEntity.weatherStationRef] tag.

# Stations
Weather stations model a geographic location where observations are
taken.  Stations might be an official government location; for example in
the US the NOAA provides an extensive database of station locations and their
associated data.  Many online weather services are virtual and approximate
data using several physical stations.

A weather station installed at a site, such as a rooftop station wired
to the building automation system, is equipment rather than a weather
station entity.  Model it as an [ph::Equip] whose points reference it with
[ph::PhEntity.equipRef].  Its points use the same point specs as the
points of a weather station entity.  Because they do not have
[ph::PhEntity.weatherStationRef], a filter on that tag does not find
them; find them through the equip like any other equip's points.

All weather stations must define the [ph::PhEntity.weatherStation] marker tag along
with the appropriate [ph::PhEntity.geoPlace] tags.  The [ph::PhEntity.tz] tag must also be defined.

Here is an example of a weather station entity:

    id: @richmond
    dis: "Weather for Richmond VA"
    weatherStation
    geoCoord: C(37.542979,-77.469092)
    geoCity: "Richmond"
    geoCountry: "US"
    geoState: "VA"
    tz: "New_York"

When a weather station is available for a site, the site should define
the [ph::PhEntity.weatherStationRef] tag to model the relationship.

# Points
Weather observation points use the same point specs as any other sensor.
For example, an air temperature reported by a weather station is an
[ph.points::AirTempSensor], like any other air temperature sensor, whether
in a duct, a zone, or the open atmosphere.  The list below gives the most
specific spec for each standard weather point.

All weather observation points must define the following tags:
  - [ph::PhEntity.weatherStationRef]: weather station that observes the point
  - [ph::PhEntity.sensor]: all observation points are considered sensor points

The [ph::PhEntity.weatherStationRef] tag identifies where a reading comes from,
not what it measures.  A weather point's [ph::Point.pointSubject] is the phenomenon
it measures, if any, such as [ph::Air], [ph::Wind], or [ph::Solar].  Points
such as cloudage, precipitation, and visibility have no subject.  Air points
also define the [ph::PhEntity.atmospheric] marker to locate the air in the
open atmosphere, in the same way that [ph::PhEntity.zone] locates air in a zone.

Additionally the standard point tags must be defined including [ph::PhEntity.point],
[ph::PhEntity.kind], [ph::PhEntity.unit], and [ph::PhEntity.enum].

The following are the standardized weather points that may be defined
for a given station, with the spec each one fits:

  - [ph.points::AtmosphericAirTempSensor]: dry bulb temperature in °C or °F
  - [ph.points::AtmosphericAirWetBulbSensor]: wet bulb temperature in °C or °F
  - [ph.points::AtmosphericAirFeelsLikeSensor]: apparent temperature in °C or °F
  - [ph.points::AtmosphericAirDewPointSensor]: dew point temperature in °C or °F
  - [ph.points::AtmosphericAirHumiditySensor]: relative humidity in %RH
  - [ph.points::AtmosphericAirEnthalpySensor]: total heat content in kJ/kg or BTU/lb
  - [ph.points::AtmosphericAirPressureSensor]: barometric pressure in
    millibar or inHg
  - [ph.points::CloudageSensor]: cloudiness as percentage
  - [ph.points::DaytimeSensor]: boolean point that is true between sunrise and sunset
  - [ph.points::PrecipitationSensor]: fallen atmospheric water vapor in mm or in
  - [ph.points::SolarIrradianceSensor]: power received from sun per unit area
  - [ph.points::WeatherCondSensor]: enumeration for clear, cloudy, rain, snow, etc
  - [ph.points::WindSpeedSensor]: wind speed in km/h or mph
  - [ph.points::WindDirectionSensor]: direction that wind originates in degrees
  - [ph.points::VisibilitySensor]: distance at which light can be discerned in km or mile

To find all the points of a station, filter on the reference.  The
[ph::PhEntity.point] tag is needed because sites reference weather stations too:

    point and weatherStationRef==@richmond

Example of a weather observation point:

    // air temperature with a current value
    id: @richmond.temp
    dis: "Temperature for Richmond VA"
    atmospheric
    air
    temp
    sensor
    point
    unit: "°F"
    kind: "Number"
    tz: "New_York"
    weatherStationRef: @richmond
    cur
    curVal: 56°F
    curStatus: "ok"

