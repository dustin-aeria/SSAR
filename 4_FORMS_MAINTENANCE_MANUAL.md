# S2S SAR Drone Program - Forms & Maintenance Manual

## Sea to Sky Corridor Search and Rescue - Regional Drone Program

---

| Document | MNT-MANUAL |
|----------|------------|
| Version | 2.4 |
| Effective | December 2026 |
| Review Date | August 2027 |
| Regulatory Reference | CAR 901.221, Standard 922 |

---

## Table of Contents

1. [Maintenance Control Manual](#1-maintenance-control-manual)
2. [Aircraft Specifications](#2-aircraft-specifications)
3. [Pre-Flight and Post-Flight Procedures](#3-pre-flight-and-post-flight-procedures)
4. [Mission Checklists](#4-mission-checklists)
5. [Battery Management](#5-battery-management)
6. [Firmware Management](#6-firmware-management)
7. [Equipment Testing Program](#7-equipment-testing-program)
8. [Maintenance Records](#8-maintenance-records)
9. [Document Control](#9-document-control)
10. [Quick Reference Cards](#10-quick-reference-cards)

---

## 1. Maintenance Control Manual

### 1.1 Introduction

This Maintenance Control Manual (MCM) establishes the maintenance requirements, procedures, and standards for all RPAS operated under the Program's RPOC. This manual ensures compliance with CAR 901.221.

### 1.2 Aircraft Covered by This Manual

This manual applies to every aircraft entered in the Organization's aircraft register, not to a fixed list of models. Eligibility criteria for adding an aircraft are set out in Operations Manual Section 4.1. When a new type is registered, the Person Responsible for RPAS Maintenance establishes its maintenance schedule, inspection criteria, and component life limits from the manufacturer's documentation before the aircraft is tasked, and records them here alongside the reference types.

The following are the current reference types, documented in detail in this manual because they are the models most widely used by SAR organizations at present. They are examples, not the limit of what may be operated.

| Aircraft | MTOM | Max Flight | Op. Temp | IP Rating |
|----------|------|------------|----------|-----------|
| DJI M30T | 4.07 kg | 41 minutes | -20°C to 50°C | IP55 |
| DJI Matrice 4TD | 2.09 kg | 54 minutes | -20°C to 45°C | IP54 |

For any other registered aircraft, the equivalent specifications, pre-flight inspection, checklist, battery care, and firmware procedures are taken from that aircraft's flight manual and filed in the Organization's aircraft register in the same format used below.

### 1.3 Maintenance Organization

| Accountable Executive | Person Responsible for RPAS Maintenance | RPAS Pilots | DJI Authorized Service |
|----------------------|-------------|-------------|------------------------|
| Appointed per Organization | Appointed per Organization (CAR 901.220) | Pre/Post Flight | Complex Repairs |

The Person Responsible for RPAS Maintenance may be any member trained to provide maintenance under the Program, and may be the Chief Pilot. The role plans and oversees RPAS maintenance and coordinates arrangements with third-party maintenance providers, including the manufacturer's authorized service (CAR 901.220).

### 1.4 Scheduled Maintenance

| Interval | Activity |
|----------|----------|
| Every Flight | Pre-flight/Post-flight inspection |
| 50 Hours | Detailed inspection, propeller evaluation |
| 100 Hours | Component review, sensor calibration |
| 200 Hours | Comprehensive inspection, motor assessment |
| Annual | Full system review, firmware audit |

### 1.5 Defect Recording

| Category | Description | Action |
|----------|-------------|--------|
| A - Grounding | No flight permitted | Ground aircraft immediately |
| B - Limitation | Operational limitation | Document, fly with restrictions |
| C - Monitor | Monitor and report | Document, monitor |

### 1.6 Maintenance Personnel

| Level | Authorization | Tasks |
|-------|---------------|-------|
| Level 1 | All the Program pilots | Pre/post-flight, propellers, batteries |
| Level 2 | Person Responsible for RPAS Maintenance, or a member they authorize | Firmware, calibration, return to service |

Each Organization lists by name, in its maintenance roster, every member authorized at each level (CAR 901.221).

### 1.7 Records Retention

| Record Type | Retention Period |
|-------------|------------------|
| Aircraft Technical Log | Life of aircraft + 2 years |
| Battery Records | Life of battery + 2 years |
| Maintenance Actions | 2 years minimum |
| Defect Reports | 5 years |

---


### 1.8 Medium RPA in the Maintenance Program

> **STATUS: PROVISIONAL.** Payload delivery is documented but not yet authorized for operational use. See Operations Manual Section 13.

Medium RPA are entered in the Organization's aircraft register and maintained under this Maintenance Control Manual on the same basis as any other registered aircraft (CAR 901.221). Before a medium RPA is tasked, the Person Responsible for RPAS Maintenance establishes and records:

| Item | Source |
|------|--------|
| Inspection schedule and intervals | Manufacturer's maintenance program provided under CAR 901.200(a) |
| Component life limits, including propellers, motors, and batteries | Manufacturer's documentation |
| Delivery system maintenance: cargo latches, winch mechanism, cable, hook | Manufacturer's documentation |
| Cable inspection criteria and retirement standard | Manufacturer's documentation; cable inspected before and after every winch operation |
| Parachute inspection and repack interval | Manufacturer's documentation. **Where the parachute is claimed as an M2 mitigation in Safety Manual 3.11.4, this maintenance is mandatory, because the risk assessment depends on the system being serviceable** |
| Battery handling, charging, storage, and retirement | Manufacturer's documentation, adapted from the small-fleet procedures of Section 5 |
| Mandatory actions | Manufacturer notifications under CAR 901.200(b) |

#### 1.8.1 Medium RPA Pre-Flight Inspection (additional items)

- [ ] Arms fully unfolded and locked; arm-lock warning clear in the control application
- [ ] Propellers unfolded, undamaged, and secure; no delamination at the blade roots
- [ ] Landing gear secure and undamaged; no cracking at attachment points
- [ ] Battery packs seated and latched; voltage and capacity difference between packs within the manufacturer's tolerance
- [ ] Cargo box latches functional, or winch mechanism free and cable spooled correctly
- [ ] Winch cable inspected full length for kinks, birdcaging, broken strands, and heat damage
- [ ] Hook and any counterweight secure and undamaged
- [ ] Parachute installed, within its repack interval, pin and bridle correct, deployment path unobstructed
- [ ] Obstacle sensing and positioning systems report serviceable
- [ ] Registration number clearly visible (CAR 900.14)

#### 1.8.2 Payload Delivery Load Card

Completed by the Loadmaster before every delivery.

| Field | Entry |
|-------|-------|
| Aircraft | |
| Payload description | |
| Payload weight (measured) | |
| Aircraft empty weight including batteries | |
| **Total operating weight** | |
| Manufacturer limit for altitude and temperature today | |
| Within 150 kg Part IX ceiling | [ ] Yes |
| Prohibited categories checked (CAR 901.43(1)) | [ ] Yes |
| Load secured, centre of gravity confirmed | [ ] Yes |
| Delivery method | [ ] Cargo land-and-release  [ ] Winch  [ ] Other (Chief Pilot approval attached) |
| Loadmaster signature | |
| PIC acknowledgement of stated weight | |

#### 1.8.3 Delivery Sequence Callouts

| Call | By | Response |
|------|----|----------|
| "Load secure, weight [X] kilograms" | Loadmaster | PIC: "Weight [X], within limits" |
| "Delivery site clear" | Ground party | PIC: "Copy, commencing approach" |
| "Below clear" | Ground party or VO | PIC: "Copy, descending" |
| "Load down" | Ground party | PIC: "Copy, releasing" |
| "Clear of load" | PIC | Ground party: "Copy, load received" |
| "DESCEND, DESCEND, DESCEND" | Any crew member | PIC executes emergency descent |
| "ABORT" | Any crew member | PIC discontinues the delivery |

#### 1.8.4 Delivery Log

Retained 12 months per CAR 901.223(1)(a); associated maintenance records 24 months per 901.223(1)(e).

| Field |
|-------|
| Date and task number |
| Aircraft registration and type |
| PIC, VO, Loadmaster, ground party lead |
| Operating authority relied upon (certificate, RPOC Division VI, SFOC number) |
| Payload description and weight |
| Delivery method |
| Delivery location (coordinates) |
| Flight time |
| Outcome and any anomalies |
| Cut-cable protection used (yes/no; if yes, aircraft grounded pending inspection) |
| Parachute deployed (yes/no; if yes, incident procedures per CAR 901.49) |

---


> **This manual is the documentation itself.** It supersedes the Program's earlier standalone policies, procedures, and forms, which are no longer maintained separately. References in this suite point to sections of these manuals, not to documents held elsewhere.

## 2. Aircraft Specifications

Specifications for the reference types follow. Specifications for any other registered aircraft are recorded in the Organization's aircraft register in this same format, drawn from the manufacturer's flight manual.

### 2.1 DJI Matrice 30T (M30T)

| Specification | Value |
|---------------|-------|
| Maximum Takeoff Weight | 4069 g (3770 g with two batteries, no added payload) |
| Maximum Flight Time | 41 minutes |
| Maximum Speed | 23 m/s (S mode) |
| Operating Temperature | -20°C to 50°C |
| Wind Resistance | 12 m/s |
| Transmission Range | 15 km (O3 Enterprise) |
| Battery Type | TB30 (5880 mAh) |
| Payload Cameras | Wide, Zoom, Thermal, Laser |
| IP Rating | IP55 |
| GNSS | GPS + GLONASS + Galileo + BeiDou |
| RTK Support | Yes (with D-RTK 2 or Network RTK) |

### 2.2 DJI Matrice 4TD (M4TD)

| Specification | Value |
|---------------|-------|
| Maximum Takeoff Weight | 2090 g |
| Maximum Flight Time | 54 minutes (47 minutes hover) |
| Maximum Speed | 21 m/s (S mode) |
| Operating Temperature | -20°C to 45°C |
| Wind Resistance | 12 m/s |
| Transmission Range | 20 km (O4 Enterprise) |
| Battery Type | DJI Enterprise Series Battery |
| Payload Cameras | Wide, Tele, Thermal |
| IP Rating | IP54 |
| GNSS | GPS + GLONASS + Galileo + BeiDou |
| RTK Support | Yes (Network RTK) |

---

## 3. Pre-Flight and Post-Flight Procedures

### 3.1 Purpose

This section establishes pre-flight and post-flight inspection requirements for Program RPAS operations in compliance with Forms & Maintenance Manual 1 (Maintenance Control).

### 3.2 DJI M30T Pre-Flight Inspection

#### 3.2.1 Environmental Assessment

- Temperature: -20°C to 50°C
- Wind: within the manufacturer's limit, 12 m/s, gusts included
- Visibility adequate for operation

#### 3.2.2 Aircraft Inspection

- Airframe free of damage
- All four arms locked in flight position
- Propellers secure and undamaged
- Camera gimbal moves freely
- All sensor lenses clean

#### 3.2.3 Battery Verification

| Parameter | Requirement |
|-----------|-------------|
| Charge | >95% for SAR operations |
| Cycle Count | <200 cycles |
| Physical Condition | No damage or swelling |
| Temperature | 15-40°C (preheat if <15°C) |

### 3.3 DJI Matrice 4TD Pre-Flight Inspection

#### 3.3.1 Environmental Assessment

- Temperature: -20°C to 45°C
- Wind: within the manufacturer's limit, 12 m/s, gusts included

#### 3.3.2 Aircraft Inspection

- All arms unfolded and locked
- Propellers installed correctly
- 3-axis gimbal moves freely
- All camera lenses clean

### 3.4 RTK/Positioning Verification

When RTK required:
- RTK module enabled
- RTK status: FIXED
- Position accuracy <10cm

### 3.5 System Verification

| Item | Check |
|------|-------|
| Power on complete | [ ] |
| Controller paired | [ ] |
| GPS lock (min 10 satellites) | [ ] |
| Home point set | [ ] |
| Failsafe settings verified | [ ] |
| Firmware current | [ ] |

### 3.6 Post-Launch Systems Check (MANDATORY)

> **Immediately following launch on EVERY flight, conduct an Attitude and Movements Check at a safe hover altitude (3-5 meters AGL) before proceeding:**

| Item | Check |
|------|-------|
| Stable hover - no drift or oscillation | [ ] |
| Pitch response - forward/backward tilt responds correctly | [ ] |
| Roll response - left/right tilt responds correctly | [ ] |
| Yaw response - rotation left/right responds correctly | [ ] |
| Altitude hold - maintains position without input | [ ] |
| Camera/gimbal - tilts and pans correctly | [ ] |
| Telemetry - altitude, distance, battery displaying correctly | [ ] |
| GPS lock confirmed - home point set | [ ] |

> **CRITICAL: If ANY abnormality is detected during this check, LAND IMMEDIATELY and troubleshoot before attempting further flight.**

### 3.7 Post-Flight Inspection

- Aircraft powered down properly
- Battery removed to fireproof container
- Visual inspection for new damage
- Flight logs downloaded
- Discrepancies documented

### 3.8 GO/NO-GO Criteria

> **Any of the following conditions require a NO-GO decision:**

- Any structural damage
- Propeller damage
- Battery swelling or damage
- GPS/IMU failure
- Outstanding Category A defect

---

## 4. Mission Checklists

### 4.1 Pre-Mission Checklist (All Operations)

| Item | Check | Initial |
|------|-------|---------|
| NOTAM check completed | [ ] | |
| Weather briefing obtained | [ ] | |
| Airspace authorization confirmed (if required) | [ ] | |
| Site survey completed or reviewed | [ ] | |
| Risk assessment completed | [ ] | |
| Flight crew briefed | [ ] | |
| Emergency procedures reviewed | [ ] | |
| Communication equipment tested | [ ] | |
| Aircraft inspection completed | [ ] | |
| Batteries charged and checked | [ ] | |
| Controller charged and configured | [ ] | |
| Firmware versions verified | [ ] | |
| Storage media available | [ ] | |
| Flight logs prepared | [ ] | |
| PPE available | [ ] | |

### 4.2 Time-Critical SAR Scenario Selection

| Item | Check | Initial |
|------|-------|---------|
| SAR activation timeline assessed | [ ] | |
| Operating authority identified (certificate / RPOC Division VI / valid SFOC) | [ ] | |
| **If YES - ATC notification possible:** | | |
| Proceed to STSC-003 or STSC-004 checklist as appropriate | [ ] | |
| **If NO - Time-critical operation:** | | |
| Maximum altitude confirmed: 400' AGL | [ ] | |
| Terrain-following flight plan prepared | [ ] | |
| RTH altitude clears terrain on the return path (at or below 400' AGL on BVLOS) | [ ] | |
| Crew briefed: "Time-critical operation. Operating under [certificate / RPOC / SFOC] limits. Max altitude 400 feet AGL unless a valid SFOC permits higher." | [ ] | |
| Thermal search altitude planned: 80-120 meters AGL | [ ] | |
| Proceed to STSC-004 BVLOS Checklist | [ ] | |

### 4.3 STSC-003 High Altitude Checklist

| Item | Check | Initial |
|------|-------|---------|
| SFOC verified current; pilot granted privileges under it | [ ] | |
| Local air traffic notified; any coordination the SFOC requires completed | [ ] | |
| Notification recorded in the flight record | [ ] | |
| Visual observer holds an RPA pilot certificate | [ ] | |
| Airspace chart reviewed for traffic | [ ] | |
| Ceiling/visibility meets STSC-003 requirements | [ ] | |
| Maximum altitude determined and briefed (1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace) | [ ] | |
| Height limit and return-to-home altitude set in the controller and checked | [ ] | |
| Visual reference altitude limit identified | [ ] | |
| Traffic scan procedures briefed | [ ] | |
| Emergency descent procedure reviewed | [ ] | |
| Visual observer positioned (if used) | [ ] | |
| ATC contact info readily available | [ ] | |

### 4.4 STSC-004 BVLOS Checklist

| Item | Check | Initial |
|------|-------|---------|
| STSC-004 declaration verified current | [ ] | |
| BVLOS route planned and loaded | [ ] | |
| Waypoints verified | [ ] | |
| Geofence configured | [ ] | |
| Lost link procedure programmed | [ ] | |
| RTH altitude clears terrain on the return path and stays at or below 400' AGL | [ ] | |
| Visual observers positioned and briefed | [ ] | |
| VO communication check completed | [ ] | |
| Telemetry link tested | [ ] | |
| GPS accuracy verified (PDOP acceptable) | [ ] | |
| Alternate landing sites identified | [ ] | |
| Emergency termination procedure briefed | [ ] | |
| Flight boundaries briefed to all crew | [ ] | |
| Contingency procedures reviewed | [ ] | |
| Recovery plan confirmed | [ ] | |

### 4.5 DJI M30T Pre-Flight Checklist

| Item | Check | Initial |
|------|-------|---------|
| Airframe visual inspection - no damage | [ ] | |
| Propellers secure and undamaged | [ ] | |
| Arms locked in flight position | [ ] | |
| Battery inserted and secured | [ ] | |
| Battery level > 90% | [ ] | |
| Camera/gimbal moves freely | [ ] | |
| Lens covers removed | [ ] | |
| Landing gear secure | [ ] | |
| SD card inserted | [ ] | |
| Controller linked and charged | [ ] | |
| Compass calibration (if required) | [ ] | |
| GPS lock obtained (>10 satellites) | [ ] | |
| Motor start test completed | [ ] | |

### 4.6 DJI Matrice 4TD Pre-Flight Checklist

| Item | Check | Initial |
|------|-------|---------|
| Airframe visual inspection - no damage | [ ] | |
| Propellers secure and undamaged | [ ] | |
| Arms unfolded and locked | [ ] | |
| Battery inserted and secured | [ ] | |
| Battery level > 90% | [ ] | |
| Camera/gimbal moves freely | [ ] | |
| All three sensors operational | [ ] | |
| Obstacle avoidance sensors clean | [ ] | |
| SD card inserted | [ ] | |
| Controller linked and charged | [ ] | |
| Compass calibration (if required) | [ ] | |
| GPS/GNSS lock obtained | [ ] | |
| Motor start test completed | [ ] | |

### 4.7 Battery Swap Procedures (Hot/Cold Turnaround)

This section and Section 5 are the Program's RPAS servicing procedures (CAR 901.221).

#### 4.7.1 Hot Turnaround (Immediate Re-launch)

For time-critical SAR operations requiring minimum downtime between flights:

| Step | Action | Check |
|------|--------|-------|
| 1 | Call "BATTERY SWAP" to crew | [ ] |
| 2 | Land aircraft in designated area | [ ] |
| 3 | Keep aircraft powered ON | [ ] |
| 4 | VO maintains airspace watch | [ ] |
| 5 | Remove depleted battery (note: may be hot) | [ ] |
| 6 | Visual inspect aircraft for damage | [ ] |
| 7 | Insert fresh battery (>95% charge) | [ ] |
| 8 | Verify battery lock engaged | [ ] |
| 9 | Confirm telemetry: battery level, GPS, link | [ ] |
| 10 | Conduct abbreviated pre-flight (4.8) | [ ] |
| 11 | Resume mission | [ ] |

**Target Time:** 2-3 minutes

> **CRITICAL:** Hot batteries may exceed 50°C. Handle with gloves. Place in fireproof container immediately.

#### 4.7.2 Cold Turnaround (Standard Battery Swap)

For non-urgent operations or when full inspection is warranted:

| Step | Action | Check |
|------|--------|-------|
| 1 | Land and power down aircraft | [ ] |
| 2 | Remove battery to fireproof container | [ ] |
| 3 | Complete full post-flight inspection | [ ] |
| 4 | Document any anomalies | [ ] |
| 5 | Allow aircraft to cool if needed | [ ] |
| 6 | Insert fresh battery | [ ] |
| 7 | Power on and complete full pre-flight | [ ] |
| 8 | Resume mission | [ ] |

**Target Time:** 5-10 minutes

#### 4.7.3 Multi-Battery Operations Planning

| Battery Set | Status | Notes |
|-------------|--------|-------|
| Battery A | In Use | Currently flying |
| Battery B | Charged (>95%) | Ready for swap |
| Battery C | Charging | Next available |
| Battery D | Cooling | Recently used |

> **Best Practice:** For extended SAR operations, bring minimum 4 batteries per aircraft to maintain continuous operations with proper cooling cycles.

---

### 4.8 Abbreviated Pre-Flight Checklist

For use during Hot Turnaround battery swaps when full pre-flight was completed earlier in the mission:

| Item | Check |
|------|-------|
| **Visual Quick Scan** | |
| Airframe intact - no new damage | [ ] |
| Propellers secure - no visible damage | [ ] |
| Camera/gimbal moves freely | [ ] |
| **Battery Verification** | |
| Battery seated and locked | [ ] |
| Battery level >90% | [ ] |
| Battery temperature in range | [ ] |
| **System Quick Check** | |
| GPS lock confirmed | [ ] |
| Home point set | [ ] |
| Telemetry link strong | [ ] |
| No error messages | [ ] |
| **Crew Confirmation** | |
| VO positioned | [ ] |
| Airspace clear | [ ] |
| "READY FOR LAUNCH" called | [ ] |

> **NOTE:** This abbreviated checklist is ONLY valid when:
> - Full pre-flight was completed within the last 60 minutes
> - Aircraft has not been transported
> - No incidents or anomalies occurred on previous flight
> - Same crew is conducting operations

---

### 4.9 In-Flight Monitoring Checklist

| Parameter | Monitor For |
|-----------|-------------|
| Battery level | Below 30% - initiate return |
| Signal strength | Below 2 bars - consider return |
| GPS satellites | Below 8 - caution for BVLOS |
| Wind speed | Approaching aircraft limits |
| Altitude | Within authorized limits |
| Distance | Within VLOS/BVLOS limits |
| Temperature | Battery/motor warnings |
| Obstacle proximity | Sensor warnings |
| Airspace | Traffic or incursion alerts |

### 4.10 Post-Flight Checklist

| Item | Check | Initial |
|------|-------|---------|
| Aircraft powered down properly | [ ] | |
| Battery removed | [ ] | |
| Visual inspection for damage | [ ] | |
| Propellers checked for wear | [ ] | |
| Motor temperature normal | [ ] | |
| Flight data downloaded | [ ] | |
| Flight log completed | [ ] | |
| Any anomalies documented | [ ] | |
| Equipment secured | [ ] | |
| Site cleared | [ ] | |
| Post-flight brief conducted | [ ] | |

### 4.11 Emergency Quick Reference

| Emergency | Immediate Action |
|-----------|------------------|
| MOTOR FAILURE | 1. Descend immediately  2. Move to safe landing area  3. Controlled crash if needed |
| LOST LINK | 1. Wait 10 sec  2. Move to clear area  3. Aircraft will auto-RTH |
| LOW BATTERY | 1. Immediate RTH  2. Identify closest landing site  3. Land ASAP |
| GPS FAILURE | 1. Switch mode  2. Maintain visual  3. Manual fly to landing |
| FLYAWAY | 1. Attempt to regain control  2. Contact ATC/Tower/FIC/NavCanada immediately |

---

## 5. Battery Management

### 5.1 TB30 Battery Specifications (M30T)

| Specification | Value |
|---------------|-------|
| Capacity | 5880 mAh |
| Voltage | 26.1V |
| Battery Type | LiPo 6S |
| Energy | 131.6 Wh |
| Weight | 680g |
| Charging Time | 30-40 minutes (BS30) |
| Cycle Life | 400 cycles to 70% capacity |
| Operating Temp | -20°C to 50°C |

### 5.2 M4TD Battery Specifications

| Specification | Value |
|---------------|-------|
| Capacity | 6000 mAh (estimated) |
| Voltage | 25.2V |
| Battery Type | LiPo |
| Energy | ~150 Wh |
| Weight | ~550g |
| Charging Time | 35-45 minutes |
| Cycle Life | 400+ cycles to 70% capacity |
| Operating Temp | -20°C to 45°C |

### 5.3 TB30 Care Procedures

#### Storage

- Store at 40-60% charge for periods longer than 10 days
- Storage temperature: 22-28°C ideal, never exceed 45°C
- Store in fireproof container or LiPo-safe bag
- Auto-discharge enabled (DJI default)

#### Charging

- Use only BS30 charging station or DJI-approved charger
- Charge at room temperature (15-40°C)
- Do not charge immediately after flight (allow 15 min cooling)
- Monitor charging - do not leave unattended

#### Usage

- Pre-warm batteries in cold conditions (<10°C)
- Do not discharge below 20% in normal operations
- Land immediately if battery warning appears
- Inspect for swelling, damage, or unusual heat

### 5.4 M4TD Battery Care Procedures

#### Storage

- Same principles as TB30 batteries
- Store at storage charge level (40-60%)
- Use fireproof storage container

#### Charging

- Use M4TD compatible DJI charger
- Follow same charging safety procedures as TB30

#### Usage

- Follow same operational guidelines as TB30
- Wind resistance is 12 m/s, the same as the M30T

### 5.5 Battery Health Tracking

| Battery ID | Aircraft | Cycles | Health % | Last Used | Status | Notes |
|------------|----------|--------|----------|-----------|--------|-------|
| | | | | | | |
| | | | | | | |
| | | | | | | |

### 5.6 Battery Retirement Criteria

Retire batteries when:
- Cycle count exceeds 400
- Capacity drops below 70% of original
- Any physical damage (swelling, dents, punctures)
- Unusual discharge behavior
- Cell imbalance cannot be corrected
- Error codes or warnings persist

### 5.7 Battery Disposal

- Discharge to below 20% before disposal
- Take to authorized battery recycling facility
- Do not dispose in regular waste
- Document disposal in battery log

---

## 6. Firmware Management

### 6.1 Firmware Update Policy

| Policy Element | Requirement |
|----------------|-------------|
| Version Standard | All aircraft firmware must be maintained at current stable versions |
| Beta Restriction | Beta/experimental firmware is NOT authorized for SAR operations |
| Testing | Firmware updates must be tested before operational deployment |
| Documentation | Update logs must be maintained for each aircraft |
| Notification | All pilots must be briefed on operational changes from updates |
| Approval | Chief Pilot approval required before fleet-wide deployment |

### 6.2 Firmware Components

Each RPAS system includes multiple firmware components that must be tracked:

#### 6.2.1 DJI M30T Firmware Components

| Component | Current Version | Update Source |
|-----------|-----------------|---------------|
| Aircraft Firmware | [Version] | DJI Pilot 2 / Assistant |
| Remote Controller | [Version] | DJI Pilot 2 |
| TB30 Battery | [Version] | DJI Pilot 2 |
| BS30 Charging Station | [Version] | DJI Assistant |
| DJI Pilot 2 App | [Version] | App Store / DJI |

#### 6.2.2 DJI Matrice 4TD Firmware Components

| Component | Current Version | Update Source |
|-----------|-----------------|---------------|
| Aircraft Firmware | [Version] | DJI Pilot 2 / Assistant |
| Remote Controller | [Version] | DJI Pilot 2 |
| Battery | [Version] | DJI Pilot 2 |
| DJI Pilot 2 App | [Version] | App Store / DJI |

### 6.3 Firmware Version Tracking Log

| Aircraft ID | Serial # | Component | Current FW | Previous FW | Update Date | Updated By | Test Flight |
|-------------|----------|-----------|------------|-------------|-------------|------------|-------------|
| M30T-001 | [Serial] | Aircraft | [Version] | [Version] | [Date] | [Name] | [ ] Yes [ ] No |
| M30T-001 | [Serial] | RC | [Version] | [Version] | [Date] | [Name] | N/A |
| M30T-001 | [Serial] | Battery | [Version] | [Version] | [Date] | [Name] | N/A |
| M30T-002 | [Serial] | Aircraft | [Version] | [Version] | [Date] | [Name] | [ ] Yes [ ] No |
| M4TD-001 | [Serial] | Aircraft | [Version] | [Version] | [Date] | [Name] | [ ] Yes [ ] No |
| M4TD-002 | [Serial] | Aircraft | [Version] | [Version] | [Date] | [Name] | [ ] Yes [ ] No |

### 6.4 Firmware Update Procedure

#### 6.4.1 Pre-Update Assessment

| Step | Action | Check |
|------|--------|-------|
| 1 | **CHECK** DJI release notes for new firmware version | [ ] |
| 2 | **REVIEW** changelog for safety-related items | [ ] |
| 3 | **RESEARCH** community feedback on new version stability | [ ] |
| 4 | **ASSESS** operational impact of changes | [ ] |
| 5 | **DECIDE** if update is required (safety critical) or optional (feature) | [ ] |
| 6 | **OBTAIN** Chief Pilot approval for fleet update | [ ] |

#### 6.4.2 Update Execution

| Step | Action | Check |
|------|--------|-------|
| 1 | **BACKUP** current settings and waypoints | [ ] |
| 2 | **CHARGE** aircraft and controller to >50% | [ ] |
| 3 | **DOWNLOAD** firmware to DJI Pilot 2 or controller | [ ] |
| 4 | **UPDATE** in controlled environment (indoor or calm conditions) | [ ] |
| 5 | **VERIFY** update completed successfully (no errors) | [ ] |
| 6 | **CHECK** all firmware components match expected versions | [ ] |

#### 6.4.3 Post-Update Verification

| Step | Action | Check |
|------|--------|-------|
| 1 | **VERIFY** RTH altitude setting (often reset by updates) | [ ] |
| 2 | **VERIFY** geofence settings | [ ] |
| 3 | **VERIFY** failsafe settings (lost link behavior) | [ ] |
| 4 | **VERIFY** maximum altitude settings | [ ] |
| 5 | **VERIFY** obstacle avoidance settings | [ ] |
| 6 | **VERIFY** camera/gimbal settings | [ ] |
| 7 | **CALIBRATE** compass and IMU if prompted | [ ] |
| 8 | **TEST** all sensors and controls on ground | [ ] |

> **CRITICAL:** Firmware updates frequently reset safety parameters like RTH Altitude. ALWAYS verify settings after any update.

#### 6.4.4 Test Flight Requirements

A test flight is REQUIRED after any firmware update that includes:
- Flight controller changes
- GPS/navigation changes
- Motor/ESC changes
- Failsafe logic changes
- Obstacle avoidance changes

| Test Flight Element | Check |
|---------------------|-------|
| Stable hover (30 seconds) | [ ] |
| Control response (pitch, roll, yaw) | [ ] |
| GPS position hold | [ ] |
| RTH function test | [ ] |
| Camera/gimbal operation | [ ] |
| Obstacle avoidance (if applicable) | [ ] |
| No abnormal warnings or behavior | [ ] |

#### 6.4.5 Documentation and Communication

| Step | Action | Check |
|------|--------|-------|
| 1 | **RECORD** update in firmware log (Section 6.3) | [ ] |
| 2 | **DOCUMENT** any setting resets or anomalies | [ ] |
| 3 | **BRIEF** all pilots on operational changes | [ ] |
| 4 | **UPDATE** relevant checklists if procedures changed | [ ] |
| 5 | **FILE** DJI release notes for reference | [ ] |

### 6.5 Firmware Rollback Procedure

If a firmware update causes operational issues:

| Step | Action |
|------|--------|
| 1 | **GROUND** affected aircraft immediately |
| 2 | **DOCUMENT** issues observed |
| 3 | **CONTACT** DJI support if safety-related |
| 4 | **ROLLBACK** to previous version using DJI Assistant (if available) |
| 5 | **TEST** aircraft after rollback |
| 6 | **REPORT** issues to DJI and Chief Pilot |
| 7 | **DELAY** fleet-wide update until issues resolved |

### 6.6 Firmware Update Decision Matrix

| Update Type | Risk Level | Testing Required | Approval Required |
|-------------|------------|------------------|-------------------|
| Security/safety critical | High | Full test flight | Chief Pilot |
| Flight controller changes | High | Full test flight | Chief Pilot |
| Feature additions | Medium | Ground test minimum | Chief Pilot |
| App updates only | Low | Verify settings | PIC |
| Battery firmware | Medium | Charge cycle test | Chief Pilot |

### 6.7 Manufacturer Notice Monitoring

| Source | Monitoring Frequency | Responsible |
|--------|---------------------|-------------|
| DJI Enterprise Support Portal | Weekly | Chief Pilot |
| DJI Pilot 2 App Notifications | Each startup | PIC |
| DJI Email Notifications | As received | Chief Pilot |
| Transport Canada Airworthiness | Monthly | Chief Pilot |
| Industry Forums/Groups | Weekly | Chief Pilot |

> **Mandatory Action:** Any mandatory safety notice from DJI or Transport Canada must be complied with before next flight.

---

## 7. Equipment Testing Program

### 7.1 Purpose

To ensure the operational reliability and airworthiness of all Program RPAS equipment. This section mandates a systematic testing regimen to verify that all systems function within manufacturer specifications and regulatory requirements (CAR 901.29) prior to operational deployment.

### 7.2 Testing Philosophy - "Crawl, Walk, Run"

All equipment testing follows a progressive "Crawl, Walk, Run" approach:

| Phase | Name | Description | Risk Level |
|-------|------|-------------|------------|
| **Phase 1** | CRAWL | Ground checks - systems verification without flight | Minimal |
| **Phase 2** | WALK | Hover & basic handling - low altitude, close proximity | Low |
| **Phase 3** | WALK | Systems & sensors - full capability verification | Low |
| **Phase 4** | RUN | Emergency logic - failsafe and emergency system test | Controlled |

> **Never skip phases. Each phase confirms systems are ready for the next level of testing.**

### 7.3 Testing Triggers

Equipment testing is **MANDATORY** under the following conditions:

| Trigger | Testing Level | Authorization to Return |
|---------|---------------|------------------------|
| **New Equipment (Acceptance)** | Full Phase 1-4 | Chief Pilot sign-off required |
| **Post-Maintenance/Repair** | Phase 1-4 for affected systems | Chief Pilot sign-off required |
| **Post-Firmware Update** | Full Phase 1-4 | Chief Pilot sign-off required |
| **Annual Recurrence** | Full Phase 1-4 | Chief Pilot sign-off required |
| **Extended Storage (>30 days)** | Phase 1-2 minimum | PIC verification |
| **Post-Incident (No Damage)** | Full Phase 1-4 | Chief Pilot sign-off required |

> **IMPORTANT:** Firmware updates frequently reset safety parameters like RTH altitude. Full testing is required after every firmware update.

### 7.4 Phase 1: Ground Checks

**Location:** Safe, controlled environment
**Personnel:** PIC minimum

#### 7.4.1 Pre-Power Inspection

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| Airframe Visual | Visual inspection, all surfaces | No cracks, dents, loose components |
| Arms/Hinges | Unfold, check locks | All arms lock securely with audible click |
| Propellers | Visual and tactile | No chips, cracks, or looseness |
| Motors | Spin by hand | Free rotation, no grinding or resistance |
| Gimbal | Visual | Camera secure, gimbal moves freely |
| Battery Bay | Visual | Clean contacts, no debris, no corrosion |
| Sensors | Visual | All sensor windows clean and undamaged |

#### 7.4.2 Power-Up Verification

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| Startup | Power on, observe | Chime plays, lights activate, no error messages |
| IMU Status | App/GCS display | IMU initialized, no calibration required |
| Compass Status | App/GCS display | Compass OK, no calibration warning |
| GPS Lock | App/GCS display | Satellite count >10, coordinates displayed |
| Controller Link | App/GCS display | Strong signal, HD video displayed |
| Firmware Version | App/GCS display | Verified against records, current |

#### 7.4.3 Control Station Verification

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| Stick Mode | Test inputs | Correct mode (Mode 2 standard) |
| Transmission Quality | Signal display | 100% signal strength at <10m |
| Screen Brightness | Visual | Adequate for conditions |
| App Functions | Navigate menus | All functions accessible |
| Button Functions | Press each button | Each button responds correctly |

### 7.5 Phase 2: Hover & Basic Handling

**Location:** Open area, controlled ground, clear sky
**Personnel:** PIC + VO recommended

#### 7.5.1 Launch and Hover Test

| Step | Action | Pass Criteria |
|------|--------|---------------|
| 1 | Execute auto-takeoff to 2m | Smooth lift, no drift |
| 2 | Hover hands-off for 30 seconds | Position hold ±1m, no oscillation |
| 3 | Check for "toilet-bowling" | No circular drift pattern |
| 4 | Listen to motors | Even sound, no grinding or irregular noise |
| 5 | Observe lights | All position lights functional |

#### 7.5.2 Control Response Test

| Input | Test Method | Pass Criteria |
|-------|-------------|---------------|
| Pitch Forward | Short stick input | Smooth response, returns to neutral |
| Pitch Back | Short stick input | Smooth response, returns to neutral |
| Roll Left | Short stick input | Smooth response, returns to neutral |
| Roll Right | Short stick input | Smooth response, returns to neutral |
| Yaw Left | Short stick input | Smooth rotation, no drift |
| Yaw Right | Short stick input | Smooth rotation, no drift |
| Throttle Up | Short stick input | Responsive climb |
| Throttle Down | Short stick input | Responsive descent |

### 7.6 Phase 3: Systems & Sensors

**Location:** Open area with soft obstacles (cones, people at safe distance)
**Personnel:** PIC + VO + soft target person

#### 7.6.1 Obstacle Avoidance Test

| Direction | Test Method | Pass Criteria |
|-----------|-------------|---------------|
| Forward | Fly slowly toward person/cone | Stops at warning distance, displays alert |
| Backward | Back toward obstacle | Stops or alerts (if rear sensors equipped) |
| Lateral | Side-fly toward obstacle | Stops or alerts (if side sensors equipped) |
| Downward | Descend toward ground slowly | Landing protection activates |

> **CAUTION:** Test with soft targets only. Person should be prepared to move.

#### 7.6.2 Flight Mode Test

| Mode | Test Method | Pass Criteria |
|------|-------------|---------------|
| P-Mode (Position) | Normal flight, hands-off | Holds position precisely |
| S-Mode (Sport) | Toggle mode, brief flight | Increased responsiveness, no GPS features |
| ATTI Mode (if available) | Simulate GPS loss | Aircraft responds, drifts with wind but controllable |

#### 7.6.3 Payload Test

| Test | Method | Pass Criteria |
|------|--------|---------------|
| Gimbal Range | Tilt full up/down via wheel | Full smooth range of motion |
| Camera Zoom | Zoom in/out | Smooth zoom, clear image |
| Thermal Switching | Switch to thermal view | Thermal image displays, palette functional |
| Photo Capture | Take photo | Photo captured, saved to SD |
| Video Record | Start/stop recording | Recording indicator, file saved |
| Laser Rangefinder (M30T) | Point at known distance | Accurate reading (±2%) |

### 7.7 Phase 4: Emergency Logic

**Location:** Open area, minimum 200m x 200m clear
**Personnel:** PIC + VO

#### 7.7.1 Return-to-Home Test

| Step | Action | Pass Criteria |
|------|--------|---------------|
| 1 | Fly aircraft >50m from home point | Aircraft at distance, home point confirmed on map |
| 2 | Press RTH button | RTH initiates, climbs to set altitude |
| 3 | Monitor return path | Direct line back to home point |
| 4 | At 50m from home, cancel RTH | Responds to cancel, PIC takes control |
| 5 | Repeat, allow full RTH | Aircraft returns, hovers over home, descends, lands |
| 6 | Verify landing accuracy | Lands within 1m of marked home point |

#### 7.7.2 Low Battery Response Test

| Test | Method | Pass Criteria |
|------|--------|---------------|
| Warning Level | Observe at 30% battery | Warning displayed, no auto-action |
| RTH Level | Observe at 20% battery | RTH warning, countdown begins |
| Critical Level | Observe at 10% battery | Auto-landing initiates |

> **Note:** Battery depletion test may be simulated by observing behavior during normal operations rather than intentionally depleting batteries.

#### 7.7.3 Failsafe Settings Verification

| Setting | Verification Method | Required Setting |
|---------|---------------------|------------------|
| RTH Altitude | Check in app settings | Clears terrain on the return path; at or below 400' AGL on BVLOS |
| Loss of Link Action | Check in app settings | Return to Home (NOT Hover) |
| Low Battery Action | Check in app settings | RTH or Land |
| Max Altitude | Check in app settings | Per operational requirements |
| Max Distance | Check in app settings | Per operational requirements |

### 7.8 Test Documentation

#### 7.8.1 RPAS Functional Flight Test (FFT) Log

| Field | Information |
|-------|-------------|
| **Date:** | |
| **Aircraft:** | [ ] M30T  [ ] M4TD  [ ] Other (specify): ____________ |
| **Serial Number:** | |
| **Firmware Version:** | |
| **Test Technician:** | |
| **Test Trigger:** | [ ] New  [ ] Repair  [ ] Firmware  [ ] Annual  [ ] Storage |

**Phase 1 - Ground Checks:**

| Item | Pass | Fail | Notes |
|------|------|------|-------|
| Airframe inspection | [ ] | [ ] | |
| Propeller condition | [ ] | [ ] | |
| Motor check | [ ] | [ ] | |
| Power-up clean | [ ] | [ ] | |
| GPS lock | [ ] | [ ] | |
| Controller link | [ ] | [ ] | |
| Firmware verified | [ ] | [ ] | |

**Phase 2 - Hover & Handling:**

| Item | Pass | Fail | Notes |
|------|------|------|-------|
| Stable hover | [ ] | [ ] | |
| Control response | [ ] | [ ] | |
| No toilet-bowling | [ ] | [ ] | |
| Motor sound normal | [ ] | [ ] | |

**Phase 3 - Systems & Sensors:**

| Item | Pass | Fail | Notes |
|------|------|------|-------|
| Obstacle avoidance | [ ] | [ ] | |
| Mode switching | [ ] | [ ] | |
| Gimbal function | [ ] | [ ] | |
| Camera/thermal | [ ] | [ ] | |
| Recording function | [ ] | [ ] | |

**Phase 4 - Emergency Logic:**

| Item | Pass | Fail | Notes |
|------|------|------|-------|
| RTH function | [ ] | [ ] | |
| Landing accuracy | [ ] | [ ] | |
| Failsafe settings | [ ] | [ ] | |

**Test Result:**

| Status | Action |
|--------|--------|
| [ ] **CLEAR** | Equipment returned to service |
| [ ] **LOCKOUT** | Equipment grounded - describe issue: |

**Signatures:**

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Test Technician | | | |
| Chief Pilot Approval | | | |

---

## 8. Maintenance Records

### 8.1 Maintenance Schedule

#### 8.1.1 Pre-Flight Inspection (Every Flight)

- Visual inspection of airframe for damage
- Propeller condition check (no chips, cracks, wear)
- Battery charge level and health indicator
- Camera/gimbal function test
- Control surface response check
- Compass calibration if required
- Firmware version verification

#### 8.1.2 Post-Flight Inspection (Every Flight)

- Visual inspection for flight damage
- Motor temperature check (should not be excessively hot)
- Battery condition and charge remaining
- Log flight data (time, location, anomalies)
- Clean sensors and lenses if needed

#### 8.1.3 Weekly Maintenance

- Detailed airframe inspection
- Propeller replacement assessment
- Battery storage charge verification
- Remote controller condition check
- Firmware update check
- Flight log backup

#### 8.1.4 Monthly Maintenance

- Complete system diagnostic
- Motor and ESC inspection
- Landing gear inspection
- Full sensor calibration
- Battery cycle count review
- Accessory inspection (charging station, cases)

#### 8.1.5 Annual Maintenance

- Comprehensive airframe inspection
- Full propulsion system inspection
- Battery retirement assessment (>70% degradation)
- Replace worn components
- Manufacturer service if available
- Documentation review and update

### 8.2 Defect Recording and Tracking

#### 8.2.1 Defect Categories

| Category | Code | Description | Operational Impact | Resolution Timeline |
|----------|------|-------------|-------------------|---------------------|
| **A - Grounding** | DEF-A | Defect prevents safe flight | Aircraft GROUNDED immediately | Must resolve before flight |
| **B - Limitation** | DEF-B | Defect limits operations | Operational restriction applies | Resolve within 7 days |
| **C - Monitor** | DEF-C | Defect requires monitoring | Normal operations, enhanced monitoring | Resolve within 30 days |
| **D - Cosmetic** | DEF-D | Cosmetic issue only | No operational impact | Resolve at next scheduled maintenance |

#### 8.2.2 Category A (Grounding) Defects

The following defects require immediate grounding - NO FLIGHT PERMITTED:

| Defect | Examples | Action |
|--------|----------|--------|
| Structural damage | Cracked arm, bent motor mount, damaged landing gear | Ground, tag LOCKOUT, assess repair |
| Propulsion failure | Motor not spinning, ESC failure, excessive motor heat | Ground, tag LOCKOUT, replace component |
| Flight control failure | IMU error, compass failure, GPS failure (persistent) | Ground, calibrate or repair |
| Battery critical | Swelling, physical damage, cell failure, fire risk | Remove from service, dispose properly |
| C2 link failure | No connection, intermittent link, range severely degraded | Ground, troubleshoot, repair |
| Safety system failure | RTH not functioning, geofence disabled, failsafe not responding | Ground, reset and verify |

#### 8.2.3 Category B (Limitation) Defects

| Defect | Examples | Operational Limitation |
|--------|----------|----------------------|
| Sensor degradation | Obstacle avoidance intermittent, one sensor offline | Fly VLOS only, increased crew vigilance |
| Camera/gimbal issue | Gimbal drift, image quality degraded | Non-SAR flights only |
| Minor battery issue | Reduced capacity (70-80%), one cell low | Reduced flight time, close monitoring |
| Transmission degraded | Range reduced but functional | Reduced operational range |
| Minor structural | Cosmetic crack, loose non-critical component | Reduced maneuvering, avoid heavy loads |

#### 8.2.4 Defect Reporting Procedure

| Step | Action | Responsibility | Timeline |
|------|--------|----------------|----------|
| 1 | **IDENTIFY** defect during pre-flight, post-flight, or operation | PIC / Crew | Immediately |
| 2 | **ASSESS** defect category using 7.2.1 criteria | PIC | Immediately |
| 3 | **DOCUMENT** defect on Defect Report Form (7.2.6) | PIC | Before leaving site |
| 4 | **TAG** aircraft with appropriate status tag | PIC | Immediately |
| 5 | **NOTIFY** Chief Pilot and Person Responsible for RPAS Maintenance | PIC | Within 2 hours |
| 6 | **LOG** defect in Aircraft Technical Log | Chief Pilot | Within 24 hours |
| 7 | **PLAN** repair/resolution | Person Responsible for RPAS Maintenance | Per category timeline |
| 8 | **REPAIR** execute repair or send for service | Authorized personnel | Per category timeline |
| 9 | **TEST** conduct functional test after repair | Person Responsible for RPAS Maintenance | After repair |
| 10 | **RELEASE** document return to service | Chief Pilot | After successful test |

#### 8.2.5 Equipment Status Tags

| Tag Color | Status | Meaning | Action Required |
|-----------|--------|---------|-----------------|
| **GREEN** | SERVICEABLE | Equipment operational, no defects | Normal operations permitted |
| **YELLOW** | LIMITED | Category B/C defect, operational with limitations | Fly with documented restrictions |
| **RED** | GROUNDED / LOCKOUT | Category A defect, DO NOT FLY | No flight until repair and release |
| **WHITE** | MAINTENANCE | In scheduled maintenance | Not available until maintenance complete |

#### 8.2.6 Defect Report Form

| Program RPAS DEFECT REPORT | |
|-------------------------|---|
| **Defect ID:** | DEF-[YEAR]-[NUMBER] |
| **Date Discovered:** | |
| **Discovered By:** | |
| **Aircraft ID:** | |
| **Aircraft Serial #:** | |
| **Current Flight Hours:** | |
| **Defect Category:** | [ ] A-Grounding  [ ] B-Limitation  [ ] C-Monitor  [ ] D-Cosmetic |
| **Description of Defect:** | |
| **How Discovered:** | [ ] Pre-flight  [ ] In-flight  [ ] Post-flight  [ ] Maintenance  [ ] Other |
| **Immediate Action Taken:** | |
| **Status Tag Applied:** | [ ] GREEN  [ ] YELLOW  [ ] RED  [ ] WHITE |
| **Chief Pilot Notified:** | [ ] Yes  Date/Time: ___________ |
| **Reporter Signature:** | _________________________ Date: _________ |

---

| DEFECT RESOLUTION | |
|-------------------|---|
| **Resolution Plan:** | |
| **Parts Required:** | |
| **Repair Performed By:** | |
| **Repair Date:** | |
| **Description of Repair:** | |
| **Test Flight Required:** | [ ] Yes  [ ] No |
| **Test Flight Date:** | |
| **Test Flight Result:** | [ ] Pass  [ ] Fail |
| **Return to Service Authorized By:** | |
| **Return to Service Date:** | |
| **Authorizing Signature:** | _________________________ Date: _________ |

#### 8.2.7 Defect Tracking Register

| Defect ID | Date | Aircraft | Category | Description | Status | Resolution Date |
|-----------|------|----------|----------|-------------|--------|-----------------|
| DEF-2026-001 | | | | | | |
| DEF-2026-002 | | | | | | |
| DEF-2026-003 | | | | | | |

**Status Options:** Open, In Progress, Resolved, Deferred, Closed

#### 8.2.8 Recurring Defect Analysis

If the same or similar defect occurs three or more times:

1. **IDENTIFY** the recurring pattern
2. **INVESTIGATE** root cause using Safety Manual Section 4.6 procedures
3. **ASSESS** whether the defect indicates:
   - Design deficiency (notify manufacturer)
   - Maintenance gap (revise maintenance procedures)
   - Operational issue (revise operational procedures)
   - Training need (enhance training)
4. **IMPLEMENT** corrective action
5. **MONITOR** for recurrence
6. **REPORT** to Accountable Executive if safety-significant

### 8.3 Maintenance Log Template

| Date | Aircraft | Type | Description | Technician | Sign-off |
|------|----------|------|-------------|------------|----------|
| 2026-03-03 | M30T-001 | Pre-flight | Standard inspection - all OK | D. Wales | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Instructions provided to complete maintenance work (manufacturer's manuals, service bulletins, repair instructions) are retained with the record of that work (CAR 901.223).

### 8.4 Aircraft Technical Log

Each aircraft maintains a Technical Log containing:

| Section | Contents | Update Frequency |
|---------|----------|------------------|
| Aircraft Data | Serial number, registration, specifications | Upon acquisition |
| Flight Hours | Total hours, hours since maintenance | After each flight |
| Maintenance History | All scheduled and unscheduled maintenance | After each action |
| Defect History | All defects recorded and resolved | As they occur |
| Component Tracking | Propeller hours, motor hours, battery cycles | After each flight |
| Modification Record | Any modifications or configuration changes, with the manufacturer, model and a description of each part or piece of equipment installed | As performed |
| Inspection Record | Results of all inspections | After each inspection |
| Return to Service | All RTS authorizations | After each RTS |

### 8.5 Records Retention

| Record Type | Retention Period | Storage Method |
|-------------|------------------|----------------|
| Aircraft Technical Log | Life of aircraft + 2 years | Secure digital + backup |
| Pre/Post Flight Records | 2 years minimum | Digital (AirData) |
| Defect Reports | 5 years | Secure digital + backup |
| Battery Records | Life of battery + 2 years | Digital spreadsheet |
| Maintenance Actions | 2 years minimum | Digital + paper backup |
| Return to Service Records | Life of aircraft | With Technical Log |
| Firmware Update Records | Life of aircraft | Digital log |
| Registration Records | Life of aircraft + 2 years | With Technical Log |
| Work Instructions | With the maintenance record they were used for | With Technical Log |

Registration and maintenance records are kept for at least 24 months, and flight, personnel and training records for at least 12 months (CAR 901.223). Records are made available to the Minister on request.

### 8.6 Maintenance Signatory Authority

| Maintenance Level | Authorization | Return to Service Authority |
|-------------------|---------------|-----------------------------|
| Level 1 | All the Program pilots | Pre/post-flight, propellers, batteries - PIC may RTS |
| Level 2 | Person Responsible for RPAS Maintenance, or a member they authorize | Firmware, calibration, minor repairs - RTS by the Person Responsible for RPAS Maintenance or the authorized member |
| Level 3 | DJI Authorized Service | Major repairs, warranty work - Service Center RTS |

---

## 9. Document Control

### 9.1 Document Approval

| Role | Name | Date |
|------|------|------|
| Accountable Executive | Appointed per Organization | Per Organization |
| Chief Pilot | Appointed per Organization | Per Organization |

Signatures on file. Original signed document retained per Safety Manual 7 (Quality Assurance Program).

### 9.2 Amendment / Revision History

| Date | Version | Description of Change | Approved By |
|------|---------|----------------------|-------------|
| 2026-03-09 | 1.0 | Complete revision: reformatted, moved online and rewritten for Level 1 Complex operations | Dustin Wales |
| 2026-08-11 | 2.0 | Regulatory update (CARs Jan 2026, SORA v2.5); S2S rebrand; multi-organization generalization | Dustin Wales |
| 2026-08-12 | 2.1 | Regional scope wording; aircraft eligibility; payload delivery maintenance, checklists and records added; fixed timings removed | Dustin Wales |
| 2026-08-13 | 2.2 | Old document IDs replaced with section references | Dustin Wales |
| 2026-11-23 | 2.3 | BVLOS checklist wording: Level 1 Complex required | Dustin Wales |
| 2026-12-08 | 2.4 | Person Responsible for RPAS Maintenance appointed per Organization and may be any member trained to provide maintenance; third-party coordination and named maintenance roster added. STSC-003 checklist: SFOC verified, air traffic notified, certified visual observer, height limit set. Records: work instructions retained, modification details, registration records, 24-month retention. Servicing procedures identified. Aircraft figures corrected; wind limits follow the manufacturer's limit; Medium RPA section renumbered 1.8 | Dustin Wales |

**Document Author:** Dustin Wales

**Questions, updates, inquiries:** Dustin Wales, 604-849-2345

### Document History

This manual consolidates the Program's earlier standalone policies, procedures, and forms into a single document. **Those earlier documents are superseded: this manual is the authoritative source for the material it contains.** References throughout this suite point to sections of these manuals, not to separate documents held elsewhere.


---

## 10. Quick Reference Cards

### 10.1 Emergency Fly-Away Script

> **CRITICAL CONTACT: FIC Kamloops Direct Line: 250-376-7045**

When experiencing a fly-away or lost link emergency requiring ATC notification:

#### 10.1.1 Fly-Away Communication Script

**Step 1 - Initial Contact:**
> "FIC Kamloops, this is [PILOT NAME] with the S2S SAR Drone Program RPAS Operations. We are experiencing a fly-away emergency."

**Step 2 - Provide Details:**
> - "Aircraft type: [make and model]"
> - "Last known position: [LAT/LONG or description]"
> - "Last known altitude: [XXX] feet AGL"
> - "Last known heading: [direction]"
> - "Time of lost contact: [time]"

**Step 3 - Provide Aircraft Description:**
> - "Aircraft is a small quadcopter, approximately [30cm/50cm] diameter"
> - "Color: [grey/dark grey]"
> - "Maximum endurance remaining: approximately [XX] minutes"

**Step 4 - Request:**
> "Request you advise aircraft in the area. Our contact number is [PHONE NUMBER]."

**Step 5 - Document:**
> - Record name of FIC controller
> - Record time of notification
> - Record any instructions provided

#### 10.1.2 DESCEND Protocol (Fly-Away)

| Step | Letter | Action |
|------|--------|--------|
| 1 | **D** | DISCONNECT - Note time of lost link |
| 2 | **E** | EVALUATE - Check last telemetry: altitude, heading, speed |
| 3 | **S** | SCAN - Visual scan of last known direction |
| 4 | **C** | CALL - Contact FIC Kamloops: 250-376-7045 |
| 5 | **E** | EVACUATE - Clear expected flight path area |
| 6 | **N** | NOTIFY - Alert all crew members |
| 7 | **D** | DOCUMENT - Record all details for incident report |

> **IMPORTANT:** Aircraft programmed for auto-land at 0% battery. Expected flight time on full battery is approximately 40 minutes.

---

### 10.2 Traffic De-Conflict Quick Reference

#### 10.2.1 De-Conflict Scenarios Matrix

| Scenario | Situation | Action | Priority |
|----------|-----------|--------|----------|
| **1** | Manned aircraft approaching operating area | LAND IMMEDIATELY or descend below 50' AGL | Manned aircraft ALWAYS has right-of-way |
| **2** | Helicopter operating in same area | Coordinate via radio; maintain minimum 500' horizontal separation | Coordinate before launch |
| **3** | Fixed-wing traffic transiting area | Descend and hold position until traffic clear | Monitor and yield |
| **4** | Multiple RPAS in same airspace | Stagger altitudes by minimum 100'; establish communication | Coordination required |
| **5** | Emergency aircraft (MEDEVAC, etc.) | IMMEDIATE LAND - no exceptions | Land and disable immediately |

#### 10.2.2 Traffic Communication

**When traffic spotted:**
> "TRAFFIC! [Position - clock direction], [altitude estimate], [aircraft type if known], [direction of travel]"

**Example:**
> "TRAFFIC! 2 o'clock, low, helicopter, moving north to south"

**Response protocol:**
1. PIC acknowledges traffic
2. PIC announces intended action: "DESCENDING" or "LANDING" or "HOLDING"
3. VO confirms traffic clear before resuming

#### 10.2.3 Altitude Quick Reference

| Airspace | Max RPAS Altitude | Notes |
|----------|-------------------|-------|
| Time-Critical SAR (certificate / RPOC) | 400' AGL | No ATS coordination required in uncontrolled airspace |
| STSC-003 (valid SFOC) | Up to 1000' AGL or the lower SFOC limit | Uncontrolled airspace only; any coordination the SFOC requires |
| STSC-004 BVLOS | 400' AGL | Low-risk corridor operations |
| Near airports (controlled) | 0' without authorization | Requires specific authorization |
| Near heliports | 0' without coordination | Direct coordination required |

---

### 10.3 Rapid Site Survey Checklist

**5-Point Field Assessment for Time-Critical Operations**

Complete within 2-3 minutes for urgent SAR deployment:

| # | Check | Details | ✓ |
|---|-------|---------|---|
| **1** | **AIRSPACE** | Check for controlled airspace, NOTAMs, nearby airports/heliports | [ ] |
| **2** | **HAZARDS** | Identify power lines, towers, tall structures, moving equipment | [ ] |
| **3** | **TERRAIN** | Assess slopes, obstacles, landing zone clearance (min 3m radius) | [ ] |
| **4** | **PEOPLE** | Identify bystanders, establish safety perimeter (30m minimum) | [ ] |
| **5** | **WEATHER** | Wind speed/direction, visibility, precipitation, temperature | [ ] |

#### 10.3.1 Rapid Survey Decision Matrix

| Condition | Action |
|-----------|--------|
| All 5 checks PASS | Proceed to pre-flight |
| 1-2 checks MARGINAL | Proceed with documented mitigations |
| Any check FAIL | DO NOT FLY - relocate or stand down |

#### 10.3.2 Quick Weather Assessment

| Parameter | GO | CAUTION | NO-GO |
|-----------|-----|---------|-------|
| Wind (sustained) | <10 m/s | 10-12 m/s | >12 m/s, or above the manufacturer's limit for the aircraft |
| Gusts | <10 m/s | 10-12 m/s | >12 m/s, or above the manufacturer's limit for the aircraft |
| Visibility | >5 km | 3-5 km | <3 km |
| Ceiling | >500' AGL | 200-500' AGL | <200' AGL |
| Precipitation | None | Light | Moderate/Heavy |

---

### 10.4 Emergency Contacts Quick Reference

| Contact | Number | When to Use |
|---------|--------|-------------|
| **FIC Kamloops (Direct)** | 250-376-7045 | Fly-away, airspace emergency |
| **NAV CANADA** | 1-866-WXBRIEF | NOTAM, weather briefing |
| **Organization SAR Base** | [Insert Number] | SAR coordination |
| **Local RCMP Detachment** | [Insert Number] | Ground emergency |
| **BC Ambulance** | 911 | Medical emergency |

---

### 10.5 Battery Status Quick Reference

| Indicator | Status | Action |
|-----------|--------|--------|
| 100-60% | GREEN | Normal operations |
| 59-40% | YELLOW | Plan return, monitor |
| 39-25% | ORANGE | RTH immediately |
| 24-15% | RED | Land ASAP, auto-RTH active |
| <15% | CRITICAL | Auto-land imminent |

> **SAR MINIMUM:** Start all SAR flights with >95% battery charge.

---

**END OF FORMS & MAINTENANCE MANUAL**

*This document is part of the Program RPAS Operator Certificate (RPOC) documentation package.*
