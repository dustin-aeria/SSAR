# S2S SAR Drone Program - Operations Manual

## Sea to Sky Corridor Search and Rescue - Regional Drone Program

---

| Document | OPS-MANUAL |
|----------|------------|
| Version | 2.4 |
| Effective | December 2026 |
| Review Date | August 2027 |
| Regulatory Reference | CAR 901.217-901.223, Standard 922, STSC-003, STSC-004 |

---

## Table of Contents

1. [Introduction and Regulatory Framework](#1-introduction-and-regulatory-framework)
2. [RPAS Operator Certificate (RPOC)](#2-rpas-operator-certificate-rpoc)
3. [Concept of Operations (CONOPS)](#3-concept-of-operations-conops)
4. [Aircraft](#4-aircraft)
5. [Operating Authority and Standard Scenario Operations](#5-operating-authority-and-standard-scenario-operations)
6. [Site Survey and Flight Planning](#6-site-survey-and-flight-planning)
7. [Search Operations](#7-search-operations)
8. [Communications](#8-communications)
9. [Environmental Operations](#9-environmental-operations)
10. [Weather Minimums](#10-weather-minimums)
11. [Advanced Procedures](#11-advanced-procedures)
12. [General Flight Procedures](#12-general-flight-procedures)
13. [Payload Delivery Operations](#13-payload-delivery-operations)
14. [Emergency Contacts](#14-emergency-contacts)
15. [Document Control](#15-document-control)

---

## 1. Introduction and Regulatory Framework

### 1.1 Purpose

This Operations Manual establishes the operating standards, procedures, and requirements for all Remotely Piloted Aircraft Systems (RPAS) operations conducted by the S2S SAR Drone Program. This manual serves as the primary operational reference document for the Program RPAS Operator Certificate (RPOC).

### 1.2 Scope

This manual applies to **every RPAS operation conducted in support of search and rescue activity** under the S2S SAR Drone Program by its participating Sea to Sky corridor search and rescue organizations. In this manual, "the Program" means the shared S2S SAR Drone Program, and "the Organization" means the participating search and rescue organization conducting the operation.

The manual is written to accommodate the full breadth of SAR operation types rather than a fixed list of missions. The operation types currently conducted or provided for are set out in Section 3.1, and new types are adopted under the same framework of authority, risk assessment, training, and procedure. The authority envelopes available across all of them are:

- Visual Line of Sight (VLOS) operations, including Extended VLOS and sheltered operations (CARs Part IX, Division V)
- Level 1 Complex Operations: low-risk BVLOS under an RPAS Operator Certificate (CARs Part IX, Division VI)
- High Altitude VLOS operations above 400' AGL up to the SFOC altitude limit, 1000' AGL maximum (STSC-003), where the Organization holds a valid SFOC
- Low-Risk BVLOS with visual observer DAA (STSC-004), by Level 1 Complex pilots, where the Organization holds a valid SFOC
- Medium RPA operations for payload delivery (Section 13)

### 1.3 Regulatory Compliance

The Canadian Aviation Regulations are the governing authority for all Program operations. JARUS SORA methodology is applied on top of, and never in place of, the CARs; where the two differ, the CARs prevail. All Program RPAS operations shall comply with:

- **Canadian Aviation Regulations Part IX**, including the General Operating and Flight Rules (CAR 901.11 to 901.51), Advanced Operations (Division V), Level 1 Complex Operations (Division VI, CAR 901.87 to 901.96), the RPAS Operator Certificate requirements (Division XII, CAR 901.213 to 901.223), and Special Flight Operations (Subpart 3, CAR 903.01 to 903.04)
- **Standard 921** (Pilot Certification), **Standard 922** (RPAS Safety Assurance), and **Standard 923** (Vision-Based Detect and Avoid)
- **AC 903-001** (RPAS Operational Risk Assessment and Standard Scenarios STSC-001 to STSC-005) and **AC 901-002** (RPOC Manual Development)
- **JARUS SORA v2.5** methodology, applied as supporting risk assessment practice under the CARs
- The conditions of the RPAS Operator Certificate held by the Organization
- The conditions of any valid SFOC held by the Organization

#### 1.3.1 Core Operating Rule

> **Fly within the parameters your pilot certificate allows. Operations beyond those parameters require a valid SFOC held by your Organization, and only pilots granted privileges under that SFOC may conduct them, in accordance with its conditions.**

> **Order of authority: fly under the Basic certificate where the task fits it, then the Advanced certificate. Use the SFOC only when the task needs what the certificates do not allow.**

The Program permits each pilot the privileges of their pilot certificate and/or the Organization's SFOC, within its conditions.


> **This manual is the documentation itself.** It supersedes the Program's earlier standalone policies, procedures, and forms, which are no longer maintained separately. References in this suite point to sections of these manuals, not to documents held elsewhere.

### 1.4 Related Documents

| Document Number | Document Title |
|-----------------|----------------|
| Safety Manual (Safety Management System) | Safety Management System Manual |
| Forms & Maintenance Manual 1 (Maintenance Control) | Maintenance Control Manual |
| Safety Manual 2 (Emergency Procedures) | Emergency Response Procedures |
| Safety Manual 7 (Quality Assurance Program) | Quality Assurance Program |
| People & Equipment Manual 4 (Pilot Competency Records) | Pilot Competency Records |
| Safety Manual 3 (SORA Documentation) | SORA Documentation Package |
| Training Manual | Pilot Training Program |

---

## 2. Operating Certificates and Authority

### 2.1 Certificate Structure

Each participating organization holds its own certificates. This shared documentation supports each Organization's RPOC and SFOC applications and serves as common program policy; certificates themselves are issued to, and held by, each Organization individually.

| Certificate | Held By | Purpose |
|-------------|---------|---------|
| RPAS Operator Certificate (RPOC), CAR 901.214 | Each Organization | Required for Level 1 Complex (Division VI) BVLOS operations |
| SFOC-RPAS, CAR 903.03 | Each Organization (as required) | Operations beyond certificate privileges (e.g. STSC-003 high altitude VLOS, STSC-004 BVLOS with visual observer DAA) |
| Pilot Certificates, CAR 901.55 / 901.64 / 901.90 | Individual pilots | Basic, Advanced, or Level 1 Complex privileges |

### 2.2 Certificate Register (Per Organization)

Each Organization maintains its own certificate register internally and references this documentation when applying. The register records, at minimum:

| Record | Detail |
|--------|--------|
| RPOC | Number, issue date, Accountable Executive named on application (CAR 901.214) |
| SFOC(s) | Number, validity period, authorized operations, pilots granted privileges (CAR 903.03/903.04) |
| Standard 922 Declarations | RPAS models and declarations relied upon (CAR 901.95, 901.194) |
| ATS Authorizations | Any standing authorizations for controlled airspace (CAR 901.71) |

The register is made available to Transport Canada on request (CAR 901.217(4), 901.221(2)) and reviewed at least annually.

This manual, the maintenance control manual (Forms & Maintenance Manual) and the records kept under CAR 901.223 are also made available to the Minister on request (CAR 901.217(4)).

### 2.3 Accountable Executive Accountability - CAR 901.217 and 901.218

Each Organization appoints an Accountable Executive (CAR 106.02, CAR 901.218(2)) who:

1. **Has overall responsibility** for operations authorized under the Organization's RPOC or SFOC, including compliance with the Canadian Aviation Regulations, RPOC and SFOC conditions, and Program policies
2. **Is accountable to Transport Canada** for all RPAS operations conducted under the authority of that RPOC or SFOC
3. **Has control of the financial and human resources** needed for safe operations, maintenance, training, and safety management
4. **Maintains authority** to suspend operations, ground aircraft, or restrict pilot privileges when safety concerns arise
5. **Controls the safety processes** required by CAR 901.218 and cannot delegate this accountability

Each Organization also appoints a Person Responsible for RPAS Maintenance (CAR 901.220) and designates a Pilot-in-Command for every operation, including every Level 1 Complex (Division VI) operation (CAR 901.222) and every operation under an SFOC.

When the Accountable Executive is replaced, the Organization sends Transport Canada a signed statement that the new Accountable Executive has accepted the responsibilities of the position, within 30 days after the appointment.

### 2.4 Authorized Operations

Operations available to Program pilots depend on the pilot certificate held and the certificates held by their Organization:

| Pilot Certificate | Under Organization RPOC | Under Organization SFOC (if held and granted) |
|-------------------|-------------------------|-----------------------------------------------|
| Advanced (CAR 901.64) | VLOS / EVLOS / sheltered operations per Division V, max 400' AGL | STSC-003 High Altitude VLOS to the SFOC altitude limit (1000' AGL maximum) per SFOC conditions. No BVLOS: BVLOS requires Level 1 Complex |
| Level 1 Complex (CAR 901.90) | All Advanced privileges, plus Division VI BVLOS: uncontrolled airspace, max 400' AGL, over sparsely populated areas or at least 1 km from populated areas | STSC-003 High Altitude VLOS to the SFOC altitude limit (1000' AGL maximum); STSC-004 Low-Risk BVLOS; both per SFOC conditions |

### 2.5 Pilot Certification Requirements

There is no standing roster in this shared documentation; each Organization records its authorized pilots internally (CAR 901.223). A person is a certified pilot under the Program, and may act as PIC, when all of the following are met:

| Requirement | Standard |
|-------------|----------|
| Pilot Certificate | Advanced Operations (CAR 901.64) or Level 1 Complex Operations (CAR 901.90) |
| Recency | Met within the preceding 24 months (CAR 901.65 / 901.91) |
| Program Training | Foundation and aircraft type training completed, competency assessment passed (Training Manual) |
| Authorization | Signed off by the Organization's Chief Pilot and recorded per CAR 901.223 |

Additional privileges:

- **Division VI BVLOS (under the Organization's RPOC):** requires the Level 1 Complex certificate (CAR 901.89) and a designated PIC for the operation (CAR 901.222)
- **STSC-003 / STSC-004 (under the Organization's valid SFOC):** requires the pilot to be granted privileges under that SFOC and to comply with its conditions. STSC-004 also requires a Level 1 Complex certificate
- **Visual Observers:** A visual observer is a crew member trained to assist the pilot in ensuring the safe conduct of a flight (CAR 900.01). **VOs apply to all operation types**, and the qualification is the same throughout: the person must be trained under this RPOC's training program (CAR 901.219). No pilot certificate is required to act as a VO, with one exception: on a flight above 400' AGL under an SFOC, the VO holds an RPA pilot certificate. A trained VO may be used on any operation, whether a VO is required for that operation or simply useful. Two additional requirements come from the regulations for specific operations and sit on top of the RPOC training, they do not replace it: for extended VLOS the VO must also hold a pilot certificate and remain within 2 NM of the aircraft (CAR 901.75), and where BVLOS relies on visual observer detect and avoid, VO training must meet Standard 923 (CAR 901.95(2))

### 2.6 Operating Area

- Sea to Sky Corridor, British Columbia (the full corridor and surrounding terrain)
- Each Organization's search and rescue jurisdiction
- Provincial parks and wilderness areas in the region
- Operations may be conducted throughout British Columbia as required for SAR missions, subject to appropriate airspace authorizations

---

## 3. Concept of Operations (CONOPS)

### 3.1 Preamble

This Concept of Operations outlines RPAS operations conducted under the S2S SAR Drone Program by its participating Sea to Sky corridor search and rescue organizations, operating throughout the Sea to Sky Corridor of British Columbia. It supports each Organization's RPOC and, where applicable, SFOC applications.

**Scope.** The Program conducts any RPAS operation that supports search and rescue activity, using any aircraft eligible under Section 4.1, within the authority the pilot and Organization hold. The Program is not limited to a fixed list of mission types: as SAR practice and aircraft capability develop, new operation types are adopted under the same framework of authority, risk assessment, training, and procedure that governs the operations described here.

**Operation types currently conducted or provided for**, each with its procedure in this manual:

| Operation type | Procedure |
|----------------|-----------|
| Area search and subject location | Section 7 (Search Operations); flight profile 3.9.2 |
| Scene overview and situational awareness | Section 7.7; flight profile 3.9.3 |
| Subject overwatch and tracking | Sections 7 and 3.9.3 |
| Hazard and terrain assessment for ground and air teams | Sections 7 and 9 (Environmental Operations) |
| Support to helicopter and technical rescue operations | Sections 7.7 and 8 (Communications) |
| Night and low-light operations, including aerial lighting | Sections 3.9.3 and 9 |
| Mapping, imagery capture, and post-incident documentation | Section 7 |
| Payload delivery to a subject or team | Section 13 (Payload Delivery Operations) |
| Training, currency, and exercise flights | Training Manual |

**Authority envelopes available**, which apply across every operation type above rather than defining separate missions:

- **VLOS, EVLOS, and sheltered operations (CARs Division V):** conducted under the pilot's certificate
- **Level 1 Complex Operations (CAR 901.87):** BVLOS in uncontrolled airspace, max 400' AGL, under the Organization's RPOC by Level 1 Complex pilots
- **(STSC-003)** VLOS above 400' AGL up to the SFOC altitude limit (1000' AGL maximum), under the Organization's valid SFOC
- **(STSC-004)** BVLOS over low-risk ground areas using visual observer DAA, by Level 1 Complex pilots under the Organization's valid SFOC
- **Medium RPA operations** for payload delivery, per Section 13

The operation type determines what the crew is trying to achieve. The authority envelope determines what they are permitted to do while achieving it. Both must be satisfied for every flight (Core Operating Rule, 1.3.1).

### 3.2 Public Good and Objective

The S2S SAR Drone Program provides RPAS capability to the volunteer search and rescue organizations of the Sea to Sky corridor of British Columbia, each a first responder non-profit providing 24/7 SAR services in its own jurisdiction. The primary objective is to conduct safe and effective RPAS operations of whatever type the SAR task requires, in support of saving lives and reducing risk to ground and air crews.

| Objective | Performance Criteria |
|-----------|---------------------|
| Safe Operation | Zero incidents and near-misses; full adherence to checklists; successful emergency protocol execution |
| Mission Effectiveness | The operation achieves what the task required of it, whether locating a subject, informing a decision, supporting a rescue in progress, or delivering equipment |
| Information to Decision Makers | Timely, accurate imagery and reporting to SAR Management, with minimal latency |
| Risk Reduction | Ground and air crews exposed to less hazard because the aircraft was used in their place where practical |
| Efficiency | Reduction in average mission time without compromising safety |
| Adaptability | New operation types are adopted under the existing framework rather than requiring a parallel one |

### 3.3 Standard Scenario Scope

#### STSC-003: Low-Risk High Altitude VLOS

| Parameter | Detail |
|-----------|--------|
| Type of Operation | Visual Line-of-Sight (VLOS) operations above 400 ft AGL |
| Operational Area | Anywhere within the Program boundary; minimum distance per CAR Part 901 |
| Altitude | Maximum 1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace. Limited by VLOS; RPA must descend below 400 ft AGL or enter Atypical Airspace within one minute |
| Airspace | Uncontrolled only; ≥2 NM horizontal and 1500 ft vertical from controlled airspace |
| Risk Assessment | Assigned SORA SAIL II |

**Altitude Rationale:** Standard flight operations are conducted at 400' AGL using terrain-following profiles. The 1000' AGL maximum accommodates Return-to-Home (RTH) scenarios in mountainous terrain where the operator cannot maintain terrain-following and the RPAS must climb to safely clear obstacles.

#### STSC-004: Low-Risk BVLOS

| Parameter | Detail |
|-----------|--------|
| Type of Operation | BVLOS over low-risk ground areas; VO DAA as primary air-risk mitigation |
| Operational Area | ≥2 NM outside areas >25 people/km²; ≥1 km outside areas >5 people/km² |
| Altitude | Limited to 400 ft AGL maximum |
| Airspace | ≥5 NM from aerodromes; ≥2 NM horizontal and 1500 ft vertical from controlled airspace |
| Risk Assessment | Assigned SORA SAIL II |

### 3.4 Team Composition

#### Pilot In Command (PIC)
- Validate maintenance; comply with regulations, certificate privileges, and the conditions of any applicable SFOC
- Monitor RPAS; plan operations; conduct Rapid Site Survey briefings
- Communicate to authorities; prepare incident/accident reports

#### Visual Observer (VO)
- Monitor airspace for hazards; communicate to PIC; maintain sterile cockpit
- Assist in setup/teardown; double-check maintenance; prepare payloads

### 3.5 Pilot Staging Process

| Level | Description | Allowed Operations | Progression |
|-------|-------------|-------------------|-------------|
| Trainee | Onboarding and supervised training | Training flights under direct supervision | Enrolled in the Program training stream |
| Basic | TC Basic certificate plus Program basic training | Whatever the Basic certificate allows | Trainee level complete; trainer satisfied |
| Advanced | TC Advanced certificate plus Program advanced training | Whatever the Advanced certificate allows, across all operation types | Basic level complete; trainer satisfied |
| SFOC | Trained on the standard scenarios and standing SFOCs held | Operations within the SFOC, per its conditions | Advanced level complete; granted under the SFOC |
| L1C | TC Level 1 Complex certificate plus Program BVLOS training | Division VI BVLOS under the Organization RPOC | Advanced level complete; trainer satisfied |
| Flight Reviewer | Internal Program appointment | Conducts Program flight reviews and sign-offs | Chief Pilot appointment |

Progression is by demonstrated readiness rather than a flight count. Full detail is in the Training Manual.

### 3.6 Operational Constraints (NO-GO)

Operations shall NOT proceed if ANY of the following conditions exist:

- Weather breaches the manufacturer's limits for the aircraft (wind, temperature, precipitation); high wind warnings on Ground Control
- Operator fatigue or anxiety; unmanaged launch/land site contamination
- Risk of conflict with any airspace user
- Battery less than 90% full
- Missing access to the Program manuals (Ops Manual, CONOPS, Site Survey, and any applicable SFOC)

> **WITHOUT THESE DOCUMENTS READILY AVAILABLE - DO NOT FLY.**

### 3.7 In-Field Rationale

- **BVLOS:** Permitted when the operation, of whatever type, requires reach or awareness beyond VLOS, with the command and control link intact and the authority for BVLOS held
- **High-Altitude (>400 ft AGL):** Permitted only under a valid SFOC or ATS authorization, and only when the operation requires the altitude, for example for a field of view essential to the task or for terrain clearance on return

> **Under no circumstances is an operator permitted to fly BVLOS or at high altitude unless it is required by the SAR operation and the authority for it is held.**

### 3.8 Hierarchy of Operational Safety

| Priority | Area | Description |
|----------|------|-------------|
| 1 | Bystander Safety | Safety to bystanders (uninformed persons and manned aircraft). Must not put at risk the larger environment. |
| 2 | Adherence to Regulations | CARs Part IX, certificate privileges and SFOC conditions, and Program Operational Procedures. |
| 3 | RPAS Preservation | Ensure safe return to maintain future operational availability. |
| 4 | Subject Finding | Identifying, locating and assisting persons in need - the ultimate measure of mission success. |

### 3.9 Phases of Flight Operations

#### 3.9.1 Post-Launch Systems Check (All Operations - MANDATORY)

> **Immediately following launch on EVERY flight, the PIC shall conduct an Attitude and Movements Check at a safe hover altitude (3-5 meters AGL) before proceeding:**
>
> - Verify stable hover with no drift or oscillation
> - Test pitch, roll, and yaw responses
> - Confirm altitude hold, camera/gimbal, telemetry, GPS lock and home point
>
> **CRITICAL: If ANY abnormality is detected, LAND IMMEDIATELY and troubleshoot.**

#### 3.9.2 Search Flight Profile

Applies to area search, subject location, and any operation whose purpose is to find something. The same phase structure supports mapping and documentation flights.

**Starting Point:** All flights begin at the Last Known Position (LKP) or reference markers identified by SAR Management. From the starting point, all search patterns work OUTWARD.

| Phase | Description |
|-------|-------------|
| Rapid Response Site Survey | Conduct onsite assessment |
| Site Preparation | Place pylons, warning signs, launch pad |
| Flight Planning | Determine subject location; establish VLOS; develop plan |
| Launch & Test | Gain altitude; conduct attitudes and movements check |
| Transition Flight | Fly to scanning area; transition to BVLOS if applicable; 45° camera |
| Scanning Flight | Grid-like pattern; monitor via ground control; 45°-nadir |
| Location Marking | Mark location using ground control or secondary device |
| Return Flight | Orient toward launch; assess return path via live feed |
| Land | Return at safe altitude; descend vertically to pad |

#### 3.9.3 Overwatch and Support Flight Profile

Applies to scene overview, subject overwatch and tracking, hazard assessment for teams on the ground, support to helicopter and technical rescue operations, and night or low-light work including aerial lighting.

**Scene Observation:**
- Maintain visual overview of rescue site
- Monitor access routes
- Provide real-time aerial perspective
- Track subject movement

**Active Rescue Support:**
- Aerial lighting during low-light operations
- Continuous eyes-on-subject
- Illuminate approach routes
- Support helicopter operations

| Phase | Description |
|-------|-------------|
| Rapid Response Site Survey | Conduct onsite assessment |
| Flight Planning | Determine operational boundaries; design area capture flight |
| Launch | Gain altitude; orient toward planned travel |
| Loiter for Scanning | Transition to SA data gathering; may enter BVLOS |
| Scan | Fly transitionally to capture rescue team safety data |
| Slow Exit | Return RPA to VLOS slowly |
| Return & Land | Fly to launch; descend vertically to pad |

#### 3.9.4 Other Operation Types

Payload delivery has its own profile and procedures at Section 13. For any operation type not described above, the PIC builds the profile from the phase structure of 3.9.2 or 3.9.3, whichever fits the task, and confirms with the Chief Pilot where the operation is materially different from anything previously conducted. New profiles that prove useful are added to this Section so the Program's documented practice keeps pace with what it actually does.

### 3.10 Operational Safety Objectives (OSO) Reference

| OSO # | Topic | the Program Evidence |
|-------|-------|---------------|
| 1 | Operator Competency | Comprehensive Ops Manual; all pilots advanced certified |
| 3 | Maintenance | Strictly per the Program Ops Manual; AirData secondary check |
| 7 | Pre-Flight Inspection | Detailed in Ops Manual; included in AirData portal |
| 8,11,14,21 | Operational Procedures | Ops Manual and CONOPS; regular review meetings |
| 9,15,22 | Crew Training | All operators trained on JARUS SORA and OSOs |
| 16 | Multi-crew Coordination | the Program Ops Manual crew communication procedures |
| 17 | Crew Fitness | Ops Manual fitness requirements; Rapid Site Survey fit-for-duty |
| 23 | Environmental Limits | Manufacturer limitations per Ops Manual |

---

## 4. Aircraft

### 4.1 Aircraft Eligibility

The Program does not restrict operations to a fixed list of models. Any RPAS may be operated under this documentation provided it meets the eligibility criteria below and is entered in the Organization's aircraft register before use.

| Criterion | Requirement |
|-----------|-------------|
| Registration | Registered with Transport Canada and marked with its registration number (CAR 900.13, 900.14) |
| Safety assurance | For operations requiring it, covered by a manufacturer declaration under Standard 922 appropriate to the intended operation (CAR 901.194); for Division VI BVLOS, the declaration required by CAR 901.95 |
| Mass and class | Within the mass and dimension limits assumed by the Program's risk assessment (small RPA up to 25 kg; the SORA assessment in the Safety Manual assumes a 1 m, 25 m/s class aircraft). Aircraft outside these assumptions require a revised risk assessment before use |
| Serviceability | Maintained under the Organization's Maintenance Control Manual, serviceable and airworthy for the intended flight (CAR 901.29) |
| Configuration | Equipped for the intended operation, including anti-collision lighting for BVLOS (CAR 901.38.1) and any equipment required by an applicable SFOC |
| Crew qualification | Pilots hold current type-specific training and competency sign-off for that model (Training Manual Section 4) |
| Suitability | Assessed by the Chief Pilot as suitable and safe for the intended operating environment |

Aircraft that do not meet a criterion above are not flown on Program operations. Where an Organization introduces a new type, the Chief Pilot records the eligibility assessment, adds the type to the aircraft register and maintenance program, and establishes type training before the aircraft is tasked.

### 4.2 Current Reference Fleet

The following aircraft are the models most widely used by SAR organizations at present and are documented in detail throughout this suite as the reference types. They are examples of eligible aircraft, not the limit of what may be flown.

| Aircraft | MTOM | Notes |
|----------|------|-------|
| DJI M30T | 4.07 kg | Reference type; specifications and procedures documented below |
| DJI Matrice 4TD | 2.09 kg | Reference type; specifications and procedures documented below |

Where this documentation gives model-specific procedures, checklists, or figures for these types, the equivalent information for any other eligible aircraft is drawn from that aircraft's flight manual and recorded in the Organization's aircraft register.

### 4.3 DJI Matrice 30T (M30T) Specifications

| Specification | Value |
|---------------|-------|
| Manufacturer | DJI |
| Model | Matrice 30T |
| MTOW | 4069 g (3770 g with two batteries, no added payload) |
| Category | Small RPAS (>250g, <25kg) |
| Propulsion | 4-rotor electric |
| Sensors | Wide, Zoom, Thermal, Laser Rangefinder |
| Max Flight Time | 41 minutes |
| Operating Temperature | -20°C to 50°C |
| Wind Resistance | 12 m/s |
| Transmission Range | 15 km (O3 Enterprise) |
| Battery Type | TB30 (5880 mAh) |
| IP Rating | IP55 |
| GNSS | GPS + GLONASS + Galileo + BeiDou |
| RTK Support | Yes (with D-RTK 2 or Network RTK) |

### 4.4 DJI Matrice 4TD (M4TD) Specifications

| Specification | Value |
|---------------|-------|
| Manufacturer | DJI |
| Model | Matrice 4TD |
| MTOW | 2090 g |
| Category | Small RPAS (>250g, <25kg) |
| Propulsion | 4-rotor electric |
| Sensors | Wide, Tele, Thermal |
| Max Flight Time | 54 minutes (47 minutes hover) |
| Operating Temperature | -20°C to 45°C |
| Wind Resistance | 12 m/s |
| Transmission Range | 20 km (O4 Enterprise) |
| Battery Type | DJI Enterprise Series Battery |
| IP Rating | IP54 |
| GNSS | GPS + GLONASS + Galileo + BeiDou |
| RTK Support | Yes (Network RTK) |

### 4.5 RPAS Capability Requirements

All authorized RPAS must be capable of:
- Flying 8 NM
- Sustained winds 10-12 m/s
- Operating -10 to +35°C
- High resolution/zoom imaging
- Omnidirectional obstacle avoidance
- Reliable C2 links

---

## 5. Operating Authority and Standard Scenario Operations

### 5.1 Operating Authority Framework

> **Core Operating Rule: Fly within the parameters your pilot certificate allows. Operations beyond those parameters require a valid SFOC held by your Organization, and only pilots granted privileges under that SFOC may conduct them, in accordance with its conditions.**

> **Order of authority: fly under the Basic certificate where the task fits it, then the Advanced certificate. Use the SFOC only when the task needs what the certificates do not allow.**

| Operation | Authority | Pilot Requirement |
|-----------|-----------|-------------------|
| VLOS / EVLOS / sheltered, max 400' AGL | Pilot certificate (Divisions IV / V) | Advanced or Level 1 Complex |
| Low-Risk BVLOS, max 400' AGL, uncontrolled airspace | Organization RPOC (Division VI) | Level 1 Complex |
| Low-Risk BVLOS with visual observer DAA (STSC-004) | Organization's valid SFOC | Level 1 Complex, granted under the SFOC |
| High Altitude VLOS above 400' AGL to the SFOC altitude limit, 1000' AGL maximum (STSC-003) | Organization's valid SFOC | Advanced or Level 1 Complex, granted under the SFOC |

STSC-003 and STSC-004 are Transport Canada standard scenarios (AC 903-001, Appendix D) used by participating organizations to apply for and operate under SFOCs. Where no valid SFOC is held, those envelopes are not available and operations are limited to certificate privileges.

> **BVLOS requires a Level 1 Complex pilot, whether under the Organization's RPOC or its SFOC (Transport Canada RPAS Flight Operations, 24 Nov 2025). No BVLOS operation is flown above 400' AGL: no certificate or SFOC held by the Program authorizes BVLOS and high altitude together.**

### 5.2 Scenario Parameters

| Parameter | Level 1 Complex BVLOS (RPOC) | STSC-003 (SFOC) | STSC-004 (SFOC) |
|-----------|------------------------------|-----------------|-----------------|
| Operation Type | Low-Risk BVLOS | High Altitude VLOS | Low-Risk BVLOS |
| Visibility | BVLOS permitted | VLOS maintained | BVLOS permitted |
| Max Altitude | 400' AGL | 1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace | 400' AGL |
| Ground Environment | Sparsely populated (more than 5, up to 25 people/km²) or at least 1 km from a populated area (CAR 901.87) | Per SFOC conditions | Sparsely populated per SFOC conditions |
| Airspace | Uncontrolled only | Uncontrolled (Class G) | Uncontrolled (Class G) |
| Aerodrome Standoff | At least 5 NM from listed aerodromes (CAR 901.47(3)) | Per SFOC conditions | At least 5 NM from listed aerodromes |
| ATS Coordination | Not required | Any the SFOC requires | Not required |
| Pilot Certificate | Level 1 Complex | Advanced or higher, granted under SFOC | Level 1 Complex, granted under SFOC |

### 5.3 Level 1 Complex BVLOS Operations (Division VI, under RPOC)

#### 5.3.1 Regulatory Conditions

- Pilot holds a Level 1 Complex pilot certificate (CAR 901.89, 901.90) and meets recency (CAR 901.91)
- Operation conducted by, or on behalf of, an RPAS operator holding a valid RPOC (CAR 901.88)
- A Pilot-in-Command is designated for the operation (CAR 901.222)
- Maximum altitude 400' AGL (CAR 901.25); uncontrolled airspace only
- Ground environment: over a sparsely populated area (more than 5, up to 25 people/km²) or at a distance of at least 1 km from a populated area (more than 5 people/km²) for small RPA; medium RPA require at least 1 km from any populated area (CAR 901.87)
- Weather: ground visibility at least 3 SM and clear of cloud (CAR 901.34(3))
- Anti-collision lights on: white, flashing 40 to 100 cycles per minute, visible 1 mile in all directions (CAR 901.38.1)
- At least 5 NM from any aerodrome listed in the CFS or Water Aerodrome Supplement (CAR 901.47(3))
- Standard 922 declaration in place for the RPAS model (CAR 901.95); the Program uses visual observer detect and avoid in accordance with Standard 923, which satisfies CAR 901.95(2) in lieu of a 922.10 DAA declaration
- The Organization's RPAS Operations Manual immediately available to crew (CAR 901.30(2))

#### 5.3.2 Program Operating Limits

- Maximum distance: set by the PIC for each flight (CAR 901.28(c)) and recorded in the site survey
- Visual observers deployed in accordance with Standard 923 detection volume requirements
- Lost link procedures pre-programmed and briefed

### 5.4 STSC-003 High Altitude VLOS Procedures (SFOC Required)

STSC-003 operations may only be conducted where the Organization holds a valid SFOC authorizing them, by pilots granted privileges under that SFOC. STSC-003 operates within a maximum altitude of 1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace. Standard operations are conducted at 400' AGL using terrain-following profiles. The 1000' AGL ceiling accommodates Return-to-Home (RTH) emergency scenarios in mountainous terrain where terrain-following cannot be maintained.

#### 5.4.1 STSC-003 Operational Limitations

- Maximum altitude: 1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace
- Flights stay at least 2 NM horizontally and 1500 ft vertically from controlled airspace
- Minimum weather: 3 SM visibility, clear of cloud
- Day or night. At night the RPA carries position lights that keep it visible to the pilot and visual observers (CAR 901.39)
- VLOS maintained at all times
- Uncontrolled airspace only. Any coordination the SFOC requires is completed before operations
- Built-up areas are excluded (Section 6.8.3)
- Crew per Section 5.8

#### 5.4.2 Air Traffic Notification and Coordination

Local air traffic is notified at the start of any SAR response, because a SAR call-out is likely to bring helicopters into the area. Local operators are contacted when an operation above 400' AGL is planned (Section 8.8.3).

STSC-003 is flown in uncontrolled airspace only. Any coordination the Organization's SFOC requires is completed before the flight.

> If coordination required by the SFOC cannot be completed, STSC-003 privileges are not available for that mission. Operate within certificate privileges instead (Section 5.1).

Contacts for the flight information centre, aerodromes and local operators are in Section 14 and in the Site Survey Master, Section 7.

#### 5.4.3 Altitude Band Procedures

| Altitude Band | Requirements | Additional Procedures |
|---------------|--------------|----------------------|
| Surface - 400' AGL | Standard VLOS | Normal operations |
| Above 400' AGL to the SFOC altitude limit | SFOC conditions apply; visual observer who holds an RPA pilot certificate | Enhanced VO positioning; active radio watch on 126.7 MHz or the local frequency; descent below 400' AGL within one minute available at all times |

#### 5.4.4 Emergency Descent Procedure

1. **IMMEDIATELY** initiate descent
2. **DESCEND** at max safe rate
3. **TARGET** altitude below 400' AGL
4. **MAINTAIN** horizontal position or move away from traffic

### 5.5 STSC-004 Low-Risk BVLOS Procedures (SFOC)

STSC-004 covers low-risk BVLOS with visual observer DAA where the Organization holds a valid SFOC authorizing it. The pilot must hold a Level 1 Complex certificate and be granted privileges under the SFOC; Advanced pilots may not conduct BVLOS. Within Division VI limits, Level 1 Complex pilots can fly the same envelope under the Organization's RPOC (Section 5.3) without the SFOC.

#### 5.5.1 STSC-004 Operational Limitations

- Maximum altitude: 400' AGL
- Maximum distance: set by the PIC for each flight (CAR 901.28(c)), within SFOC conditions
- Minimum weather: 3 SM visibility, clear of cloud
- Sparsely populated areas only (more than 5, up to 25 people/km²), verified by site survey
- Visual observers deployed per SFOC and Standard 923
- Anti-collision lights on (CAR 901.38.1)
- At least 5 NM from listed aerodromes (CAR 901.47(3))
- Lost link procedures must be pre-programmed

#### 5.5.2 Pre-Flight Requirements

- Verify ground environment meets the sparsely populated definition (more than 5, up to 25 people/km²)
- Establish ground observation of the area (SORA mitigation M1(C))
- Confirm weather within limits
- Set RTH altitude and lost-link action so the aircraft stays at or below 400' AGL on the return path (Section 5.1)
- Confirm the altitude reference: the flight display shows height above the takeoff point, not above the ground beneath the aircraft
- Verify C2 link margin adequate

#### 5.5.3 Ground Risk Buffer

Per CAR 900.01 the operational volume comprises the flight geography, the contingency volume, and the ground risk buffer; the buffer must be at least equal to the planned maximum altitude (1:1).

| Aircraft | Max Speed | Glide Ratio | Max Alt | Calc. GRB | Applied GRB |
|----------|-----------|-------------|---------|-----------|-------------|
| DJI M30T | 23 m/s | ~1:1 | 400' | ~37m | 50m |
| DJI M4TD | 21 m/s | ~1:1 | 400' | ~34m | 50m |

#### 5.5.4 Lost Link Behavior - DJI M30T

| Behavior | PIC Action |
|----------|------------|
| Warning displayed, continues flight | Attempt reconnection |
| Hover in place | Move to better signal area |
| Begin RTH if not restored | Monitor telemetry |
| Auto-RTH at preset altitude | Prepare for landing |
| PIC control resumed | Assess and continue/abort |

#### 5.5.5 Weather Minimums for BVLOS (CAR 901.34(3))

| Parameter | Minimum | Maximum |
|-----------|---------|---------|
| Visibility | 3 SM | - |
| Ceiling | Clear of cloud | - |
| Wind | - | The manufacturer's limit for the aircraft, gusts included (12 m/s for the M30T and M4TD) |
| Temperature | -20°C | +45°C |
| Precipitation | None | - |

### 5.6 GPS Failure Procedures

Follow the Safety & Emergency Manual, Section 2.5 (GPS Failure Procedures), including 2.5.4 for GPS failure during BVLOS. The procedure is kept in one place.

### 5.7 Time-Critical SAR Operations

#### 5.7.1 Selecting Authority Under Time Pressure

When a SAR activation arrives, the PIC identifies the operating authority available now and flies within it. There is no notification decision tree: fly within the parameters your certificate allows, or under a valid SFOC if one is held and its conditions (including any coordination it requires) can be met before launch.

| Authority Available | Capability |
|---------------------|------------|
| Pilot certificate only | VLOS / EVLOS / sheltered per Division V; L1C pilots may also fly Division VI BVLOS under the Organization's RPOC, max 400' AGL |
| Valid SFOC, conditions met | Add STSC-003 high altitude VLOS (to the SFOC altitude limit, 1000' AGL maximum) and/or STSC-004 BVLOS for Level 1 Complex pilots, per the SFOC |

#### 5.7.2 Operational Effectiveness at 400' AGL

- Optimal thermal detection altitude (80-120m AGL) falls within the 400' AGL limit
- Terrain-following search patterns are well-suited to mountainous SAR environments
- Level 1 Complex BVLOS under the RPOC requires no ATS coordination in uncontrolled airspace, supporting immediate launch

#### 5.7.3 Terrain-Following Operations

- Maintain consistent AGL following natural terrain contours
- Optimal thermal search: 80-120 meters (260-400 feet) AGL
- Use contour search patterns in mountainous terrain
- RTH altitude must clear the highest terrain on the return path. On BVLOS flights it must also keep the aircraft at or below 400' AGL; if both can't be met, the leg is not flown BVLOS

#### 5.7.4 Time-Critical Pre-Flight Checklist

- [ ] Operating authority identified (certificate privileges / RPOC Division VI / valid SFOC)
- [ ] If SFOC privileges used: SFOC valid, pilot granted, conditions (including any coordination the SFOC requires) met
- [ ] Maximum altitude set per authority selected
- [ ] Terrain-following flight plan briefed
- [ ] Crew briefed on operational constraints

### 5.8 Crew Configuration

| Operation Type | Minimum Crew | Recommended |
|----------------|--------------|-------------|
| VLOS <400' AGL | PIC + 1 VO | PIC + 1 VO + 1 Assist |
| STSC-003 above 400' AGL | PIC + 1 VO who holds an RPA pilot certificate | More VOs where the mission or traffic watch needs them |
| BVLOS (Division VI or STSC-004) | PIC + 1 VO | PIC + 1 VO + 1 Assist |

Crew above the minimum is set by the mission and its detect-and-avoid needs, and by any crew condition in the SFOC.

---

## 6. Site Survey and Flight Planning

### 6.1 Purpose - CAR 901.27

To ensure that all Program RPAS operations are planned effectively to mitigate risk and ensure compliance with CARs 901.27 (Site Survey) and 901.24 (Pre-flight Information).

### 6.2 Site Survey Types

| Type | Use Case |
|------|----------|
| Comprehensive Site Survey | In-depth assessment of ground and air risks, serving as baseline |
| Rapid Site Survey | Completed immediately prior to any RPAS operations; real-time risk identification |

### 6.3 Site Survey Requirements - CAR 901.27

Prior to takeoff, the PIC must conduct a site survey assessing:

1. **Operational Boundaries:** Defining horizontal and vertical limits (Lat/Long and Altitude)
2. **Airspace Class:** Verifying classification (Class G, Controlled Zones) and checking NOTAMs
3. **Hazards:** Identifying physical obstacles (wires, towers, trees) and environmental factors

#### 6.3.1 Population Density Assessment

- **Standard Ops:** Ensuring separation from bystanders (30m for Basic/Advanced, or as per "Sheltered" rules)
- **Level 1 Complex (BVLOS):** Verifying population density <25 people/km² using Census data
- **Sheltered Status:** If conducting Sheltered Operations (<30m from people/buildings), identify the specific obstacle acting as "shield"

### 6.4 The Rapid Site Survey (Emergency Call-Outs)

For time-critical SAR missions where a desktop study is impossible, the PIC must complete the Program Rapid Site Survey on-site.

**Format:** Digital (EFB/Tablet) or laminated checklist in the Operations Kit

> **Minimum Standard:** Even in emergencies, the survey must confirm:
> - Airspace safety (conflict check via ForeFlight/NAV Drone)
> - No bystanders in the immediate Takeoff/Landing Zone
> - Weather suitability (wind/visibility)

> **Go/No-Go:** If the Rapid Survey reveals risks that cannot be mitigated (e.g., icing, non-cooperative bystanders), the operation is a No-Go.

#### 6.4.1 Operating Authority Selection for Time-Critical Operations

During the Rapid Site Survey, the PIC identifies the operating authority available and flies within it (Core Operating Rule, Section 1.3.1):

| Authority | Availability Check | Capability |
|-----------|--------------------|------------|
| Pilot certificate (Division IV/V) | Always available to certified, current pilots | VLOS / EVLOS / sheltered, max 400' AGL |
| Organization RPOC (Division VI) | Pilot holds Level 1 Complex certificate; Division VI conditions met (Section 5.3.1) | BVLOS, max 400' AGL, uncontrolled airspace, no ATS coordination required |
| Organization SFOC | SFOC valid, pilot granted privileges, all SFOC conditions (including any coordination the SFOC requires) can be met before launch | STSC-003 high altitude VLOS to the SFOC altitude limit (1000' AGL maximum); STSC-004 BVLOS for Level 1 Complex pilots |

> **This authority selection is a mandatory element of the Rapid Site Survey for all SAR callouts.**

### 6.5 Flight Authorization and Filing

- **Controlled Airspace:** Authorization via NAV Drone (or current NAV CANADA filing tool)
- **Advanced Operations:** Flight plan must include:
  - Date/time/duration
  - Maximum altitude
  - Boundary
  - Emergency contacts
  - Lost Link procedures

### 6.6 Record Keeping

- **Documentation:** The Site Survey (Standard or Rapid) is a legal document
- **Retention:** Records retained for 24 months per the Program standards (exceeding CAR 901.27)
- **Review:** Post-mission, update survey with actual conditions to aid future operations

### 6.7 Program Rapid Site Survey Checklist

#### 1. Crew Fitness & Roles
- [ ] PIC and VO designated and fit for duty (IMSAFE)
- [ ] Roles briefed (Who is on Comms? Who is flying?)

#### 2. Ground Risk Assessment
- [ ] Launch Zone: Clear of non-essential personnel and vehicles?
- [ ] Obstacles: Wires, trees, and towers identified?
- [ ] Public: Are we >30m from bystanders? (If NO, are we "Shielded"?)
- [ ] Security: Cones/Signage deployed if in a public area

#### 3. Airspace & Environment
- [ ] Location: Check ForeFlight/NAV Drone. Class G?
- [ ] Traffic: Scan area. Monitoring local frequency (122.8 / 126.7)
- [ ] Weather: Wind < limit? Visibility > 3 SM (BVLOS) or 2 SM (VLOS)?
- [ ] Icing: Temp > 0°C? (If < 0°C, execute Cold Weather Protocol)

#### 4. Emergency Plan
- [ ] Fly-Away: If drone flies towards [Direction], call [ATC/Unit Name]
- [ ] Nearest Hospital: [Location]
- [ ] Lost Link: RTH Altitude set to [Height] (Clear of trees?)

#### 5. Operating Authority (Time-Critical)
- [ ] Authority identified: certificate privileges / RPOC Division VI (L1C pilot) / valid SFOC
- [ ] If SFOC privileges used: pilot granted, all SFOC conditions (incl. any coordination the SFOC requires) met
- [ ] Maximum altitude set per authority selected (400' AGL unless SFOC permits higher)
- [ ] Terrain-following profile briefed
- [ ] Crew briefed on operational constraints

**Decision:** [ ] GO    [ ] NO-GO

**PIC Signature:** ___________________    **Date:** ___________________

### 6.8 Comprehensive Site Survey - Operational Theatre

#### 6.8.1 Description of Broad Operating Area

The Program region spans the Sea to Sky corridor, comprising the combined search and rescue jurisdictions of the participating organizations. It extends from Howe Sound and its islands in the south, north through the Squamish River and Elaho watersheds to Clendinning Provincial Park, and continues through the Whistler and Pemberton valleys to the surrounding alpine and interior boundaries of the region. Each Organization's specific boundary is recorded in its own tasking area documentation; the surrounding mountainous terrain is included throughout.

#### 6.8.2 Topography and Geography

The Program boundary is situated in the Sea to Sky corridor of British Columbia. The region is characterized by diverse and rugged natural landscape, positioned between the Coast Mountains to the east and Howe Sound to the west, and extending north through the Whistler and Pemberton valleys.

- **Mountainous Terrain:** Coast Mountains with steep, rocky slopes; elevations exceeding 2,000 metres
- **Valleys and River Systems:** Deep valleys following river systems including the Squamish, Cheakamus, Green, and Lillooet rivers
- **Forested Areas:** Dense temperate rainforests with coniferous and deciduous trees
- **Water Bodies:** Howe Sound and various lakes and rivers

#### 6.8.3 Population Density

The Program region corresponds to the Squamish-Lillooet Regional District census district, with a population density of 3.1 people/km² across its four municipalities (Squamish, Whistler, Pemberton, and Lillooet). Built-up areas are excluded for flights under an SFOC, which makes the effective density for those flights lower still. A built-up area is anywhere with infrastructure, housing, encampments, parking or anything else that indicates people or infrastructure at risk who are not part of the operation. Basic and Advanced flights are made in built-up areas under the pilot's certificate and its distance rules.

- **Gatherings of People:** Highly unlikely during SAR operations; if identified, planning includes 100' minimum mitigation
- **Security Measures:** Launch/land location secured with signage, high-visibility pylons, and VO acting as barrier
- **Minimum Separation:** 100' from all uninvolved persons at all times

### 6.9 Hazards Assessment

#### 6.9.1 Terrain Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Mountainous Terrain | Rapid elevation changes can disrupt GPS signals; risk of collisions with mountain slopes in low-visibility conditions | Use downloaded terrain model to identify elevation changes on planned path. Monitor RPAS location on ground control map and onboard camera live feed. |
| Valleys and Gorges | Signal loss due to surrounding topography; turbulent wind conditions may destabilize RPAS | Same as above |

#### 6.9.2 Vegetation Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Dense Forests | Tall trees can obstruct flight paths at low altitude; reduced visibility within forest areas | When flying within or under canopies, only use RPAS with omnidirectional radar or sonar obstacle detection. |
| Fallen Trees and Debris | Unexpected obstacles after storms | Same as above |

#### 6.9.3 Weather Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Rapid Weather Changes | Sudden shifts in wind speed/direction, unexpected rainfall, onset of fog | Check forecast before and during service. Pack anemometer for on-site wind monitoring. Remain vigilant of weather forming at or in the path of operation. |
| Wind Conditions | Unpredictable high winds in mountain passes and coastal areas | Same as above |
| Fog and Mist | Proximity to Howe Sound and rivers causes frequent low visibility | Same as above |

#### 6.9.4 Water Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Bodies of Water | Risk of RPAS falling into water due to mechanical failure or pilot error | Water, where people are not present, is recognized as a safe scuttle option in case of RPAS emergency. |
| River Currents | Strong currents could carry RPAS away if forced to land near rivers | Same as above |

#### 6.9.5 Human Activity Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Recreational Areas | Popular spots (Stawamus Chief, Shannon Falls) may have unexpected persons | the Program maintains 100' minimum separation from uninvolved persons. |
| Aircraft Traffic | Low-flying helicopters/planes for tourism, firefighting, or rescue | ROC-A certified pilots maintain airspace awareness at all times. SAR helicopters have direct comms with RPAS team. |

#### 6.9.6 Wildlife Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Birds | Various species may pose collision risk at lower altitudes | Evasive maneuvers for predatory birds followed by RTH. |
| Wildlife Encounters | Bears, deer may pose hazards during launch and recovery operations | Standard wildlife practices: no food left out, operators making noise, bear spray on hand. |

#### 6.9.7 Technical & Operational Hazards

| Hazard | Risk | Mitigation |
|--------|------|------------|
| Signal Interference | Rugged terrain and dense vegetation can interfere with GPS and communication signals | Maintain awareness of signal through telemetry feed. |
| Battery Drain | Cold temperatures at higher altitudes reduce flight time | PIC trained for frequent battery level reads; flight time managed accordingly. |

---

## 7. Search Operations

### 7.1 Purpose and Scope

This section establishes standard operating procedures for RPAS search operations conducted by the S2S SAR Drone Program, covering search pattern execution, coordination protocols, and integration with ground teams.

### 7.2 Search Starting Point (All Patterns)

Search flights, and any operation tasked from a known reference, begin at the starting point identified by SAR Management:

- Last Known Position (LKP) of the subject
- Physical evidence location (e.g., subject's belongings, hat, pack)
- Witness sighting location; vehicle or point last seen (PLS)
- Other markers designated by SAR Manager

> **Search Direction:** From the designated starting point, ALL search patterns work OUTWARD. This methodology ensures:
> - Highest probability area is searched first
> - Systematic, methodical coverage expanding from datum
> - No gaps in search coverage
> - Efficient use of battery and flight time

**The PIC must confirm the starting point coordinates with SAR Management before commencing search operations.**

### 7.3 Search Pattern Diagrams

#### 7.3.1 Expanding Square Search

Used when search area is relatively small and subject location known within close limits.

| Leg | Distance/Direction |
|-----|-------------------|
| 1 | Track spacing x 1, Turn 90° right |
| 2 | Track spacing x 1, Turn 90° right |
| 3 | Track spacing x 2, Turn 90° right |
| 4 | Track spacing x 2, Turn 90° right |
| 5+ | Increase by track spacing each 2 legs |

#### 7.3.2 Parallel Track Search

| Parameter | Value |
|-----------|-------|
| Track Spacing (Visual) | 50-100m based on terrain/visibility |
| Track Spacing (Thermal) | 30-50m for optimal detection |
| Altitude (Visual) | 50-80m AGL |
| Altitude (Thermal) | 80-120m AGL |

#### 7.3.3 Sector Search

Used from a fixed reference point (last known position). Divide search area into 45-degree sectors radiating from datum.

#### 7.3.4 Contour/Terrain Following Search

| Terrain Type | Recommended Approach |
|--------------|---------------------|
| Ridgelines | Fly parallel to ridge, both sides |
| Valleys | Follow valley floor, check sidewalls |
| Cliffs/Steep terrain | Fly horizontal passes at varying heights |

### 7.4 Thermal Imaging Procedures

#### 7.4.1 DJI M30T Configuration

| Setting | Recommended Value |
|---------|------------------|
| Palette | White Hot (subject detection) |
| Gain | High gain for human detection |
| Isotherm | Enable for body temp range (35-40°C) |
| Zoom | 2x digital for verification |

#### 7.4.2 DJI Matrice 4TD Configuration

| Setting | Recommended Value |
|---------|------------------|
| Thermal Resolution | Full resolution mode |
| Palette | Ironbow for scene awareness |
| Spot Meter | Enable for temp verification |
| Picture-in-Picture | Thermal + Visual for context |

### 7.5 Ground Team Coordination

| Event | Radio Call | Action Required |
|-------|------------|-----------------|
| Possible sighting | STANDBY - Possible contact | Hold position, verify with zoom |
| Confirmed sighting | CONTACT - Grid [location] | Mark GPS, notify ground team |
| Medical visible | URGENT - Medical needed | Relay to SAR Manager immediately |
| Lost subject moving | MOBILE SUBJECT | Track and guide ground teams |

### 7.6 Search Documentation

Required documentation for all search operations:
- Pre-search briefing notes
- Search area coordinates (polygon or grid reference)
- Flight track logs (auto-recorded)
- Thermal/visual imagery of contacts
- Post-search debrief notes
- Battery usage and swap times

### 7.7 Overwatch and Scene Support Operations

#### Scene Monitoring
- Maintain aerial observation of rescue site
- Track subject location and condition
- Monitor terrain and access conditions
- Provide real-time perspective to SAR Management

#### Rescue Support
- Aerial lighting during low-light operations
- Continuous eyes-on-subject during technical rescue
- Illuminate approach routes for ground teams
- Coordination with helicopter operations

> **Maintain continuous contact with SAR Manager. Report any changes in subject condition, terrain hazards, or safety concerns immediately.**

### 7.8 Time-Critical Search Operations

#### 7.8.1 Search Pattern Optimization for Sub-400' AGL

When operating under STSC-004 time-critical constraints:

| Pattern | Adaptation |
|---------|-----------|
| Contour/Terrain-Following (Preferred) | Follow natural terrain at 80-120m AGL; systematic coverage within altitude limits |
| Modified Parallel Track | Altitude capped at 400' AGL; track spacing reduced to 25-40m; more passes required |
| Expanding Square | Effective at sub-400'; no modification required for time-critical operations |

#### 7.8.2 Thermal Imaging at Sub-400' AGL

> Thermal search remains highly effective under STSC-004 altitude constraints:
> - Optimal detection altitude (80-120m AGL) falls within 400' limit
> - Lower altitudes may improve detection under tree canopy
> - Slower flight speeds improve image quality and detection probability

#### 7.8.3 Time-Critical Search Briefing

Include in briefing:
- Scenario selection rationale (STSC-004 due to time constraints)
- Maximum altitude constraint (400' AGL)
- Terrain-following requirements
- Modified search pattern parameters
- RTH altitude clears the highest terrain on the return path and stays at or below 400' AGL

---

## 8. Communications

### 8.1 Purpose

To establish the communication protocols required to ensure the safety, coordination, and regulatory compliance of Program RPAS operations. This policy ensures effective Crew Resource Management (CRM) and reliable information flow during all phases of flight.

### 8.2 Communication Equipment

| System | Requirements |
|--------|-------------|
| Primary System | High-quality, reliable two-way radios suitable for the operational range. |
| Backup System | Starlink must be available on-site, particularly for remote area operations. |
| Functionality Check | All communication devices must be tested during pre-flight. If the primary PIC-VO link fails, revert to VLOS by PIC only, or land immediately. |

### 8.3 Pre-Flight Communication

#### 8.3.1 Crew Briefing

The PIC must conduct a comprehensive pre-flight briefing with all crew members. Topics must include:

- Operational objectives and roles
- Hazards and weather conditions
- Frequencies to be used
- Emergency Communication Plan (including "Lost Link" and "Lost Comms" procedures)

#### 8.3.2 External Coordination

Ensure communication channels with ground SAR teams or manned aircraft (if present) are established prior to launch.

### 8.4 In-Flight Communication Protocols

#### 8.4.1 Core Requirements

- **Continuous Contact:** Continuous, two-way communication must be maintained between the PIC and VOs at all times
- **Sterile Cockpit:** Non-essential conversation is prohibited during critical phases of flight (takeoff, landing, and emergency procedures)
- **Standard Phraseology:** Use clear, concise language and the NATO phonetic alphabet for critical data
- **Status Updates:** VOs are authorized and encouraged to request status updates (e.g., "Battery Check," "Link Status")

#### 8.4.2 Closed-Loop Communication

To eliminate misunderstandings, crew members must use "Read-back/Hear-back" protocols. Commands and critical information must be acknowledged and repeated.

**Example:**
> VO: "Pilot, traffic. Manned aircraft North of us, heading South."
>
> PIC: "Copy. Traffic North heading South. Descending and holding."

### 8.5 Visual and Silent Procedures

- **Visual Signals:** In the event of radio failure, or for close-proximity operations, pre-agreed visual signals (hand signals) may be used
- **Silent Operations:** For sensitive missions (e.g., wildlife monitoring), non-verbal signals may be used only if safety is not compromised
- **Safety Override:** If verbal communication is required to prevent a hazard to people, property, or the aircraft, silence protocols must be immediately abandoned

### 8.6 Frequency Management

- **Compliance:** All radio operations must comply with Innovation, Science and Economic Development Canada (ISED) regulations
- **Aeronautical Radios:** When using aeronautical bands (e.g., 126.7 MHz or designated SAR frequencies), the operator must hold a Restricted Operator Certificate - Aeronautical (ROC-A)

### 8.7 Communication Documentation

- **Flight Logs:** Significant communication events (e.g., interference, emergency declarations, or deviation from the flight plan) must be recorded in the flight log
- **Incident Reporting:** Any communication failure that results in a "fly-away" or airspace violation must be reported as per the Incident and Accident Reporting policy

### 8.8 Airspace Management

#### 8.8.1 Airspace Classification

Operations within the Program boundary are predominantly in Class G airspace. Controlled airspace and Class F areas are listed in the Site Survey Master, Section 7. Overlying controlled airspace:

| Location | Airspace Class | Altitude Range |
|----------|---------------|----------------|
| Furry Creek to southern border | Class C | 6501' to 8500' MSL |
| Furry Creek to northern Squamish boundary | Class C | 8501' to 9500' MSL |
| North of Squamish to Cloudburst/Garibaldi | Class E | 700' AGL to 9500' MSL |
| North of Garibaldi Lake to Daisy Lake | Class C | 9501' to 12,500' MSL |

SFOC flights above 400' AGL are not available beneath the Class E that starts at 700' AGL: the 1500 ft vertical buffer from controlled airspace cannot be met there.

**Known Routes:** IFR routes cross over the Program area, including V321 at 11,000' (N/S) and T606 at 10,500' (NE/SW) over the southern corridor, and T618, T610 and T629 over the central and northern corridors. They are identified for crew awareness; the Program does not treat them as altitude limits. The list is in the Site Survey Master, Section 7.3.

#### 8.8.2 Air Traffic Awareness

Air traffic expected from:
- Squamish Municipal Airport
- Whistler Municipal Heliport and Green Lake
- Pemberton Regional Airport
- Local heliports
- Vancouver Harbour

**Coordination is essential for helicopter operations.**

#### 8.8.3 Communication and Coordination

- Visual Observers remain vigilant and communicate sightings in real-time
- ROC-A radio actively monitored during all operations
- ADS-B In notifications monitored for situational awareness
- Local air traffic is notified at the start of any SAR response
- Local operators are contacted when an operation above 400' AGL is planned
- Two-way communication capabilities required (cellular, radio, or the Program network); tested via signal check before ops

---

### 8.9 C3 Link Specification (OSO#06)

#### 8.9.1 Purpose

This section documents the Command, Control, and Communication (C3) link specifications for all Program RPAS to meet SAIL II OSO#06 requirements for adequate C3 link performance.

#### 8.9.2 C3 Link Components

| Component | Function | Requirement |
|-----------|----------|-------------|
| Command Link | Control inputs to aircraft | Bi-directional, low latency |
| Control Link | Flight commands and modes | Reliable, redundant |
| Telemetry Link | Aircraft status to GCS | Real-time, continuous |
| Payload Link | Camera/sensor data | High bandwidth (video) |

#### 8.9.3 Aircraft C3 Specifications

**DJI Matrice 30T**

| Parameter | Specification | Operational Limit |
|-----------|---------------|-------------------|
| Control System | O3 Enterprise | - |
| Operating Frequency | 2.4 GHz / 5.8 GHz (auto-switching) | Per ISED regulations |
| Max Transmission Range | 15 km (unobstructed) | Operational: per VLOS/BVLOS limits |
| Video Transmission | 1080p @ 30fps | Minimum for SAR ops |
| Latency | <200ms (typical 120ms) | Max acceptable: 500ms |
| Redundancy | Dual antenna, frequency hopping | Required |
| Lost Link Action | Configurable (RTH, Hover, Land) | Set to RTH |
| Signal Strength Warning | <30% signal | Initiate return |

**DJI Matrice 4TD**

| Parameter | Specification | Operational Limit |
|-----------|---------------|-------------------|
| Control System | O4 Enterprise | - |
| Operating Frequency | 2.4 GHz / 5.8 GHz (auto-switching) | Per ISED regulations |
| Max Transmission Range | 20 km (unobstructed) | Operational: per VLOS/BVLOS limits |
| Video Transmission | 1080p @ 60fps / 4K | Minimum 1080p for SAR |
| Latency | <130ms (typical) | Max acceptable: 500ms |
| Redundancy | Quad antenna, frequency hopping | Required |
| Lost Link Action | Configurable (RTH, Hover, Land) | Set to RTH |
| Signal Strength Warning | <30% signal | Initiate return |

#### 8.9.4 Link Performance Requirements

| Condition | Minimum Requirement | Action if Not Met |
|-----------|---------------------|-------------------|
| Signal strength | >30% at all times | Return to higher signal area |
| Video latency | <500ms | Reduce range, return |
| Control response | <1 second | Land immediately |
| Link quality | Stable (no dropouts >2 sec) | Return and troubleshoot |

#### 8.9.5 Terrain and Environmental Factors

| Factor | Impact on C3 Link | Mitigation |
|--------|-------------------|------------|
| Mountains/ridges | Signal blocking | Maintain line of sight to GCS |
| Dense forest | Signal attenuation | Increase altitude, reposition GCS |
| Urban areas | RF interference | Monitor signal quality, frequency hop |
| Weather (rain/snow) | Minor attenuation | Account for reduced range |
| Distance | Signal degradation | Stay within tested limits |

#### 8.9.6 Lost Link Procedures

| Condition | Aircraft Response | Crew Action |
|-----------|-------------------|-------------|
| Signal loss <10 sec | Hover in place | Attempt to regain signal |
| Signal loss 10-30 sec | Begin RTH | Move to recovery position |
| Signal loss >30 sec | Continue RTH | Prepare for autonomous landing |
| Battery critical during RTH | Auto-land | Monitor via backup means |

#### 8.9.7 C3 Link Verification

**Pre-Flight Check:**
- [ ] Signal strength >80% at GCS location
- [ ] Video feed clear and stable
- [ ] Control inputs responsive
- [ ] RTH altitude and location set
- [ ] Lost link actions configured

**In-Flight Monitoring:**
- Monitor signal strength continuously
- Note any signal degradation areas
- Record link issues in flight log

---

---

## 9. Environmental Operations

### 9.1 Purpose and Scope

This section establishes procedures for environmental considerations during RPAS operations, including wildlife protection, noise mitigation, and sensitive area protocols. These procedures ensure compliance with environmental regulations and minimize ecological impact.

### 9.2 Wildlife Mitigation Procedures

#### 9.2.1 Pre-Flight Wildlife Assessment

Before each flight, conduct a wildlife assessment:

- Survey launch area for nesting birds, dens, or wildlife trails
- Check seasonal wildlife activity calendars
- Consult BC Wildlife Branch notices for sensitive areas
- Identify migratory bird routes in the area
- Note any endangered species habitats nearby

#### 9.2.2 Wildlife Encounter Protocols

| Wildlife Type | Min. Distance | Action if Encountered |
|---------------|---------------|----------------------|
| Nesting birds | 100m horizontal | Immediately alter course, increase altitude |
| Eagles/Raptors | 200m minimum | Descend and move away, do not chase |
| Bears/Ungulates | 150m horizontal | Maintain altitude, avoid hovering |
| Marine mammals | 100m horizontal | Do not approach, observe from distance |
| Bird flocks | 150m minimum | Reduce speed, alter course |
| Unknown species | 100m default | Maintain distance, document and report |

#### 9.2.3 Seasonal Restrictions

| Season | Restriction | Affected Areas |
|--------|------------|----------------|
| March-July | Bird nesting season - extra caution | Forests, cliffs, wetlands |
| Sept-Nov | Salmon spawning - avoid waterways | Rivers and streams |
| May-June | Bear denning emergence | Alpine meadows |
| Year-round | Eagle nesting territories | Known nesting sites |

### 9.3 Noise Mitigation Procedures

#### 9.3.1 Aircraft Noise Characteristics

| Aircraft | Noise Level | Audible Range |
|----------|-------------|---------------|
| DJI M30T | ~75 dB at 1m | 200-400m depending on conditions |
| DJI Matrice 4TD | ~72 dB at 1m | 150-350m depending on conditions |

#### 9.3.2 Noise Reduction Techniques

To minimize noise impact:

- Maintain maximum practical altitude when over noise-sensitive areas
- Avoid prolonged hovering over residential or wildlife areas
- Use smooth, gradual maneuvers (reduces motor noise spikes)
- Plan routes to avoid repeated overflights of same area
- Schedule operations during less sensitive times when possible
- Brief team on quiet launch/recovery procedures

#### 9.3.3 Noise-Sensitive Area Procedures

| Area Type | Required Procedure |
|-----------|-------------------|
| Residential areas | Maintain 120m AGL minimum, avoid hovering |
| Schools/Hospitals | Maintain 150m AGL, transit quickly |
| Parks/Rec areas | Notify park management if possible |
| Wildlife reserves | Maximum altitude, direct transit only |

### 9.4 Sensitive Area Operations

#### 9.4.1 Protected Area Categories

The following areas require special operational consideration:

- Provincial Parks (BC Parks permit may be required)
- Wildlife Management Areas
- Ecological Reserves
- First Nations cultural sites
- Conservation lands
- Marine protected areas

#### 9.4.2 Permit and Notification Requirements

| Area | Requirement | Lead Time |
|------|-------------|-----------|
| Provincial Parks | BC Parks permit or SAR exemption | 24-48 hours |
| Wildlife Areas | BC Wildlife notification | 24 hours |
| First Nations lands | Band council notification | As practical |
| Private property | Landowner permission | Prior to operation |

### 9.5 Environmental Incident Reporting

Report the following environmental incidents:

- Any wildlife strike or near-miss
- Wildlife disturbance (animals fleeing, nesting disruption)
- Complaints from public regarding noise
- Operations in unauthorized sensitive areas
- Any environmental damage from operations

**Reporting Procedure:**

1. Complete Environmental Incident Form within 24 hours
2. Notify Operations Manager
3. Document with photos/video if available
4. Report to relevant authority if required (BC Wildlife, Parks)
5. Review and implement corrective actions

---

## 10. Weather Minimums

### 10.1 Purpose

To establish the minimum meteorological conditions required for safe RPAS operations. This policy ensures compliance with Canadian Aviation Regulations (CARs) Part IX (specifically 901.34 and 901.35) and defines the environmental limits for the Program equipment.

### 10.2 General Operational Limits

Operations must strictly adhere to the most restrictive of the following limits:

- **Manufacturer Limitations:** As specified in the RPAS Flight Manual (e.g., max wind resistance, operating temperature, ingress protection rating)
- **Regulatory Minimums:** As defined in CARs Part IX or the applicable SFOC
- **ATC Restrictions:** Any additional weather minimums imposed by Air Traffic Control when operating in Controlled Airspace

### 10.3 Visibility and Cloud Clearance

| Operation Type | Minimum Visibility | Cloud Distance |
|----------------|-------------------|----------------|
| Standard VLOS | Sufficient to maintain visual contact with the RPAS at all times (approx. 2 SM) | Clear of Cloud/Fog |
| EVLOS (Daisy-chained) | Sufficient for the VO to maintain visual contact within their sector | Clear of Cloud/Fog |
| BVLOS / Level 1 Complex | 3 Statute Miles (4.8 km) Ground Visibility (CAR 901.34(3)) | Clear of Cloud |

### 10.4 Predominant Weather by Season

| Season | Temperature | Precipitation | Winds | Key Considerations |
|--------|-------------|---------------|-------|-------------------|
| Winter | 0°C to 7°C (low) -10°C to 0°C (high) | Heavy rain (low) Frequent snow (high) | 4-6 m/s (low) >10 m/s (high) | Strong gusts during storms; snow accumulation at elevation |
| Spring | 5°C to 15°C (low) -5°C to 5°C (high) | Rain decreasing by May Mix rain/snow (high) | 3-5 m/s (low) 5-8 m/s (high) | Variable winds; snow lingering at higher regions |
| Summer | 14°C to 25°C (low) 5°C to 15°C (high) | Dry, minimal rain Afternoon thunderstorms | 3-5 m/s (low) 4-7 m/s (high) | Best flying conditions; afternoon thermals possible |
| Fall | 10°C to 0°C (low) -5°C to 5°C (high) | Increasing rain Frequent snow Oct-Nov | 3-5 m/s (low) 6-10 m/s (high) | Rapid cooling; strong winds in exposed areas |

### 10.5 Icing Protocol - CAR 901.35

> **ZERO TOLERANCE: Flight into known or forecast icing conditions is prohibited.**

#### 10.5.1 Critical Surfaces

No pilot shall take off if frost, ice, or snow is adhering to the wings, propellers, or optical sensors.

#### 10.5.2 Cold Weather Assessment

When operating in temperatures near or below 0°C (32°F):

- **Pre-Flight:** Inspect propellers and airframe for ice accumulation while on the launch pad
- **In-Flight:** Monitor video feed and telemetry for signs of icing (e.g., increased motor current, vibration, loss of lift)
- **Abort:** If icing is suspected, land immediately

### 10.6 Cold Weather Operations (Sub-Zero)

To mitigate battery failure and plastic brittleness in cold environments:

- **Battery Pre-Heating:** Batteries must be kept warm (>15°C) prior to insertion. Use battery heaters or keep them in a heated vehicle/vest
- **Warm-Up Hover:** A low-altitude hover (approx. 1 min) must be conducted after takeoff to allow battery internal temperatures to stabilize
- **Flight Time De-Rating:** Pilots must plan for a 20-30% reduction in maximum flight time in temperatures below 0°C

### 10.7 Assessment and Monitoring

- **Pre-Flight Sources:** Pilots must utilize reliable aviation weather sources (e.g., Environment Canada Aviation Weather, NAV CANADA flight planning, or Windy.com with aviation overlays)
- **On-Site Monitoring:** For extended operations, on-site real-time monitoring (e.g., anemometer) is required
- **Decision Authority:** The Pilot in Command (PIC) has the final authority to cancel or suspend operations due to weather, regardless of mission urgency

---

### 10.8 Adverse Conditions Test Protocol (OSO#23 and OSO#24)

#### 10.8.1 Purpose

This section establishes the testing protocol to verify aircraft and crew capability to operate in adverse conditions as required by SAIL II OSO#23/#24. The protocol ensures that procedures for handling deteriorating conditions are validated through controlled testing.

#### 10.8.2 Adverse Conditions Categories

| Category | Conditions | Aircraft Impact |
|----------|------------|-----------------|
| **Wind** | Sustained >8 m/s, Gusts >12 m/s | Control degradation, position hold affected |
| **Temperature** | <0°C or >35°C | Battery performance, electronics |
| **Precipitation** | Light rain, Snow | Sensor obstruction, ingress |
| **Visibility** | Reduced (haze, smoke) | Visual tracking, sensor range |
| **Combined** | Multiple factors | Cumulative degradation |

#### 10.8.3 Test Protocol - Wind Conditions

| Test | Condition | Aircraft Response | Pass Criteria |
|------|-----------|-------------------|---------------|
| W-01 | Sustained 8 m/s | Position hold | Maintains position ±5m |
| W-02 | Sustained 10 m/s | RTH execution | Successful return |
| W-03 | Gust 12 m/s | Emergency land | Controlled descent |
| W-04 | Cross-wind hover | Stability | Level attitude maintained |

**Test Procedure:**
1. Monitor wind speed with calibrated anemometer
2. Conduct test at safe altitude (>30m AGL)
3. Verify position hold accuracy via GPS telemetry
4. Document aircraft behavior and any anomalies
5. Test RTH function under wind load

#### 10.8.4 Test Protocol - Cold Weather Conditions

| Test | Condition | Aircraft Response | Pass Criteria |
|------|-----------|-------------------|---------------|
| C-01 | 0°C ambient | Normal operations | All functions nominal |
| C-02 | Battery pre-heated | Launch and climb | Normal power output |
| C-03 | Extended hover (5 min) | Battery monitoring | Voltage stable |
| C-04 | -10°C ambient | Cold-start procedure | Successful startup |

**Test Procedure:**
1. Pre-heat batteries per SOP
2. Conduct warm-up hover (1 min)
3. Monitor battery temperature and voltage
4. Document flight time vs. standard conditions
5. Inspect for ice accumulation post-flight

#### 10.8.5 Test Protocol - Reduced Visibility

| Test | Condition | Aircraft Response | Pass Criteria |
|------|-----------|-------------------|---------------|
| V-01 | Dawn/Dusk | Visual tracking | Strobes visible at 500m |
| V-02 | Light haze | Position awareness | GPS/telemetry reliable |
| V-03 | Sensor performance | Camera/thermal | Adequate image quality |

**Test Procedure:**
1. Establish baseline visibility with reference target
2. Confirm anti-collision lighting visible
3. Verify sensor performance at expected range
4. Document any degradation

#### 10.8.6 Test Protocol - System Degradation

| Test | Simulated Condition | Expected Response | Pass Criteria |
|------|---------------------|-------------------|---------------|
| D-01 | Signal degradation | RTH warning | Automatic alert at 30% |
| D-02 | GPS degradation | ATTI mode entry | Controlled flight maintained |
| D-03 | Battery critical | Forced landing | Safe descent executed |

**Test Procedure:**
1. Fly to edge of signal range
2. Monitor telemetry warnings
3. Verify automatic safety responses
4. Document system behavior

#### 10.8.7 Test Documentation

| Element | Requirement |
|---------|-------------|
| Test date and location | Recorded |
| Aircraft serial number | Recorded |
| Ambient conditions | Measured and recorded |
| Test pilot | Named and signed |
| Results | Pass/Fail with notes |
| Anomalies | Detailed description |

#### 10.8.8 Annual Verification Schedule

| Test Category | Frequency | Season |
|---------------|-----------|--------|
| Wind tolerance | Annual | Fall (Oct-Nov) |
| Cold weather | Annual | Winter (Dec-Jan) |
| Visibility/lighting | Annual | Winter (Dec) |
| System degradation | Annual | Any season |

#### 10.8.9 Test Records Retention

All adverse conditions test records shall be retained for 5 years and made available for third-party audit review per Section 7.9.

---

---

## 11. Advanced Procedures

### 11.1 Purpose

To establish a standardized, sequential workflow for Complex and Extended Range Program RPAS operations. This policy ensures consistency in flight execution, reduces human error during high-stress missions, and ensures compliance with Canadian Aviation Regulations (CARs) 901.23 and the specific requirements for Level 1 Complex (Low-Risk BVLOS) and EVLOS.

### 11.2 Scope

This section applies to operations exceeding standard Visual Line of Sight (VLOS) limits, specifically:

- **EVLOS (Extended Visual Line of Sight):** Operations utilizing multiple Visual Observers to extend range
- **Level 1 Complex:** Low-Risk BVLOS operations conducted in sparse environments (<25 people/km²)
- **Sheltered Operations:** Operations conducted within 30m of non-participating persons/buildings using an obstacle as a shield

### 11.3 Core Priorities

In the execution of these procedures, decision-making shall be prioritized in the following strict order:

| Priority | Area | Description |
|----------|------|-------------|
| 1 | Safety of Persons | The safety of the public, the ground search team, and the flight crew is absolute |
| 2 | Safety of Airspace | Preventing conflict with manned aircraft (SAR helicopters, general aviation) |
| 3 | Preservation of Equipment | Safeguarding the RPAS assets to ensure future availability |
| 4 | Mission Success | Completing the search objective |

> **Mission urgency never justifies skipping checklist items or violating safety minimums.**

### 11.4 EVLOS Procedures (Daisy-Chaining)

Used to search riverbeds or long trails where one pilot cannot see the entire area.

#### 11.4.1 EVLOS Pre-Flight Setup

- **Crew Certs:** Confirm all Visual Observers are trained under the Program training program. For EVLOS only, confirm each VO also holds a pilot certificate (CAR 901.75)
- **Sector Planning:** Divide the flight path into Sectors (e.g., Sector A = Pilot, Sector B = VO 1)
- **Visual Overlap:** Sector A and Sector B must overlap to ensure continuous sight during handover
- **Comms Check:** Verify reliable 2-way radio communication between Pilot and all VOs (Latency/Dropout = NO GO)

#### 11.4.2 The Visual Handover Protocol

> **Pilot:** "Approaching Sector B. VO 1, do you have visual tally?"
>
> **VO 1:** "Visual Tally. I have the aircraft."
>
> **Pilot:** "You have the airspace watch. Entering Sector B."
>
> **VO 1:** "I have the watch. Area clear."

#### 11.4.3 EVLOS Emergency Logic

- **Lost Comms:** If radio contact with a remote VO is lost, the Pilot must immediately return the aircraft to their own visual sector or land
- **Lost Visual:** If the VO loses sight during their watch, call "VISUAL LOST." Pilot immediately climbs and halts (Hover) until visual is regained or RTH is triggered

### 11.5 Level 1 Complex Procedures (Low-Risk BVLOS)

Conducted under the Organization's RPOC by Level 1 Complex certified pilots (CARs Division VI); no SFOC is required within Division VI limits. Advanced pilots may not conduct BVLOS, including under the SFOC (Section 5.5).

#### 11.5.1 Level 1 Pre-Flight Validation

- **Population Check:** Confirm via Site Survey that the area is sparsely populated (more than 5, up to 25 people/km²) or the route remains at least 1 km from any populated area (CAR 901.87)
- **Visibility Check:** Confirm Ground Visibility is at least 3 Statute Miles and operation remains clear of cloud (CAR 901.34(3))
- **Airspace:** Confirm uncontrolled airspace (BVLOS in controlled airspace requires an SFOC)
- **Aerodrome Standoff:** Confirm at least 5 NM from any aerodrome listed in the CFS or Water Aerodrome Supplement (CAR 901.47(3))
- **Anti-Collision Lights:** Confirm installed and ON (white, 40-100 flashes/min, visible 1 mile, CAR 901.38.1)
- **PIC Designation:** Confirm a Pilot-in-Command is designated for the operation (CAR 901.222)
- **Detect & Avoid:** Visual observer DAA per Standard 923; confirm ADS-B In (e.g., DJI AirSense) is active and audio is audible

#### 11.5.2 BVLOS Launch Flow

- **RTH Setting:** Set Return-to-Home altitude to clear the terrain on the return path while keeping the aircraft at or below 400' AGL. If the terrain makes both impossible, the leg is not flown BVLOS (Section 5.1)
- **Loss of Link Logic:** Set to Return to Home (Not Hover)
- **Monitoring:** Pilot focus shifts primarily to Telemetry & Map for navigation. Pilot must scan battery levels every 60 seconds

#### 11.5.3 BVLOS Approach and Avoidance

- **Manned Aircraft Detected (ADS-B or Audio):** Immediate descent to <200ft AGL. Manned aircraft (even SAR helis) rarely fly below 200ft AGL in transit
- **Uncertainty:** If Pilot loses orientation or confidence in the map feed, execute Immediate RTH

### 11.6 Sheltered Operations Procedures

Used to fly close to cliffs, buildings, or trees to scan for subjects.

#### 11.6.1 "The Shield" Assessment

You may fly closer than 30m to a non-participating person/building IF an obstacle stands between the drone and the person.

1. Identify the Shield (e.g., tree line, building wall, cliff face)
2. Ensure the drone remains within the Shadow of the shield (Height of drone < Height of Shield)

#### 11.6.2 Sheltered Execution

- **Speed:** Reduce speed to <5 m/s (Cine Mode)
- **Sensors:** Keep Obstacle Avoidance ON (unless flying through tight foliage, then OFF with extreme caution)
- **Position:** Never fly over the person/building being shielded. Stay on the "safe" side of the obstacle

---

## 12. General Flight Procedures

### 12.1 Purpose

To establish a standardized, sequential workflow for all Program RPAS operations. This section ensures consistency in flight execution, reduces human error during high-stress missions, and ensures compliance with Canadian Aviation Regulations (CARs) 901.23 (Procedures for Normal Operations).

### 12.2 Scope

This section applies to every flight operation conducted by the Program, including:
- **Operational Flights:** Active search and rescue tasks
- **Training Flights:** Proficiency checks and practice scenarios
- **Maintenance Flights:** Functional tests and system validations

It is binding on all flight crew members (Pilot in Command, Visual Observer, and Payload Operator) regardless of the RPAS make/model being utilized.

> **Note:** Mission urgency never justifies skipping checklist items or violating safety minimums.

### 12.3 Pre-Deployment & Kit Preparation

Before leaving for any operation, complete the following:

| Step | Action | Verification |
|------|--------|--------------|
| 1 | **Inventory Check:** Verify all necessary aircraft, batteries, tablets, and backup equipment are accounted for | [ ] Complete |
| 2 | **Airworthiness:** Confirm equipment meets "Pre-Operation" maintenance requirements (no visible damage, no open defects) | [ ] Complete |
| 3 | **Battery Status:** Ensure all flight batteries and controller batteries are fully charged (>90%) and properly stored | [ ] Complete |
| 4 | **Software Currency:** Verify flight control app, firmware, and navigation databases are current | [ ] Complete |
| 5 | **Documentation:** Pack all required documents - Certificates, any applicable SFOC copy, Emergency Procedures card, Site Survey forms | [ ] Complete |
| 6 | **Support Equipment:** Verify landing pad, pylons, signage, anemometer, and fire extinguisher are packed | [ ] Complete |

### 12.4 On-Site: Team Briefing & Rapid VO Training

Upon arrival at the operational site, conduct the following briefing:

#### 12.4.1 Team Briefing Agenda

| Topic | Content |
|-------|---------|
| **Objectives** | Discuss operational goals, search areas, and expected outcomes |
| **Roles** | Assign Pilot in Command (PIC) and Visual Observer (VO) |
| **Safety** | Review emergency escape routes, nearest medical facility, and "Lost Link" procedures |
| **Airspace** | Confirm airspace classification, NOTAMs, and any active restrictions |
| **Weather** | Current conditions, forecast, and decision criteria |
| **Communications** | Confirm radio channels, callsigns, and backup communication methods |

#### 12.4.2 Rapid VO Training (Mandatory for All VOs)

Before any flight, ensure every Visual Observer has been briefed on:

| Item | Content | VO Confirms |
|------|---------|-------------|
| **Core Duties** | Airspace watch is PRIMARY. Maintain sterile cockpit. Monitor PIC battery calls. | [ ] Understood |
| **Site Risks** | Review site-specific risks identified in Rapid Site Survey and control measures in place | [ ] Understood |
| **Urgent Risks** | Manned aircraft conflict triggers IMMEDIATE "TRAFFIC" call. Emergency Descend Protocol execution. | [ ] Understood |
| **Hand Signals** | Review backup visual signals: Thumbs Up (clear), Wave Off (land), Point (traffic direction) | [ ] Understood |
| **Confirmation** | VO verbally confirms comfort with responsibilities | [ ] Confirmed |

### 12.5 On-Site: Site Setup & Rapid Site Survey

#### 12.5.1 Physical Site Setup

| Step | Action |
|------|--------|
| 1 | **Area Inspection:** Walk the Takeoff/Landing Zone (TO/ALZ). Identify trip hazards, wires, overhead obstacles, or debris |
| 2 | **Perimeter:** Establish a safety perimeter using cones/tape around the launch site (minimum 5m radius) |
| 3 | **Signage:** Deploy "DRONE OPERATIONS IN PROGRESS" signage if in public area |
| 4 | **Wind Assessment:** Deploy anemometer or assess wind using visual indicators |
| 5 | **Landing Pad:** Position landing pad on level ground, oriented into wind if possible |

#### 12.5.2 Rapid Site Survey Completion

Complete the Rapid Site Survey checklist (Section 6.7) addressing:

| Category | Items to Verify |
|----------|-----------------|
| **Flight Plan** | Review and discuss flight plan considering site realities and objectives |
| **Terrain** | Discuss terrain profile of flight path/surrounding area, concerns, and mitigation measures |
| **Air Risks** | Discuss known/potential air risks and controls (airspace management, traffic expectation) |
| **Ground Risks** | Discuss known/potential ground risks and controls (controlled ground area, bystanders) |
| **Weather** | Observe current weather and changing conditions. Adjust flight plans if necessary |
| **Scenario Selection** | Determine STSC-003 vs STSC-004 based on notification timeline availability |

### 12.6 RPAS Assembly & Setup

#### 12.6.1 Aircraft Preparation Sequence

| Step | Action | Verification |
|------|--------|--------------|
| 1 | **Unpack:** Remove RPAS from case, place on landing pad | [ ] |
| 2 | **Assembly:** Unfold arms. Ensure locking mechanisms are ENGAGED and SECURE (audible click) | [ ] |
| 3 | **Propellers:** Verify all propellers are secure, undamaged, and correctly installed (check rotation direction) | [ ] |
| 4 | **Payload:** Remove gimbal guard/cover. Verify camera/payload is secure and lens is unobstructed | [ ] |
| 5 | **Battery Inspection:** Inspect battery for swelling, damage, or corrosion. Do NOT use damaged batteries | [ ] |
| 6 | **Battery Install:** Insert fully charged battery until audible "click" confirms engagement | [ ] |
| 7 | **SD Card:** Verify SD card is installed and has sufficient space | [ ] |

#### 12.6.2 Ground Control Station Setup

| Step | Action | Verification |
|------|--------|--------------|
| 1 | **Power On Tablet/GCS:** Power on the ground control station FIRST | [ ] |
| 2 | **App Launch:** Launch flight control application (DJI Pilot 2 or FlightHub) | [ ] |
| 3 | **Pilot Credentials:** Confirm pilot credentials are logged in | [ ] |
| 4 | **AirData Sync:** Confirm AirData is synced with ground control software | [ ] |
| 5 | **Controller Battery:** Verify controller battery is >50% | [ ] |
| 6 | **Antenna Position:** Position controller antennas for optimal signal (pointed toward flight area) | [ ] |

### 12.7 System Power-Up & Pre-Flight

#### 12.7.1 Power-Up Sequence

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | **GCS Ready:** Ensure Ground Control Station is powered and app is running | App displaying "Ready to Connect" |
| 2 | **Energize Aircraft:** Announce loudly: **"RPAS ON!"** and power on aircraft | Startup chime, lights illuminate |
| 3 | **Link Check:** Confirm stable connection between GCS and aircraft | "Connected" status, HD video feed |
| 4 | **GPS Lock:** Wait for sufficient GPS satellites (minimum 10 recommended) | GPS icon green, coordinates displayed |
| 5 | **Compass Status:** Verify compass is calibrated. Calibrate if prompted or if moved >50km | No compass warnings |
| 6 | **Home Point:** Verify Home Point is set correctly at launch location | Home point icon at launch position |
| 7 | **Gimbal Check:** Test gimbal movement - tilt up/down, pan left/right | Smooth movement, no obstructions |
| 8 | **Camera Settings:** Verify camera settings (exposure, focus, recording mode) | Settings as required for mission |

### 12.8 Pre-Flight Checklists

#### 12.8.1 Standard Pre-Flight Checklist

The VO reads the **Callout**, the PIC performs the check and states the **Response**.

| # | VO Callout | PIC Response | Notes |
|---|------------|--------------|-------|
| 1 | "Wind and Weather" | "[Speed] m/s, **Within Limits**" | Verify against aircraft limits |
| 2 | "Air Vehicle Batteries" | "**[N]%**" | Must be >90% for operational flight |
| 3 | "Ground Control Batteries" | "**[N]%**" | Must be >50% |
| 4 | "Ground Control Application" | "**Ready**, **[N] Satellites**" | Minimum 10 satellites |
| 5 | "Payload Check" | *Test gimbal movement* "**Working**" | Full range of motion |
| 6 | "Failsafe Settings" | "RTH at **[N] meters**" | Must clear terrain on the return path; at or below 400' AGL on BVLOS |
| 7 | "SD Card Check" | *Check space/recording* "**Recording**" | Verify recording active |
| 8 | "Area and Airspace" | *Conduct visual scan* "**Clear**" | 360° scan for traffic |
| 9 | "Cleared for Takeoff" | "**CLEAR**" | Final confirmation |

#### 12.8.2 Abbreviated Pre-Flight Checklist (Rapid Launch)

Use **ONLY** for urgent re-deployments (e.g., hot battery swaps) where site conditions have NOT changed.

| # | VO Callout | PIC Response |
|---|------------|--------------|
| 1 | "Air Vehicle Batteries" | "**[N]%**" |
| 2 | "Ground Control Batteries" | "**[N]%**" |
| 3 | "Area and Airspace" | *Conduct visual scan* "**Clear**" |
| 4 | "Cleared for Takeoff" | "**CLEAR**" |

### 12.9 Launch Flow

#### 12.9.1 Launch Sequence

| Step | Action | Announcement |
|------|--------|--------------|
| 1 | **Arm Motors:** Initiate motor start command | "ARMING" |
| 2 | **Takeoff:** Execute takeoff to 2-3 meters AGL | "TAKING OFF" |
| 3 | **Hover Check:** Verify stable hover - no drift, no oscillation | "HOVER STABLE" |
| 4 | **Control Response:** Test pitch forward/back, roll left/right, yaw left/right | "CONTROLS RESPONSIVE" |
| 5 | **Telemetry Verify:** Confirm battery voltage is stable under load | "TELEMETRY NORMAL" |
| 6 | **Proceed:** Begin transition to mission | "PROCEEDING TO MISSION" |

#### 12.9.2 Post-Launch Systems Check (MANDATORY)

> **Immediately following launch on EVERY flight, the PIC shall conduct an Attitude and Movements Check at a safe hover altitude (3-5 meters AGL) before proceeding:**

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| Stable Hover | Hands-off hover for 5 seconds | No drift, no oscillation |
| Pitch Response | Push forward, pull back | Smooth, proportional response |
| Roll Response | Push left, push right | Smooth, proportional response |
| Yaw Response | Rotate left, rotate right | Smooth, proportional response |
| Altitude Hold | Release throttle | Maintains altitude ±1m |
| Camera/Gimbal | Tilt up/down via wheel | Smooth movement |
| Telemetry | Check GCS display | All values normal, GPS lock maintained |

> **CRITICAL: If ANY abnormality is detected, LAND IMMEDIATELY and troubleshoot before continuing.**

### 12.10 In-Flight Operations

#### 12.10.1 PIC Continuous Duties

| Duty | Frequency | Method |
|------|-----------|--------|
| Battery Monitoring | Every 60 seconds | Verbal callout: "Battery [N]%" |
| Link Quality | Continuous | Monitor signal bars on GCS |
| GPS Status | Continuous | Verify satellite count remains >8 |
| Telemetry Scan | Every 2 minutes | Check altitude, distance, speed |
| Airspace Scan | Continuous | Visual and ADS-B monitoring |
| Weather Awareness | Continuous | Monitor for changing conditions |

#### 12.10.2 VO Continuous Duties

| Duty | Method |
|------|--------|
| Visual Line of Sight | Maintain VLOS on aircraft at all times (where required) |
| Airspace Scan | Systematic 360° scanning using Block Method |
| Traffic Detection | Listen for engine/rotor noise; watch for movement |
| Communication | Maintain open radio link with PIC |
| Traffic Calls | Immediate callout: "TRAFFIC - [direction], [type], [heading]" |
| Status Requests | Authorized to request: "Battery Check", "Link Status" |

#### 12.10.3 Crew Communication Standards

| Type | Format | Example |
|------|--------|---------|
| Position Update | "Aircraft at [location/altitude]" | "Aircraft at north boundary, 80 meters" |
| Battery Update | "Battery [N]%" | "Battery 65%" |
| Traffic Alert | "TRAFFIC - [direction]" | "TRAFFIC - Northwest, helicopter, southbound" |
| Hazard Alert | "HAZARD - [description]" | "HAZARD - Wind increasing from west" |
| Emergency | "[Emergency Type]!" | "FLY-AWAY! FLY-AWAY!" |

### 12.11 Approach & Landing Flow

#### 12.11.1 Return & Landing Sequence

| Step | Action | Announcement |
|------|--------|--------------|
| 1 | **Battery Assessment:** Verify sufficient battery for return (minimum 30%) | "BATTERY SUFFICIENT FOR RETURN" |
| 2 | **Landing Zone Check:** Confirm landing zone is clear of obstructions and personnel | "LANDING ZONE CLEAR" |
| 3 | **Approach:** Begin return to launch point | "INBOUND FOR LANDING" |
| 4 | **Position:** Arrive over landing pad at 5-10m AGL | "OVER LANDING ZONE" |
| 5 | **Descent:** Descend slowly and vertically | "DESCENDING" |
| 6 | **Touchdown:** Touch down on landing pad | "TOUCHDOWN" |
| 7 | **Disarm:** Disarm motors | "MOTORS OFF" |
| 8 | **Secure:** Announce aircraft safe | "RPAS SAFE" |
| 9 | **Power Down:** Power off aircraft FIRST, then GCS | "POWERING DOWN" |

### 12.12 Battery Swap (Hot/Cold Turnaround)

For rapid re-deployment with a fresh battery:

| Step | Role | Action |
|------|------|--------|
| 1 | PIC | Confirm aircraft is disarmed and motors are stopped |
| 2 | VO | Approach disarmed RPAS on the landing pad |
| 3 | VO | Perform rapid visual inspection of props/arms for damage |
| 4 | VO | Remove depleted battery, place in cooling area |
| 5 | VO | Install fresh battery (>90% charge), confirm click |
| 6 | VO | Move to safe observation distance |
| 7 | VO | Announce: "READY FOR PRE-FLIGHT" |
| 8 | PIC | Return to Section 12.7 (Power-Up) or Section 12.8.2 (Abbreviated Checklist) |

**Battery Handling:**
- Mark depleted batteries immediately (use colored bands or labels)
- Do not stack hot batteries
- Allow batteries to cool before recharging
- Never swap batteries with motors running

### 12.13 Recovery & Post-Flight

#### 12.13.1 Post-Flight Inspection

| Inspection Item | Method | Action if Issue Found |
|-----------------|--------|----------------------|
| Propellers | Visual and tactile - check for cracks, chips, looseness | Replace immediately |
| Arms/Frame | Visual - check for stress cracks, loose screws | Tag LOCKOUT if structural |
| Motors | Listen/feel - check for heat, grinding, unusual noise | Tag LOCKOUT |
| Gimbal/Camera | Visual - check for damage, loose mounting | Tag LOCKOUT if damaged |
| Battery | Visual - check for swelling, heat, damage | Dispose safely if damaged |
| Landing Gear | Visual - check for cracks, proper attachment | Repair before next flight |

#### 12.13.2 Equipment Teardown

| Step | Action |
|------|--------|
| 1 | Remove battery, store in fire-safe bag |
| 2 | Remove propellers (if required for transport) |
| 3 | Install gimbal guard/cover |
| 4 | Fold arms, verify locks engaged |
| 5 | Place RPAS in protective case |
| 6 | Verify SD cards are secured or removed for data transfer |

#### 12.13.3 Site Cleanup

| Step | Action |
|------|--------|
| 1 | Remove all cones, tape, and signage |
| 2 | Collect all equipment, cables, and accessories |
| 3 | Conduct sweep for any dropped items |
| 4 | Leave site in original condition |

### 12.14 Debrief & Data Management

#### 12.14.1 Team Debrief

Conduct a brief team debrief before departing the site:

| Topic | Discussion Points |
|-------|-------------------|
| Objectives | Did we meet mission objectives? |
| Safety | Any safety issues, near-misses, or concerns? |
| Equipment | Any equipment issues or damage observed? |
| Procedures | Any procedural improvements identified? |
| Lessons | What can we do better next time? |

#### 12.14.2 Data Management

| Task | Method | Timeline |
|------|--------|----------|
| Flight Log Sync | Upload flight logs to AirData | Same day |
| Flight Record | Record the name of every crew member and the time of each flight against the aircraft (CAR 901.223). For SFOC flights, also record the maximum altitude flown | Same day |
| Imagery Transfer | Offload photos/video to mission folder | Same day |
| Incident Documentation | Complete incident report if applicable | Within 24 hours |
| Equipment Status | Update equipment status in maintenance log | Same day |

#### 12.14.3 Equipment Status Marking

| Status | Marking | Meaning |
|--------|---------|---------|
| **CLEAR** | Green tag/label | Ready for operations |
| **CAUTION** | Yellow tag/label | Minor issue, usable with awareness |
| **LOCKOUT** | Red tag + "DO NOT FLY" | Grounded until repaired and tested |

---

## 13. Payload Delivery Operations

> **STATUS: PROVISIONAL.** This capability is documented but not yet authorized for operational use. Before any payload delivery operation is conducted, the Chief Pilot must confirm that a current Standard 922 declaration exists for the aircraft model and the intended operation (13.4), and the validation program of the implementation plan must be complete. Until both are satisfied, this Section is reference material only.

### 13.1 Purpose and Scope

Payload delivery is the carriage and release of equipment or supplies to a subject or team by RPAS. Typical Program applications are resupply to a stranded but stable subject (shelter, warmth, water, food, radio, medical kit), equipment ferry to a technical rescue site, and repeat delivery runs where helicopter support is unavailable or grounded by weather or darkness.

This Section applies to any delivery conducted with a **medium remotely piloted aircraft**, defined by CAR 900.01 as an aircraft with an operating weight of more than 25 kg and not more than 150 kg. Delivery using a small RPA (250 g to 25 kg) with a manufacturer-declared release mechanism is conducted under the general provisions of Sections 5 and 7 and does not require this Section, though 13.6 to 13.9 remain sound practice.

### 13.2 Operating Weight and the 150 kg Ceiling

**Operating weight** is the weight of the aircraft at any point during the flight, **including any payload and any safety equipment** carried or connected (CAR 900.01). Class is therefore determined by the loaded aircraft, not the empty aircraft.

> **Program rule: operations are planned and flown so that operating weight never exceeds 150 kg.** An aircraft configured or loaded above 150 kg falls outside CARs Part IX Subpart 1 entirely, requires a Special Flight Operations Certificate under CAR 903.01(a), and is not authorized by this documentation.

Reference types:

| Aircraft | Empty weight | Maximum takeoff weight | Class |
|----------|--------------|------------------------|-------|
| DJI FlyCart 30 | Approximately 65 kg with two batteries | 95 kg | Medium RPA |
| DJI FlyCart 100 | 55.2 kg with lifting system; 60.2 kg with winch, excluding batteries | 149.9 kg configuration. A 170 kg performance specification exists and **must not be used**, as it exceeds the Part IX ceiling | Medium RPA at or below 150 kg |

Payload capacity is reduced by altitude and temperature. Load planning uses the manufacturer's derating tables for the conditions on the day, not the sea-level maximum.

### 13.3 Operating Authority

The Core Operating Rule applies unchanged: fly within the parameters your pilot certificate allows, or under a valid SFOC held by your Organization.

| Operation | Division | Authority | Pilot certificate | Reference |
|-----------|----------|-----------|-------------------|-----------|
| VLOS, uncontrolled airspace, 500 ft or more from uninvolved persons | V | Pilot certificate, plus declaration per 13.4 | Advanced or Level 1 Complex | CAR 901.62(d) |
| VLOS, uncontrolled airspace, less than 500 ft but at least 100 ft from uninvolved persons | V | Pilot certificate, plus declaration per 13.4 | Advanced or Level 1 Complex | CAR 901.62(e) |
| VLOS, less than 100 ft from uninvolved persons | V | Pilot certificate, plus declaration per 13.4 | Advanced or Level 1 Complex | CAR 901.62(f) |
| VLOS in controlled airspace | V | Pilot certificate, plus ATS authorization and declaration | Advanced or Level 1 Complex | CAR 901.62(g), 901.71 |
| BVLOS, uncontrolled airspace, at least 1 km from any populated area | VI | Organization RPOC | Level 1 Complex | CAR 901.87(a) |
| BVLOS over a sparsely populated area, or less than 1 km from a populated area | Not available to medium RPA | Small aircraft only | n/a | CAR 901.87(b) |

Two points differ from small-aircraft operations and are easy to get wrong:

1. **Medium RPA BVLOS is more restricted, not less.** The sparsely populated allowance in 901.87(b) is available to small aircraft only. A medium aircraft flying BVLOS must remain at least 1 km from any populated area (more than 5 people per km²) for the whole flight, including the ground risk buffer.
2. **No new pilot certificate is required.** The Advanced certificate covers aircraft up to 150 kg; TP 15263, referenced by CAR 901.64, applies to aircraft from 250 g up to and including 150 kg. Program type training and competency sign-off remain mandatory regardless (Section 2.5).

### 13.4 Declaration Requirement

No Division V medium RPA operation listed in 13.3 may be conducted unless a declaration has been made to the Minister under CAR 901.194 in respect of that model and each applicable technical requirement of Standard 922 (CAR 901.69(e) to (h)). Division VI BVLOS carries the equivalent requirement under CAR 901.95.

For the closest-proximity operations, CAR 901.69(f) and (g), the declaration is valid only if an acceptance letter was issued for that model under CAR 901.196 within the preceding two years (CAR 901.194(3)).

> **Before any delivery operation, the Chief Pilot confirms that a current declaration exists covering the specific aircraft model and the specific operation intended.** Where no applicable declaration exists, the operation requires an SFOC. Declaration status for each registered aircraft is recorded in the Organization's certificate register (Section 2.2).

### 13.5 Additional Regulatory Limits for Medium RPA

| Limit | Requirement | Reference |
|-------|-------------|-----------|
| Separation from uninvolved persons | VLOS operations remain at least 500 ft (152.4 m) horizontally, at any altitude, from any person not involved, unless conducted under Division V with the applicable declaration | CAR 901.26(b) |
| Reduced visibility | Where ground visibility is 4 statute miles or less, a medium RPA VLOS operation is limited to a distance of no more than **half the ground visibility** | CAR 901.34(2) |
| BVLOS weather | Ground visibility at least 3 SM and clear of cloud | CAR 901.34(3) |
| Maximum altitude | 400 ft AGL unless a valid SFOC or an ATS authorization under 901.71(2) permits higher | CAR 901.25 |
| Line-attached payload | A payload attached by a line is prohibited **unless** the operation is conducted in accordance with the operating manuals applicable to the system | CAR 901.43(1)(d) |
| Hazardous payload | No payload that could create a hazard to aviation safety or cause injury to persons | CAR 901.43(1)(c) |
| Dropping objects | No creating a hazard to persons or property on the surface by dropping an object from an aircraft in flight | CAR 901.50 |
| PIC designation | A PIC is designated for each Division VI operation | CAR 901.222 |

The visibility rule at 901.34(2) deserves emphasis because it has no small-aircraft equivalent and will frequently be the binding constraint in corridor conditions. At 4 SM visibility the aircraft may not be operated beyond 2 SM. In valley fog or falling snow it may reduce the usable envelope to a few hundred metres.

### 13.6 Delivery Methods

| Method | Description | Regulatory treatment | Program status |
|--------|-------------|----------------------|----------------|
| Cargo box, land and release | Aircraft lands, ground party or subject unloads, aircraft departs | Standard payload carriage | **Preferred where a landing site exists** |
| Winch | Cargo lowered on a cable, releasing automatically on touchdown | Permitted only when conducted per the operating manuals (CAR 901.43(1)(d)) | Permitted, procedure at 13.8.6 |
| Free drop | Payload released in flight to fall to the ground | Engages CAR 901.50; the Program cannot assure that a dropped object will not create a hazard | **Not authorized** without a documented justification and Chief Pilot approval for the specific mission |

### 13.7 Crew Configuration

Delivery operations require a larger crew than search operations. Minimum crew:

| Role | Responsibility |
|------|----------------|
| Pilot in Command | Flies the aircraft; go/no-go; final release authority |
| Visual Observer | Airspace and ground watch; maintains VLOS where required |
| Loadmaster | Payload weight, securing, and centre of gravity; confirms load figures to the PIC; supervises loading area |
| Ground party (at delivery site) | Confirms the delivery site is clear, receives the load, confirms release, keeps persons clear |

Where the delivery site cannot be attended by a ground party, the delivery is treated as a release into an unattended area and the site must be confirmed clear by the crew before release.

### 13.8 Normal Procedures

#### 13.8.1 Mission Planning

- [ ] Confirm the mission is within the documented mission set (13.1); if not, Chief Pilot approval required
- [ ] Confirm operating authority available (13.3) and current declaration (13.4)
- [ ] Calculate operating weight including payload, batteries, and safety equipment; confirm at or below 150 kg and within the manufacturer's limit for altitude and temperature
- [ ] Confirm route maintains at least 1 km from any populated area if BVLOS
- [ ] Confirm forecast visibility against CAR 901.34(2) and (3)
- [ ] Identify launch site, delivery site, and at least one alternate landing site
- [ ] Confirm ground party communications

#### 13.8.2 Launch Site

- [ ] Area adequate for the aircraft's footprint with propellers unfolded, plus the manufacturer's propeller safe distance (3.5 m for the FlyCart 30)
- [ ] Surface firm and level; loose debris cleared
- [ ] Approach and departure paths clear of wires, canopy, and terrain
- [ ] Cordon established at the separation required by 13.5; uninvolved persons excluded
- [ ] Signage and visual observer positioned to prevent approach

#### 13.8.3 Loading

- [ ] Payload contents recorded and checked against the prohibited categories (CAR 901.43(1))
- [ ] Payload secured so it cannot shift in flight
- [ ] Weight confirmed by the loadmaster and stated to the PIC
- [ ] Centre of gravity within limits; weight and centre-of-gravity detection confirms a balanced load where the system provides it
- [ ] Cargo box latched, or winch hook engaged and load stable

#### 13.8.4 Flight

- [ ] Hover check at low altitude before departure; confirm handling with the load
- [ ] Climb and cruise per the profile planned; avoid abrupt manoeuvres with a slung load
- [ ] Monitor for load swing; where the system provides swing control, confirm it is active
- [ ] Monitor battery margin against the return requirement, remembering that a delivered load changes the aircraft's performance for the return leg

#### 13.8.5 Delivery

- [ ] Confirm delivery site clear of persons not involved, and that the ground party is in position and ready
- [ ] Confirm the area below the aircraft is clear before descent or release
- [ ] Ground party confirms readiness by the agreed call
- [ ] Release or land per the method selected
- [ ] Confirm release complete and the aircraft is clear of the load before departing
- [ ] Ground party confirms receipt

#### 13.8.6 Winch Operations

Winch operations are conducted **strictly in accordance with the manufacturer's operating manual**, which is the condition on which CAR 901.43(1)(d) permits them at all. In particular:

- Cable descent and retraction speeds per the manual
- Swing control engaged where provided
- Cable length appropriate to the terrain and the hover height; never exceeding the manual's maximum
- The cut-cable function is used only where the load is entangled or the aircraft is otherwise endangered. Cutting is a last resort; the falling load must be considered before the cut is made
- After any use of cut-cable protection, the aircraft is grounded pending manufacturer-specified inspection or service

### 13.9 Abort Criteria

The delivery is aborted, and the load returned or the flight terminated at a safe location, if any of the following occurs:

- Uninvolved persons enter the launch, flight, or delivery area and cannot be cleared
- Load swing that cannot be controlled
- Weather deteriorates below the limits of 13.5, including the CAR 901.34(2) visibility relationship
- Ground party loses communications or cannot confirm the site is clear
- Battery margin falls below that required for return plus reserve
- Any aircraft warning affecting propulsion, positioning, or the payload system

---

## 14. Emergency Contacts

### 14.1 Aviation Stakeholders

| Organization | Type | Phone |
|--------------|------|-------|
| Glacier Air | Helicopter | 604-898-9016 |
| Sea To Sky Air | Fixed Wing | 604-898-1975 |
| Black Tusk Helicopter | Helicopter | 604-898-4800 |

### 14.2 Emergency Contacts

| Contact | When | Phone |
|---------|------|-------|
| FIC Kamloops | Emergency in uncontrolled airspace | **1-866-541-4101** |
| Vancouver Intl (CYVR) | Emergency in controlled airspace direction | 604-207-7022 |
| Emergency Services | Critical situation | 911 |
| Squamish General Hospital | Medical facility, southern corridor | 38140 Behrner Drive, Squamish |
| Whistler Health Care Centre | Medical facility, central corridor | 4380 Lorimer Road, Whistler |
| Pemberton Health Centre | Medical facility, northern corridor | 1403 Portage Road, Pemberton |

### 14.3 Aerodromes in the Program Area

| Name | Code | Type | Radio | Phone | Location |
|------|------|------|-------|-------|----------|
| Vancouver Intl | CYVR | International | 124.6 | 604-207-7022 | South/Above the Program |
| Vancouver Harbour | CYHC | Seaplane Base | 126.8 | 604-328-4340 | South of the Program |
| Squamish Municipal | CYSE | Airport | 122.8 | 604-892-5217 | Squamish |
| Green Lake Whistler | CAE5 | Seaplane Base | n/a | 604-932-6615 | Whistler |
| Pemberton Regional | CYPS | Airport | [Verify in CFS] | [Verify] | Pemberton |

### 14.4 Emergency Fly-Away Call Script

**Call FIC Kamloops: 1-866-541-4101**

| Item | Script |
|------|--------|
| Introduction | "Hello, my name is [name]. I am an RPAS operator experiencing a fly-away situation." |
| RPAS Description | "The RPAS is [colour], [make], [model], weighing [n] grams." |
| PIC Location | "My current location is [n] NM from [aerodrome/landmark], bearing [bearing]." |
| RPAS Heading | "The RPAS is flying at [n] feet ASL, heading [heading] at [n] knots." |
| RPAS Potential | "Max flight time: [n] minutes. Estimated remaining battery: [n]%." |
| Maximum Travel | "Estimated maximum remaining travel distance: [n] NM." |

---

## 15. Document Control

### 15.1 Document Approval

| Role | Name | Date |
|------|------|------|
| Accountable Executive | Appointed per Organization | Per Organization |
| Chief Pilot | Appointed per Organization | Per Organization |

Signatures on file. Original signed document retained per Safety Manual 7 (Quality Assurance Program).

### 15.2 Amendment / Revision History

| Date | Version | Description of Change | Approved By |
|------|---------|----------------------|-------------|
| 2026-03-09 | 1.0 | Complete revision: reformatted, moved online and rewritten for Level 1 Complex operations | Dustin Wales |
| 2026-03-16 | 1.1 | Authorized pilots table filled in with certificate data | Dustin Wales |
| 2026-03-20 | 1.2 | RPOC certificate details recorded; contact email updated | Dustin Wales |
| 2026-03-26 | 1.3 | C3 link specification (8.9) and adverse conditions test protocol (10.8) added | Dustin Wales |
| 2026-08-11 | 2.0 | Regulatory update (CARs Jan 2026, SORA v2.5); S2S rebrand; multi-organization generalization | Dustin Wales |
| 2026-08-12 | 2.1 | Regional scope wording; aircraft eligibility criteria replace the fixed model list; payload delivery added; competence-based progression replaces fixed timings and currency intervals; progression levels | Dustin Wales |
| 2026-08-13 | 2.2 | Visual observer provisions apply to all operation types; old document IDs replaced with section references; concept of operations and flight profiles cover all SAR operation types | Dustin Wales |
| 2026-11-23 | 2.3 | BVLOS requires Level 1 Complex; no BVLOS above 400 ft AGL; 2 km limit removed | Dustin Wales |
| 2026-12-08 | 2.4 | SFOC provisions aligned with the STSC-003 application: order of authority, night flights, crew, altitude limit, 1500 ft buffer, air traffic notification, built-up areas. Accountable Executive, records and amendment procedure wording added. SAIL references, airspace notes and aircraft figures corrected. Wind limits follow the manufacturer's limit. Sections renumbered | Dustin Wales |

**Document Author:** Dustin Wales

**Questions, updates, inquiries:** Dustin Wales, 604-849-2345

### 15.3 Amendment Procedure and Distribution

This manual is amended when operations change or when it no longer meets the Canadian Aviation Regulations (CAR 901.217(2)). An amendment is written in the Program repository, approved, entered in the revision history above with its date and version, and published to the Program site.

The Program site is the controlled copy. Every Program member has access to it, and access to the manuals is a condition of flight (Section 3.6). Members are told of each amendment when it is published (CAR 901.217(3)).

### Document History

This manual consolidates the Program's earlier standalone policies, procedures, and forms into a single document. **Those earlier documents are superseded: this manual is the authoritative source for the material it contains.** References throughout this suite point to sections of these manuals, not to separate documents held elsewhere.


---

**END OF OPERATIONS MANUAL**

*This document is part of the Program RPAS Operator Certificate (RPOC) documentation package.*
