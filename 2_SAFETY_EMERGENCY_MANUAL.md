# S2S SAR Drone Program - Safety & Emergency Manual

## Sea to Sky Corridor Search and Rescue - Regional Drone Program

---

| Document | SAF-MANUAL |
|----------|------------|
| Version | 2.5 |
| Effective | December 2026 |
| Review Date | August 2027 |
| Regulatory Reference | CAR 901.219, Standard 922, JARUS SORA v2.5, ICAO Annex 19 |

---

## Table of Contents

1. [Safety Management System](#1-safety-management-system)
2. [Emergency Procedures](#2-emergency-procedures)
   - 2.4 System Failure Procedures
   - 2.5 GPS Failure Procedures
   - 2.6 Loss of Control Procedures
   - 2.7 Fly-Away (Critical Emergency)
   - 2.8 Emergency Landing
   - 2.9 Battery Emergency
   - 2.9A Icing Conditions
   - 2.9B Fire Emergency
   - 2.9C Injury Response
   - 2.10 Traffic Conflict / DESCEND Protocol
   - 2.11 CFIT Prevention
   - 2.12 Inadvertent IMC Entry
   - 2.13 Flight Termination and Crash
   - 2.14 Time-Critical SAR Operations
   - 2.15 Post-Emergency Actions
3. [SORA Documentation](#3-sora-documentation)
4. [Hazard Identification and Risk Assessment](#4-hazard-identification-and-risk-assessment)
5. [Detect and Avoid](#5-detect-and-avoid)
6. [Incident and Accident Reporting](#6-incident-and-accident-reporting)
7. [Quality Assurance Program](#7-quality-assurance-program)
8. [Emergency Contacts](#8-emergency-contacts)
9. [Document Control](#9-document-control)

---


> **This manual is the documentation itself.** It supersedes the Program's earlier standalone policies, procedures, and forms, which are no longer maintained separately. References in this suite point to sections of these manuals, not to documents held elsewhere.

## 1. Safety Management System

### 1.1 SMS Overview

the S2S SAR Drone Program maintains a Safety Management System (SMS) for RPAS operations in accordance with CAR Part IX requirements and aligned with the four-pillar SMS framework per ICAO Annex 19.

### 1.2 Pillar 1: Safety Policy

#### 1.2.1 Safety Policy Statement

> **the S2S SAR Drone Program is committed to achieving the highest level of safety in all RPAS operations. We will identify hazards, manage risks to as low as reasonably practicable, comply with all regulations, and continuously improve our safety performance. Every member has the authority and responsibility to stop any operation they believe to be unsafe.**

#### 1.2.2 Accountable Executive Commitment

The Accountable Executive appointed by each participating Organization is accountable for the safety of that Organization's Program RPAS operations and commits to:

- Providing adequate resources for safety
- Ensuring all operations meet regulatory requirements
- Maintaining a just culture for safety reporting
- Reviewing safety performance regularly
- Taking action on identified safety issues

#### 1.2.3 Safety Objectives

| Objective | Target | Measurement |
|-----------|--------|-------------|
| Zero mid-air conflicts | 0 events | Occurrence reports |
| No third-party injuries | 0 injuries | Incident reports |
| High reporting rate | >80% of members report annually | Report count |
| Hazard closure | 100% within 30 days | Hazard register |
| Training currency | 100% pilots current | Training records |

#### 1.2.4 The Accountable Executive (AE)

The President / Chief (or designated executive) is the Accountable Executive.

- **Responsibility:** The AE carries strict personal and financial accountability for the safety of the RPAS program
- **Authority:** The AE has the final authority to ground the fleet, approve budgets for safety equipment, and authorize significant operational changes
- **Resources:** The AE has control of the financial and human resources that the Program's operations need

#### 1.2.5 Safety Manager

The RPAS Operations Manager acts as the Safety Manager, responsible for:
- Maintaining the Hazard Registry
- Facilitating the internal audit process
- Reporting safety performance trends to the AE annually

### 1.3 Pillar 2: Safety Risk Management

#### 1.3.1 Risk Matrix

| Probability / Severity | Negligible (1) | Minor (2) | Major (3) | Hazardous (4) | Catastrophic (5) |
|------------------------|----------------|-----------|-----------|---------------|------------------|
| Frequent (5) | Medium | High | High | Extreme | Extreme |
| Probable (4) | Low | Medium | High | High | Extreme |
| Remote (3) | Low | Medium | Medium | High | High |
| Improbable (2) | Low | Low | Medium | Medium | High |
| Ext. Improbable (1) | Low | Low | Low | Medium | Medium |

#### 1.3.2 Risk Acceptance Authority

| Risk Level | Authority | Requirements |
|------------|-----------|--------------|
| Low | PIC | Accept with existing controls |
| Medium | Chief Pilot | Additional controls may be needed |
| High | Accountable Executive | Must reduce before operation |
| Extreme | Not Acceptable | Do not conduct operation |

#### 1.3.3 Change Management Process

1. **IDENTIFY** change (new equipment, procedure, location)
2. **ASSESS** impacts using risk matrix
3. **DEVELOP** mitigations for identified risks
4. **APPROVE** change per risk acceptance authority
5. **IMPLEMENT** with appropriate communication
6. **MONITOR** effectiveness of change

### 1.4 Pillar 3: Safety Assurance

#### 1.4.1 Safety Performance Indicators (SPIs)

| SPI | Metric | Target | Alert | Measurement |
|-----|--------|--------|-------|-------------|
| 01 | Airprox/conflicts | 0 per year | >0 | Occurrence reports |
| 02 | Third party injuries | 0 per year | >0 | Incident reports |
| 03 | Flyaway events | 0 per year | >0 | Flight logs |
| 04 | Loss of control | <2 per year | >2 | Occurrence reports |
| 05 | Airspace infringement | 0 per year | >0 | Occurrence reports |
| 06 | Maintenance overdue | 0% | >10% | Maintenance records |
| 07 | Training currency | 100% | <90% | Training records |
| 08 | Safety reports submitted | >1 per pilot/year | <0.5 | Report database |

When an indicator reaches its alert threshold, or a safety objective is not met, the Chief Pilot opens a corrective action under Section 7.6 and reports it at the next safety performance review.

#### 1.4.2 Safety Performance Review

| Review Type | Frequency | Participants | Output |
|-------------|-----------|--------------|--------|
| SPI Review | Monthly | Chief Pilot | Status report |
| Safety Meeting | Quarterly | All crew | Meeting minutes |
| Management Review | Semi-annual | AE, Chief Pilot | Improvement actions |
| Annual Review | Annual | Full team | Annual safety report |

#### 1.4.3 Internal Audit Program

| Audit Area | Frequency | Auditor |
|------------|-----------|---------|
| Operations compliance | Annual | Chief Pilot |
| Maintenance records | Annual | Designated auditor |
| Training records | Annual | Chief Instructor |
| Safety reporting | Semi-annual | Safety Officer |
| SORA compliance | Annual | External if possible |

### 1.5 Pillar 4: Safety Promotion

#### 1.5.1 Safety Communication

- Safety bulletins distributed via email
- Incident lessons learned shared at meetings
- Safety alerts posted immediately when critical
- Manufacturer safety notices distributed
- Regulatory changes communicated promptly

#### 1.5.2 Just Culture Principles

- Honest mistakes and errors are not punished
- Reporting is encouraged and protected
- Negligence and willful violations are addressed
- System improvements focus on fixing problems, not blame
- Confidential reporting option available

### 1.6 Non-Punitive Reporting Policy

> **No member of the Program will be disciplined, suspended, or reprimanded for reporting a safety occurrence, hazard, or unintentional error involving themselves or others.**

**Example:** If a pilot accidentally crashes a drone because they misjudged the wind, and they report it immediately, no disciplinary action will be taken. The focus will be on retraining, not punishment.

#### 1.6.1 Exceptions (Gross Negligence)

This policy does NOT apply to:

| Exception | Description |
|-----------|-------------|
| Criminal Activity | Wilful violation of the law |
| Substance Abuse | Operating under the influence of drugs or alcohol |
| Wilful Misconduct | Deliberate violation of safety procedures (e.g., flying over a crowd for "fun" despite training) |

#### 1.6.2 Confidentiality

The identity of any person submitting a safety report will be kept confidential to the extent permitted by law, shared only with the Safety Manager and Accountable Executive for the purpose of investigation.

### 1.7 Safety Roles and Responsibilities

| Role | Person | Safety Responsibilities |
|------|--------|------------------------|
| Accountable Executive | Appointed per Organization (CAR 106.02, 901.218(2)) | Overall SMS accountability, resource allocation |
| Chief Pilot | Appointed per Organization (holds the pilot certificate for the operations the Organization conducts; Flight Reviewer rating recommended) | Day-to-day safety management, risk acceptance |
| Safety Officer | Appointed per Organization | Report management, hazard tracking, audits |
| All Crew | All members | Hazard reporting, SOP compliance, safety focus |

---

## 2. Emergency Procedures

### 2.1 Purpose

This section establishes emergency response procedures for all Program RPAS operations, fulfilling CAR 901.23 requirements. All crew members must be familiar with these procedures and have a printed copy available at the Control Station.

### 2.2 Core Priorities

In any emergency, follow this priority sequence:

| Priority | Action | Description |
|----------|--------|-------------|
| 1 | AVIATE | Maintain aircraft control (or stabilize the crash trajectory) |
| 2 | NAVIGATE | Steer away from people and manned aircraft |
| 3 | COMMUNICATE | Inform crew and external agencies (ATC) if necessary |

### 2.3 Emergency Categories

| Category | Examples | Response Level |
|----------|----------|----------------|
| Flight Emergency | Fly-away, lost link, collision | Immediate |
| System Emergency | Battery failure, motor failure | Immediate |
| Environmental | Weather, wildlife, visibility | Situational |
| Personnel | Injury, incapacitation | Immediate |
| Airspace | Traffic conflict, infringement | Immediate |

### 2.4 System Failure Procedures

#### 2.4.1 Control Station / Ground Equipment Failure

**Symptoms:** Screen freezes, tablet battery dies, or controller signal lost.

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "Control Station Failure" |
| 2 | Do not touch control sticks (prevent erratic inputs) |
| 3 | ASSESS: Is the aircraft hovering stable? |
|   | - YES: Attempt to restart app or swap cable |
|   | - NO (Drifting): Trigger RTH button on controller hardware |
| 4 | MITIGATE: If no control within 30 seconds, prepare for Lost Link (Auto-RTH) |

#### 2.4.2 RPAS Mechanical Failure (In-Flight)

**Symptoms:** Motor noise, vibration, loss of lift, battery voltage sag.

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "Mechanical Failure. Landing Immediately." |
| 2 | Determine nearest safe landing zone (away from people) |
| 3 | If control exists, fly using ATTI mode. Land immediately - do not attempt RTH if far away |
| 4 | POST-FLIGHT: Tag equipment LOCKOUT |

#### 2.4.3 Communication Failure (Crew)

**Symptoms:** Radio failure between PIC and VO.

| Step | Action |
|------|--------|
| 1 | VO: Use visual signal "Wave Off" or "Land" |
| 2 | PIC: Immediately bring RPAS to hover |
| 3 | If comms cannot be restored, Return to Home and land |

### 2.5 GPS Failure Procedures

> **CRITICAL: GPS failure requires immediate response.**

#### 2.5.1 GPS Degradation Recognition

| Symptom |
|---------|
| Satellite count drops below 5 |
| "Weak GPS Signal" warning displayed |
| Position accuracy warning |
| Aircraft behavior erratic |
| Aircraft switches to ATTI mode automatically |
| Compass/IMU warning messages |

#### 2.5.2 GPS Failure Immediate Actions

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "GPS FAILURE" to crew |
| 2 | MAINTAIN ALTITUDE - Do not climb or descend initially |
| 3 | ASSUME MANUAL CONTROL - Switch to manual/ATTI mode |
| 4 | ORIENT - Identify aircraft position visually |
| 5 | NAVIGATE - Use visual references and compass heading |
| 6 | DESCEND - Reduce altitude to maintain VLOS |
| 7 | RETURN - Fly aircraft back toward operator |
| 8 | LAND - Land as soon as safely possible |
| 9 | DOCUMENT - Record incident per Safety Manual 5 (Incident and Accident Reporting) |

#### 2.5.3 ATTI Mode Flying Techniques

| Technique |
|-----------|
| Aircraft will drift with wind - anticipate and compensate |
| Use small, smooth control inputs |
| Use visual references for position |
| Compass heading remains available |
| Altitude/barometer remains available |

#### 2.5.4 GPS Failure During BVLOS

| Consideration | Action |
|---------------|--------|
| RTH Function | May not function correctly without GPS |
| Link Maintained | Aircraft may enter ATTI hover |
| Navigation | Use heading and distance data to navigate |
| Backup Positioning | Activate any backup positioning if available |
| Visual Recovery | Descend to establish visual contact if possible |
| Recovery Not Possible | Execute controlled descent to safe area |

### 2.6 Loss of Control Procedures

#### 2.6.1 C2 Link Failure (Lost Link)

**Symptoms:** "Signal Lost" warning, grey screen, no response to inputs.

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "Lost Link" |
| 2 | WAIT: Allow Failsafe Logic (Auto-RTH) to engage (3-15 seconds) |
| 3 | REPOSITION: Move to higher ground or clear area |
| 4 | ANTENNA: Point antenna toward aircraft |
| 5 | VISUAL TRACKING: VO must maintain strict visual on aircraft to confirm RTH altitude climb |
| 6 | RESTART: Power cycle controller if needed |
| 7 | MONITOR: Watch for RTH execution |
| 8 | PREPARE: Ready landing area for RTH |
| 9 | RECOVERY: Once link restored, announce "Link Restored" and take manual control to land |

#### 2.6.2 Unintentional Loss of VLOS

**Symptoms:** Fog bank, sun glare, or terrain obstruction.

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "Visual Lost" |
| 2 | STOP: PIC stops all inputs (Hover) |
| 3 | ASSIST: VO attempts to talk pilot back to visual ("Climb 20 feet," "Yaw Left") |
| 4 | TELEMETRY: Use map/camera to orient |
| 5 | ABORT: If visual is not regained in 15 seconds, initiate RTH |

### 2.7 Fly-Away (Critical Emergency)

A fly-away is when the aircraft does not respond to any control inputs and flies away from the intended position.

#### 2.7.1 Fly-Away Recognition

- Aircraft not responding to control inputs
- Aircraft flying away from intended position
- Un-commanded climb or heading change
- Aircraft hovering in place, not responding to commands

#### 2.7.2 Fly-Away Immediate Actions

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "FLY-AWAY! FLY-AWAY!" |
| 2 | SWITCHES: Toggle Flight Modes (P-A-P) to attempt to regain logic control |
| 3 | FAILSAFE: Trigger RTH button |
| 4 | TRACKING: VO tracks aircraft heading and estimated speed |
| 5 | REPORTING: IMMEDIATELY call Flight Information Centre (FIC) if entering controlled airspace |
| 6 | DOCUMENT: Record all details for investigation |

#### 2.7.3 Emergency Fly-Away Call Script

**Call FIC Kamloops: 1-866-541-4101**

| Item | Script |
|------|--------|
| Introduction | "Hello, my name is [name]. I am an RPAS operator experiencing a fly-away situation." |
| RPAS Description | "The RPAS is [colour], [make], [model], weighing [n] grams." |
| PIC Location | "My current location is [n] NM from [aerodrome/landmark], bearing [bearing]." |
| RPAS Heading | "The RPAS is flying at [n] feet ASL, heading [heading] at [n] knots." |
| RPAS Potential | "Max flight time: [n] minutes. Estimated remaining battery: [n]%." |
| Maximum Travel | "Estimated maximum remaining travel distance: [n] NM." |

### 2.8 Emergency Landing

An emergency landing is a procedure where the RPAS is brought down safely as quickly as possible due to an unforeseen issue or potential hazard. This is done to prevent accidents or further complications.

#### 2.8.1 Emergency Landing Procedure

| Step | Action |
|------|--------|
| 1 | **SITE SELECTION:** Quickly identify safe landing site free from people, structures, and hazards |
| 2 | **ANNOUNCE:** "Emergency Landing" to crew and team |
| 3 | **COMMUNICATE:** Inform local authorities if necessary |
| 4 | **EXECUTE:** Execute emergency landing as practiced in training |
| 5 | **SECURE:** Secure RPAS after landing and inspect for damage |
| 6 | **DOCUMENT:** Record incident per Section 6 |

#### 2.8.2 Site Selection Criteria

| Priority | Criterion |
|----------|-----------|
| 1 | Clear of all persons |
| 2 | Free from overhead obstructions (wires, branches) |
| 3 | Level, solid surface if possible |
| 4 | Away from roads, trails, waterways |
| 5 | Accessible for recovery |

> **NOTE:** In emergency conditions, a water landing may be preferable to risking injury to persons. Water (where people are not present) is recognized as a safe scuttle option.

---

### 2.9 Battery Emergency

#### 2.9.1 Low Battery Response

| Battery Level | Action |
|---------------|--------|
| 35% | Begin return to the landing area |
| 30% | Plan immediate landing |
| 25% | Immediate RTH activated |
| 20% | Execute landing NOW |
| 10% | Find and land safely, immediately |
| Critical | Aircraft will auto-land - clear the area |

#### 2.9.2 Battery Thermal Event

**Symptoms:** Smoke, swelling, unusual heat, burning smell.

| Step | Action |
|------|--------|
| 1 | LAND IMMEDIATELY - Choose shortest safe option |
| 2 | DO NOT approach until motors stopped |
| 3 | If fire: Use fire extinguisher, sand or dirt - **DO NOT USE WATER** |
| 4 | Evacuate area - toxic fumes possible |
| 5 | Call emergency services if uncontrolled |

### 2.9A Icing Conditions

> **CRITICAL: the Program maintains ZERO TOLERANCE for known or forecast icing conditions per CAR 901.35.**

#### 2.9A.1 Icing Recognition Indicators

| Indicator |
|-----------|
| Visible ice on propellers or fuselage |
| Unusual vibration or motor noise |
| Decreased performance / higher power consumption |
| Erratic flight behavior |
| Ice buildup visible on camera feed |

#### 2.9A.2 Icing Conditions Immediate Actions

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "ICING SUSPECTED" or "ICING CONFIRMED" - Alert crew |
| 2 | DESCEND: Move to warmer altitude if possible (temperature inversion) |
| 3 | RETURN: Initiate immediate RTH or direct route to landing zone |
| 4 | INCREASE POWER MARGIN: Fly slower, maintain extra altitude for approach |
| 5 | CONTROLLED LANDING: Land immediately at safe location |

#### 2.9A.3 Icing NO-GO Conditions

Operations shall NOT commence or shall be immediately terminated when:

| Condition | Requirement |
|-----------|-------------|
| Active precipitation + temps below 5°C | NO-GO |
| Visible moisture + temps below 0°C | NO-GO |
| Freezing fog present | NO-GO |
| Ice observed on aircraft surfaces | LAND IMMEDIATELY |

### 2.9B Fire Emergency

#### 2.9B.1 LiPo Battery Fire Response

> **CRITICAL: LiPo battery fires produce toxic fumes and can reignite. DO NOT use water.**

| Step | Action |
|------|--------|
| 1 | **EVACUATE:** Shout "FIRE! FIRE!" - Clear all personnel to 10m minimum. Move upwind. |
| 2 | **CALL 911:** If fire cannot be immediately controlled or is spreading |
| 3 | **EXTINGUISH (if safe):** Use Class D extinguisher, dry sand, or fire blanket. **NO WATER on LiPo.** |
| 4 | **CONTAIN:** If battery swelling but not yet on fire - move to fireproof container or sand |
| 5 | **MONITOR:** LiPo fires can reignite. Monitor for 30+ minutes after fire out. |

#### 2.9B.2 Battery Fire Warning Signs

| Warning Sign | Action |
|--------------|--------|
| Swelling | Remove from aircraft, place in fire-safe container |
| Hissing | EVACUATE immediately, prepare for fire |
| Smoking | EVACUATE immediately, extinguisher ready |
| Unusual heat | Remove from aircraft if safe, monitor |
| Sweet/chemical smell | Investigate source, prepare for thermal event |

### 2.9C Injury Response (Personnel Emergency)

#### 2.9C.1 Injury Response Procedure

| Step | Action |
|------|--------|
| 1 | **CEASE OPERATIONS:** Land aircraft immediately. All focus on injured person. |
| 2 | **ASSESS:** Determine severity. Is person conscious? Breathing? Bleeding? |
| 3 | **CALL FOR HELP:** 911 for serious injuries. SAR medical personnel if on-scene. |
| 4 | **FIRST AID:** Provide first aid within your training level. Do not move suspected spine injuries. |
| 5 | **DOCUMENT:** Record incident details. Report to Chief Pilot. TSB if serious. |

#### 2.9C.2 TSB Reporting Requirement

> **Serious injury (requiring hospitalization) involving RPAS operations must be reported to TSB within 24 hours: 1-800-387-3557**

#### 2.9C.3 Injury Classification

| Severity | Definition | Reporting |
|----------|------------|-----------|
| Minor | First aid only, no medical treatment required | Internal report within 24 hours |
| Moderate | Medical treatment required, no hospitalization | Internal report + Transport Canada notification |
| Serious | Hospitalization required | Internal + Transport Canada + TSB notification |
| Fatal | Death resulting from RPAS operation | Immediate TSB notification, scene preservation |

### 2.10 Airspace Conflict / Traffic Conflict

#### 2.10.1 Traffic Alert Response

Upon ADS-B alert or visual sighting:

| Step | Action |
|------|--------|
| 1 | ANNOUNCE: "TRAFFIC" + direction |
| 2 | DESCEND IMMEDIATELY below 400' AGL |
| 3 | HOLD POSITION - Minimize movement |
| 4 | YIELD - Manned aircraft ALWAYS has right of way |
| 5 | RESUME only when traffic is clear |

#### 2.10.2 The DESCEND Protocol (Critical Traffic Threat - Emergency Maneuver)

> **The DESCEND Protocol is a 7-step mnemonic for immediate response to critical traffic threats. This is the PRIMARY evasive maneuver for clearing airspace for manned aviation.**

**The DESCEND Mnemonic:**

| Letter | Action | Execution |
|--------|--------|-----------|
| **D** | **DESCEND IMMEDIATELY** | Announce: "DESCEND, DESCEND, DESCEND" - Begin immediate descent |
| **E** | **EVALUATE** | Assess threat trajectory - Where is the aircraft going? |
| **S** | **SWITCH** | Switch to Manual Control if in automated mode |
| **C** | **CLEAR** | Maneuver away from the aircraft's projected flight path |
| **E** | **EXECUTE** | Execute rapid descent to lowest safe altitude (<200' AGL) |
| **N** | **NOTIFY** | Inform crew: "Clear of traffic" when safe |
| **D** | **DOCUMENT** | Record encounter details for incident report |

**Execution Without Visual Observer (PIC Only):**

| Step | Action | Communication |
|------|--------|---------------|
| 1 | PIC identifies threat visually or via ADS-B | Internal awareness |
| 2 | PIC shouts: **"DESCEND, DESCEND, DESCEND"** | Alert to self/bystanders |
| 3 | PIC switches to Manual Control (if in P-mode) | Mode switch |
| 4 | PIC maneuvers RPAS in straight downward path | Stick input: full down |
| 5 | PIC descends to lowest safe altitude (terrain aware) | Monitor altitude |
| 6 | PIC holds position until threat clears | Hover and scan |
| 7 | PIC documents encounter when safe | Post-event |

**Execution With Visual Observer:**

| Step | Role | Action | Communication |
|------|------|--------|---------------|
| 1 | VO | Identifies threat | "TRAFFIC - [direction]!" |
| 2 | VO | Assesses as critical threat | "CRITICAL THREAT! DESCEND, DESCEND, DESCEND!" |
| 3 | PIC | Immediately executes descent | "DESCENDING" |
| 4 | PIC | Descends to lowest safe altitude | *No communication - focus on execution* |
| 5 | VO | Tracks threat until clear | "Traffic passing [direction]" |
| 6 | VO | Confirms area clear | "AREA CLEAR" |
| 7 | PIC | Acknowledges and resumes or RTH | "Resuming" or "Returning to home" |

**Target Altitude:** Descend to <200' AGL when possible. Manned aircraft (including SAR helicopters) rarely operate below 200' AGL in transit. This provides the maximum vertical separation.

#### 2.10.3 Safety Constraints

| Constraint | Description | Action |
|------------|-------------|--------|
| **Terrain Awareness** | Do not crash into terrain | Descend to the lowest SAFE altitude - not the lowest POSSIBLE |
| **Divergence** | If vertical descent is unsafe or insufficient | Maneuver the RPAS downward AND away from the aircraft's projected path |
| **Obstacles** | Be aware of trees, wires, towers | Use telemetry to verify safe altitude before descent |
| **Recovery** | After threat passes | Climb only when confirmed clear, resume mission or RTH |

#### 2.10.4 Threat Level Response Matrix

| Threat Level | Definition | Response Time | Action |
|--------------|------------|---------------|--------|
| **Level 1** - Planned Approach | Aircraft is known/expected, flight path communicated | Before arrival | Ground RPAS prior to aircraft arrival |
| **Level 2** - Announced Entry | Aircraft enters area with radio communication/notice | 60+ seconds | Restrict RPAS to <400' AGL, maintain 1 km horizontal separation |
| **Level 3** - Non-Threat | Unannounced aircraft detected; trajectory poses no risk | Continuous | Continue operation with increased vigilance |
| **Level 4** - Potential Conflict | Unannounced aircraft; trajectory may intersect | 30 seconds | RTH or Hover & Hold at safe/low altitude |
| **Level 5** - Critical Threat | Unannounced aircraft; immediate collision risk | **IMMEDIATE** | **EXECUTE DESCEND PROTOCOL** |

### 2.11 CFIT (Controlled Flight Into Terrain) Prevention

For mountain operations:

| Action |
|--------|
| ALWAYS verify terrain elevation vs aircraft altitude |
| Use terrain-following if available - set excessive margins if using base maps |
| Set RTH altitude ABOVE the highest terrain on the return path; on BVLOS, also at or below 400' AGL |
| Monitor AGL vs MSL carefully |
| Immediate climb if terrain closure detected |

### 2.12 Inadvertent IMC Entry

If aircraft enters cloud, fog, or reduced visibility conditions:

| Step | Action |
|------|--------|
| 1 | MAINTAIN HEADING - Do not turn |
| 2 | REVERSE - Come immediately backwards if safe |
| 3 | CLIMB - If terrain permits, climb above cloud |
| 4 | DESCEND - If below minimums, controlled descent |
| 5 | USE INSTRUMENTS - Rely on telemetry only |
| 6 | ABORT - Use RTH function |
| 7 | LAND - Land as soon as visual is regained |

### 2.13 Flight Termination and Crash

#### 2.13.1 Flight Termination (Kill Switch)

Use only when crash is imminent and uncontrolled flight poses greater risk.

| Step | Action |
|------|--------|
| 1 | ASSESS: Will the crash landing injure someone? |
| 2 | EXECUTE: Perform flight termination command (CSC or Stop Motors) |
| 3 | WARN: Shout "LOOK OUT!" or "HEADS UP!" |

#### 2.13.2 Crash Event / Post-Impact

| Step | Action |
|------|--------|
| 1 | SAFETY: Do not rush to the crash site. Assess for fire risk (LiPo battery puncture) |
| 2 | FIRE: Bring fire extinguisher if smoke/fire observed |
| 3 | MEDICAL: If a person is struck, render First Aid immediately and call 911 |
| 4 | PRESERVATION: If crash involved injury or manned aircraft, DO NOT MOVE wreckage (secure scene for TSB investigation) |
| 5 | REPORTING: Refer to Section 6 (Incident/Accident Reporting) |

### 2.14 Time-Critical SAR Operations

When the Program receives an emergency SAR activation, the PIC applies the Core Operating Rule: fly within the parameters your pilot certificate allows, or under a valid SFOC if one is held and its conditions can be met before launch.

| Step | Action |
|------|--------|
| 1 | IDENTIFY authority available: certificate privileges / Organization RPOC (Division VI, L1C pilot) / valid SFOC with conditions met |
| 2 | ANNOUNCE: "Time-critical operation. Operating under [certificate / RPOC / SFOC] limits." |
| 3 | RESTRICT: Maximum altitude 400' AGL unless a valid SFOC permits higher and its ATS coordination is complete |
| 4 | BRIEF: Inform crew of terrain-following requirements and applicable limits |
| 5 | CONFIRM: All flight planning reflects the selected authority's constraints |
| 6 | PROCEED: Division VI BVLOS and sub-400' operations in uncontrolled airspace require no ATS coordination |

**Note:** Thermal search effectiveness is maintained at sub-400' altitudes. The 80-120 meter optimal detection altitude falls within the 400' AGL limit available under certificate and RPOC privileges.

### 2.15 Post-Emergency Actions

After any emergency or abnormal event:

| Step | Action |
|------|--------|
| 1 | Secure aircraft and scene |
| 2 | Attend to any injuries |
| 3 | Preserve evidence (flight logs, video, controller data) |
| 4 | Complete occurrence report within 24 hours |
| 5 | Notify Accountable Executive |
| 6 | TSB notification if required (injury, manned aircraft involvement, significant damage) |
| 7 | Equipment tagged LOCKOUT until investigation complete |

---

## 3. SORA Documentation

### 3.1 Introduction

This section provides the complete Specific Operations Risk Assessment (SORA) required for Program RPAS operations under Standard Scenarios STSC-003 (High Altitude VLOS) and STSC-004 (Low-Risk BVLOS) per JARUS SORA v2.5 framework and Transport Canada Standard 922.

### 3.2 Document Scope

- **Level 1 Complex BVLOS (Division VI, under RPOC):** BVLOS up to 400' AGL over sparsely populated areas
- **STSC-003 (under valid SFOC):** VLOS operations above 400' AGL up to the SFOC altitude limit (1000' AGL maximum)
- **STSC-004 (under valid SFOC):** BVLOS operations in sparsely populated areas by Level 1 Complex pilots
- **Operation types:** Any operation supporting SAR activity, per Operations Manual 3.1. The assessments in this Section are driven by aircraft class, environment, and authority envelope rather than by mission type
- **Aircraft:** Any RPAS meeting the eligibility criteria of Operations Manual Section 4.1, within the mass and speed class assumed by this assessment. DJI M30T and DJI Matrice 4TD are the current reference types

**Altitude Rationale:** Normal flight operations are conducted at 400' AGL using terrain-following profiles. The 1000' AGL maximum is established to accommodate Return-to-Home (RTH) emergency scenarios in the Program's mountainous operating environment, where terrain-following cannot be maintained and the RPAS must climb to safely clear obstacles during autonomous return.

### 3.3 SORA Process Overview

The Program applies the JARUS SORA v2.5 ten-step process, executed under the CARs and TC AC 903-001. Where JARUS and the CARs differ, the CARs prevail; in particular, the operational volume includes the flight geography, the contingency volume, and the ground risk buffer (CAR 900.01 and AC 903-001).

| Step | Description |
|------|-------------|
| 1 | Documentation of the proposed operation(s) (ConOps) |
| 2 | Intrinsic Ground Risk Class (iGRC) determination |
| 3 | Final GRC determination (mitigations M1(A), M1(B), M1(C), M2) |
| 4 | Initial Air Risk Class (ARC) determination |
| 5 | Strategic mitigations to determine residual ARC |
| 6 | Tactical Mitigation Performance Requirement (TMPR) and robustness |
| 7 | SAIL determination |
| 8 | Containment requirements (adjacent area and airspace) |
| 9 | Operational Safety Objectives (OSO) identification |
| 10 | Comprehensive Safety Portfolio (this manual suite) |

### 3.4 Concept of Operations

#### 3.4.1 Operator Information

| Parameter | Value |
|-----------|-------|
| Operator Name | the S2S SAR Drone Program |
| RPOC Number | [To be assigned] |
| Accountable Executive | Appointed per Organization |
| Chief Pilot | Appointed per Organization |
| Contact | Per Organization |

#### 3.4.2 Operation Type

| Parameter | STSC-003 | STSC-004 |
|-----------|----------|----------|
| Operation Type | High Altitude VLOS | Low-Risk BVLOS |
| Visibility | VLOS maintained | BVLOS permitted |
| Max Altitude | 1000' AGL or the lower SFOC limit | 400' AGL |
| Population Density | Any (per ATC) | <25 people/km² |
| Purpose | SAR Support | SAR Support |

#### 3.4.3 Aircraft

| Parameter | DJI M30T | DJI Matrice 4TD |
|-----------|----------|-----------------|
| MTOM | 4.07 kg | 2.09 kg |
| Characteristic Dimension | 0.67 m (diagonal) | 0.62 m (diagonal) |
| Max Speed | 23 m/s (82 km/h) | 21 m/s (76 km/h) |
| Max Endurance | 41 minutes | 54 minutes |
| C2 Link Range | 15 km | 20 km |
| C2 Technology | OcuSync 3 Enterprise | O4 Enterprise |
| DAA Capability | ADS-B In (AirSense) | ADS-B In (AirSense) |

#### 3.4.4 Operating Area

| Parameter | Value |
|-----------|-------|
| Geographic Bounds | The Program region described in the Site Survey Master, Section 3 |
| Terrain | Mountainous, heavily forested, coastal inlets |
| Elevation Range | Sea level to 2,000m MSL |
| Population Density | 3.1 people/km² (census avg excl. municipalities) |
| Airspace | Class G (Uncontrolled) with Class E above 700' AGL in some areas |

#### 3.4.5 Operational Volume Definition

| Component | STSC-003 | STSC-004 |
|-----------|----------|----------|
| Flight Geography Lateral | Per mission plan | Per mission plan |
| Flight Geography Vertical | Up to 1000' AGL or the lower SFOC limit | Up to 400' AGL |
| Contingency Volume Lateral | 50m buffer | 50m buffer |
| Contingency Volume Vertical | 100' above/below | 50' above/below |
| Ground Risk Buffer | 30m (1:1 glide) | 50m |

### 3.5 Ground Risk Assessment

#### 3.5.1 Intrinsic GRC Determination (SORA v2.5, Table 2)

Both Program aircraft fall in the 1 m maximum characteristic dimension, 25 m/s maximum speed column of the SORA v2.5 iGRC table.

**Low-Risk BVLOS (Division VI / STSC-004):**

| Factor | Assessment | Value |
|--------|------------|-------|
| Max UA Dimension / Speed | 1 m class, max speed 23 m/s | 1 m / 25 m/s column |
| Operating Environment | BVLOS over sparsely populated area (more than 5, up to 25 people/km²) | Under 50 people/km² band |
| Intrinsic GRC | Per SORA v2.5 Table 2 | **iGRC 3** |

**STSC-003 (High Altitude VLOS):**

| Factor | Assessment | Value |
|--------|------------|-------|
| Max UA Dimension / Speed | 1 m class, max speed 23 m/s | 1 m / 25 m/s column |
| Operating Environment | VLOS over remote terrain, fewer than 5 people/km² | Under 5 people/km² band |
| Intrinsic GRC | Per SORA v2.5 Table 2 | **iGRC 2** |

#### 3.5.2 M1(C) Mitigation - Ground Observation (Tactical)

Per SORA v2.5 Table 5, tactical ground observation at low robustness provides a -1 GRC reduction. The Program's SAR ground presence provides this observation:

| Criterion | SORA Requirement | Program Implementation | Evidence |
|-----------|------------------|------------------------|----------|
| Observation Method | Ground area observed for uninvolved persons | SAR perimeter and ground teams in operating area | SOP Operations Manual 11 (Advanced Procedures) |
| Coordination | Ground team aware | Briefed at SAR task | Checklist People & Equipment Manual 1 (Roles and Responsibilities) |
| Communication | Method to notify crew | Radio comms required | Operations Manual 8 (Communications) |
| Verification | Confirmed before flight | PIC verification | the pre-flight checklist (Operations Manual 12) |
| Abort Criteria | Clear NO-GO conditions | Any unauthorized entry = abort | Safety Manual 2 (Emergency Procedures) |

> **M1(C) Robustness Level: LOW - Reduction Applied: -1 to GRC**
>
> Where ground observation cannot be maintained, M1(B) operational restrictions (medium robustness, -1) may be substantiated instead per SORA v2.5 Annex B.

#### 3.5.3 M2 Mitigation - Effects of UA Impact Dynamics

M2 (medium -1, high -2 per SORA v2.5 Table 5) is NOT APPLIED for the following documented reasons:
- Aircraft not equipped with parachute recovery systems
- Standard construction does not meet the impact dynamics criteria of Annex B
- Final GRC after M1(C) already achieves the SAIL II target
- Operating areas verified sparsely populated or remote, reducing exposure

> **M2 Reduction Applied: 0**

#### 3.5.4 Final GRC Determination

| Scenario | Intrinsic GRC | M1(C) | M2 | Final GRC |
|----------|---------------|-------|----|-----------|
| STSC-003 (High Alt VLOS) | 2 | -1 | 0 | **GRC 1** |
| Low-Risk BVLOS (Division VI / STSC-004) | 3 | -1 | 0 | **GRC 2** |

### 3.6 Air Risk Assessment

#### 3.6.1 Initial ARC Determination

**STSC-004 (BVLOS):**

| Factor | Assessment |
|--------|------------|
| Airspace Classification | Class G (Uncontrolled) |
| Altitude | Below 400' AGL |
| Proximity to Airports | >5 NM from aerodromes |
| Traffic Density | Very Low (wilderness area) |
| **Initial ARC** | **ARC-b** |

**STSC-003 (High Altitude):**

| Factor | Assessment |
|--------|------------|
| Airspace Classification | Class G transitioning to E above 700' AGL |
| Altitude | Up to 1000' AGL or the lower SFOC limit |
| Proximity to Airports | Requires ATC coordination |
| Traffic Density | Low-Moderate (potential VFR traffic) |
| **Initial ARC** | **ARC-c** |

#### 3.6.2 Strategic Mitigations & TMPR

| Mitigation | Description | Implementation |
|------------|-------------|----------------|
| Airspace Avoidance | Stay >2 NM from controlled airspace boundaries | NAV Drone planning tool |
| Altitude Restriction | STSC-004: Max 400' AGL | Controller limit set |
| Time Restriction | Avoid peak VFR traffic (10:00-16:00 clear days) | Mission planning |
| ATS Coordination | STSC-003: coordination per SFOC conditions | Operations Manual 5 (Operating Authority) procedure |
| Electronic Conspicuity | ADS-B In awareness | AirSense enabled |


**ARC Reduction for VLOS Operations (SORA v2.5, Step 5):** For STSC-003, the operation is VLOS with the pilot and visual observers assessing airspace activity before and during flight. Per SORA v2.5 Section 4.5.4 this strategic mitigation reduces the initial ARC by one class: initial ARC-c becomes **residual ARC-b**. For BVLOS operations the initial ARC-b is retained as the residual ARC.

#### 3.6.3 TMPR and SAIL Determination

| Scenario | Final GRC | Residual ARC | TMPR (SORA v2.5 Table 6) | SAIL (Table 7) |
|----------|-----------|--------------|--------------------------|----------------|
| STSC-003 (High Alt) | GRC 1 | ARC-b (reduced from ARC-c, VLOS) | Low | **SAIL II** |
| Low-Risk BVLOS (Division VI / STSC-004) | GRC 2 | ARC-b | Low | **SAIL II** |

The Low TMPR for BVLOS is satisfied by visual observer detect and avoid conducted in accordance with Standard 923 and AC 903-001 Appendix B, which also satisfies CAR 901.95(2) in lieu of a Standard 922.10 DAA declaration.

### 3.7 Adjacent Area/Airspace Assessment

#### 3.7.1 Adjacent Airspace

| Adjacent Area | Distance | Mitigation |
|---------------|----------|------------|
| CYSE (Squamish) | ~3 NM | Coordinate if within 5 NM, avoid traffic pattern |
| CYVR (Vancouver) | ~35 NM | Class C boundary well clear |
| Helicopter Routes | Variable | Monitor 126.7, yield to all manned aircraft |
| Float Plane Areas | Various inlets | Visual scan, avoid approach paths |

#### 3.7.2 Adjacent Ground Areas

| Area | Classification | Risk | Buffer |
|------|----------------|------|--------|
| Corridor municipalities (Squamish, Whistler, Pemberton) | Populated | Higher | No SFOC flights over built-up areas; Basic and Advanced flights under the pilot certificate |
| Highway 99 | Linear infrastructure | Moderate | 100m minimum lateral |
| BC Rail Corridor | Linear infrastructure | Low | 50m minimum lateral |
| Wilderness Areas | Sparsely populated | Low | Standard GRB applies |


#### 3.7.3 Containment Requirements (SORA v2.5, Step 8)

The adjacent area lateral limit is the distance flown in 3 minutes at maximum speed, with a 5 km minimum: at 23 m/s this is approximately 4.1 km, so **5 km** is applied. For a 1 m class UA at SAIL II (SORA v2.5 Table 8), containment robustness is **LOW** provided the following operational limits are respected:

| Operational Limit | Program Assessment |
|-------------------|--------------------|
| Adjacent area average population density under 50,000 people/km² | Sea to Sky adjacent areas are far below this limit |
| No outdoor assemblies over 40,000 people within 1 km of the operational volume | Verified during site survey for each mission |

Low robustness containment is met by the operational volume definition (flight geography, contingency volume, and 1:1 ground risk buffer per CAR 900.01), pre-programmed lost link and RTH behavior, and the emergency procedures of Section 2.

### 3.8 OSO Compliance Summary (SORA v2.5, SAIL II)

Per SORA v2.5 Table 14, the following robustness levels apply at SAIL II. L = low, M = medium, NR = not required to be shown to the authority.

| OSO | Objective | SAIL II Level | Program Compliance |
|-----|-----------|---------------|--------------------|
| OSO#01 | Operator is competent and/or proven | L | RPOC held; this manual suite |
| OSO#02 | UAS manufactured by competent entity | NR | DJI; Standard 922 declarations |
| OSO#03 | UAS maintained by competent entity | L | Maintenance Control Manual (Forms Manual) |
| OSO#04 | UAS designed to airworthiness design standards | NR | - |
| OSO#05 | UAS designed considering system safety and reliability | NR | - |
| OSO#06 | C3 link characteristics appropriate | L | OcuSync; C2 link margin checks |
| OSO#07 | Conformity check of the UAS configuration | L | Pre-flight inspection, firmware management |
| OSO#08 | Operational procedures defined, validated and adhered to | M | Operations Manual, checklists, QA audits |
| OSO#09 | Remote crew trained and current | L | Training Manual; recency per CAR 901.91 |
| OSO#13 | External services supporting UAS operations adequate | L | NAV Drone, weather services, FIC |
| OSO#16 | Multi crew coordination | L | Crew briefing procedures, Operations Manual 8 (Communications) |
| OSO#17 | Remote crew fit to operate | L | CAR 901.19; fitness policy (Training Manual 2) |
| OSO#18 | Automatic protection of the flight envelope | NR | - |
| OSO#19 | Safe recovery from human error | NR | - |
| OSO#20 | Human machine interface evaluation | L | DJI Pilot 2 familiarization training |
| OSO#23 | Environmental conditions defined, measurable, adhered to | L | Weather minimums (Operations Manual 10) |
| OSO#24 | UAS designed for adverse environmental conditions | NR | IP54/IP55 rated aircraft (exceeds NR) |

**Status: COMPLIANT at SAIL II.** Compliance evidence is maintained across this manual suite, which together with this section constitutes the Comprehensive Safety Portfolio (SORA v2.5, Step 10).

### 3.9 Final Risk Statement

#### 3.9.1 Residual Risk Assessment

| Risk Category | Initial | After Mitigation | Residual |
|---------------|---------|------------------|----------|
| Ground Collision - Third Party | Moderate | Low (M1 controlled area) | Acceptable |
| Ground Collision - Property | Low | Very Low | Acceptable |
| Mid-Air Collision | Low | Very Low (DAA + procedures) | Acceptable |
| Airspace Infringement | Moderate | Low (ATC coordination) | Acceptable |

#### 3.9.2 Risk Acceptance Statement

> Based on the comprehensive SORA analysis documented herein, the Accountable Executive accepts that the residual risk of Program RPAS operations under STSC-003 and STSC-004 is **AS LOW AS REASONABLY PRACTICABLE (ALARP)** and **ACCEPTABLE** within the risk tolerance for Search and Rescue support operations.

#### 3.9.3 Conditions for Risk Acceptance

- Strict adherence to operational procedures in Operations Manual 5 (Operating Authority)
- All flights conducted within Standard Scenario conditions
- Only eligible aircraft used, per Operations Manual Section 4.1 (registered, declared where required, serviceable, within the assessed mass and speed class, and crew type-qualified)
- Maintenance conducted per Forms & Maintenance Manual 1 (Maintenance Control)
- All crew qualified per the Training Manual
- SMS actively monitored per Safety Manual (Safety Management System)

### 3.10 STSC-003 Specific Assessment

> STSC-003 operations are available only where the Organization holds a valid SFOC authorizing them (see Operations Manual Section 5).

| Parameter | STSC-003 Requirement | the Program Compliance |
|-----------|---------------------|-----------------|
| Altitude | Above 400' AGL up to 1000' AGL, or the lower limit set by the SFOC or by nearby controlled airspace | Controller limited |
| Visibility | VLOS maintained | Enhanced VOs for altitude |
| ATS Coordination | Any the SFOC requires | Operations Manual 5.4.2 |
| Airspace | Uncontrolled only; at least 2 NM horizontally and 1500 ft vertically from controlled airspace | Operations Manual 5.4.1; Site Survey Master 7 |
| DAA | See and avoid maintained | VHF + ADS-B In + visual |

**Additional Mitigations for High Altitude:**
- Enhanced Visual Observers positioned for altitude coverage
- VHF radio monitoring of appropriate frequencies
- Prior coordination with ATC (Vancouver Centre or Kamloops FIC)
- Real-time altitude monitoring via telemetry
- Immediate descent capability on traffic alert

---

### 3.11 Risk Assessment: Payload Delivery with Medium RPA

> **STATUS: PROVISIONAL.** Payload delivery is documented but not yet authorized for operational use. See Operations Manual Section 13.

#### 3.11.1 Scope and Relationship to Section 3

Sections 3.1 to 3.10 assess Program operations conducted with small RPA in the 1 m, 25 m/s class. **Those assessments do not extend to medium RPA.** A FlyCart-class aircraft differs in characteristic dimension and mass by enough to change the intrinsic ground risk, the containment requirement, and potentially the SAIL. This Section is a separate SORA 2.5 assessment for payload delivery and is read alongside, not in place of, Section 3.

#### 3.11.2 Step 1: Operational Description

| Element | Description |
|---------|-------------|
| Operation | Carriage and release of supplies or equipment to a subject or team during a SAR tasking |
| Aircraft | Medium RPA, reference types DJI FlyCart 30 and FlyCart 100 (Operations Manual 13.2) |
| Environment | Sea to Sky corridor backcountry and alpine; remote to lightly populated terrain; municipalities excluded |
| Altitude | 400 ft AGL maximum |
| Visual | VLOS under Division V, or BVLOS under Division VI at least 1 km from any populated area |
| Airspace | Uncontrolled (Class G) |
| Operational volume | Flight geography plus contingency volume plus ground risk buffer per CAR 900.01, buffer at least 1:1 with planned maximum altitude |

#### 3.11.3 Step 2: Intrinsic Ground Risk Class

SORA 2.5 Table 2 is entered on maximum characteristic dimension (for a multi-rotor, the maximum distance between blade tips) and maximum speed, taking the leftmost column matching both.

| Aircraft | Max dimension | Max speed | Column |
|----------|---------------|-----------|--------|
| DJI FlyCart 30 | Approximately 2.8 m unfolded | 20 m/s | **3 m / 35 m/s** |
| DJI FlyCart 100 | Approximately 3.9 m tip to tip | 20 m/s | **8 m / 75 m/s** by the default method (see 3.11.9) |

Intrinsic GRC from Table 2, 3 m column:

| Population density in the iGRC footprint | iGRC (3 m column) |
|------------------------------------------|-------------------|
| Controlled ground area | 1 |
| Fewer than 5 people/km² (remote) | **3** |
| Fewer than 50 people/km² (lightly populated) | **4** |
| Fewer than 500 people/km² | 5 |

Program planning cases: remote alpine and backcountry delivery, the expected majority of taskings, gives **iGRC 3**; lightly populated valley terrain outside municipalities gives **iGRC 4**.

#### 3.11.4 Step 3: Final GRC

Mitigations are applied in the numerical sequence of SORA 2.5 Table 5.

**M1(A) sheltering: NOT APPLIED.** The credit requires that the aircraft would not be expected to penetrate a standard dwelling. A 95 kg to 150 kg aircraft would.

**M1(B) operational restrictions: NOT APPLIED** as a primary claim, though the restriction to SAR taskings in remote terrain would support it if substantiated to medium robustness under Annex B.

**M1(C) ground observation, low robustness, minus 1: APPLIED.** As in 3.5.2, SAR ground presence provides observation with radio communication to the crew and clear abort criteria. For delivery the case is stronger than for search, because the delivery site is attended by a ground party who confirms it is clear before release.

**M2 effects of impact dynamics reduced, medium robustness, minus 1: APPLIED, subject to evidence.** Both reference types carry an integrated parachute designed to deploy at low altitude at maximum takeoff weight. Claiming it at medium robustness requires the evidence set out in SORA Annex B: manufacturer data on deployment envelope and descent rate, evidence the system is installed and serviceable, and parachute inspection and repack in the maintenance program. **If that evidence is not assembled, M2 is not claimed and the final GRC is one higher throughout.**

Where a mitigation changes descent behaviour, the ground risk buffer is re-evaluated. A parachute descent has a different, wind-dependent footprint; the buffer is sized on the manufacturer's descent rate and the wind limit for the day, and never smaller than the 1:1 minimum required by CAR 900.01.

| Scenario | iGRC | M1(C) | M2 | Final GRC |
|----------|------|-------|----|-----------|
| Remote terrain, fewer than 5 people/km², parachute evidence in place | 3 | -1 | -1 | **1** |
| Remote terrain, fewer than 5 people/km², no M2 claim | 3 | -1 | 0 | **2** |
| Lightly populated, fewer than 50 people/km², parachute evidence in place | 4 | -1 | -1 | **2** |
| Lightly populated, fewer than 50 people/km², no M2 claim | 4 | -1 | 0 | **3** |

#### 3.11.5 Steps 4 and 5: Air Risk

Uncontrolled, non-airport, rural, below 400 ft AGL gives an **initial ARC-b** as in 3.6. For VLOS delivery the strategic mitigation of SORA 2.5 Section 4.5.4 would reduce the ARC by one class, but cannot reduce it to ARC-a. The **residual ARC is ARC-b** for both VLOS and BVLOS delivery.

#### 3.11.6 Step 6: TMPR

From SORA 2.5 Table 6, residual ARC-b gives a **Low TMPR at low robustness**. For VLOS delivery this is satisfied by the see-and-avoid deconfliction scheme with visual observers, noting the Annex D caveat that an observer is not assumed to detect traffic beyond 2 NM. For BVLOS delivery it is satisfied by visual observer detect and avoid per Standard 923, which also satisfies CAR 901.95(2) in lieu of a Standard 922.10 declaration.

#### 3.11.7 Step 7: SAIL

From SORA 2.5 Table 7, final GRC against residual ARC-b:

| Scenario | Final GRC | Residual ARC | **SAIL** |
|----------|-----------|--------------|----------|
| Remote terrain, M2 claimed | 1 | b | **II** |
| Remote terrain, no M2 | 2 | b | **II** |
| Lightly populated, M2 claimed | 2 | b | **II** |
| Lightly populated, no M2 | 3 | b | **II** |

All four cases reach **SAIL II**, so the OSO set of Section 3.8 carries across unchanged. The margin should not be taken for granted: terrain in the fewer than 5,000 people/km² band, which describes the edges of the corridor communities, would give a final GRC of 4 and **SAIL III**. The SAIL II result depends on operating in genuinely remote terrain.

#### 3.11.8 Step 8: Containment

Adjacent area lateral limit: distance flown in 3 minutes at maximum speed. At 20 m/s this is 3.6 km, less than the 5 km minimum, so **5 km applies**.

Sheltering is not assumed applicable for the adjacent area, for the same reason M1(A) is not claimed. SORA 2.5 Table 10 (3 m UA without shelter assumption) applies:

| Adjacent area average population density | Assemblies within 1 km | Containment at SAIL II |
|------------------------------------------|------------------------|------------------------|
| No upper limit | More than 400k | Out of scope |
| Fewer than 50,000 people/km² | 40k to 400k | High |
| Fewer than 5,000 people/km² | Fewer than 40k | Medium |
| Fewer than 500 people/km² | Fewer than 40k | **Low** |

Sea to Sky adjacent areas relevant to backcountry delivery are far below 500 people/km² on average, and outdoor assemblies of 40,000 people do not occur within 1 km of the areas contemplated. **Containment robustness: LOW**, subject to these operational limits being verified during the site survey for each mission:

| Operational limit | Basis |
|-------------------|-------|
| Adjacent area average population density below 500 people/km² | Table 10 column selected |
| No outdoor assembly exceeding 40,000 people within 1 km of the operational volume | Table 10 column selected |

Low robustness containment is met by the operational volume definition, pre-programmed lost link and return behaviour, the parachute where fitted, and the emergency procedures of Section 2 as extended by 3.11.10.

#### 3.11.9 The FlyCart 100 Exception

By the default method the FlyCart 100, at approximately 3.9 m between blade tips, does not fit the 3 m column and falls into the **8 m column**, which raises the intrinsic GRC by one across every density band and changes containment to Table 11, where SAIL II containment is Low only below 50 people/km², Medium below 500, and High below 5,000.

This is conservative in a way SORA anticipates. The 8 m column assumes a maximum speed of 75 m/s; the FlyCart 100 flies at 20 m/s, so the impact energy driving the column assignment is substantially overstated. SORA 2.5 Section 4.2.4 provides for this under "Non-typical cases", allowing the iGRC to be calculated using the model in Annex F Section 1.8 and the column matching actual risk to be selected.

**Recommendation:** if the FlyCart 100 is adopted, run the Annex F Section 1.8 calculation rather than accepting the 8 m column, and present the result to Transport Canada. Until that calculation is done, plan FlyCart 100 operations on the conservative 8 m column figures.

#### 3.11.10 Emergency Procedures Specific to Payload Operations

| Situation | Immediate actions |
|-----------|-------------------|
| Load swing developing | Reduce speed; avoid control inputs that amplify the oscillation; confirm swing control active; if divergent, descend and land or set the load down at the nearest safe point |
| Winch cable entangled | Attempt controlled release per the manual; if the aircraft is endangered, use cut-cable protection, having first confirmed the area below is clear; ground the aircraft afterward pending inspection |
| Loss of link with a load aboard | Aircraft executes pre-programmed lost link behaviour; ground party and all crew clear the return path and the area beneath it; treat the load as a falling hazard until the aircraft is recovered |
| Parachute deployment | Announce; clear all persons from the descent footprint, which is wind-dependent and can be substantially displaced from the aircraft's position at deployment; treat aircraft and load as a single hazard until secured |
| Forced landing with cargo | Select the landing point for the combined mass; expect the aircraft not to be recoverable by hand; secure a cordon commensurate with a 95 kg to 150 kg aircraft |
| Any incident involving the aircraft | Cordon substantially larger than for small aircraft; batteries of this size present a significant thermal hazard if damaged; do not approach a damaged battery pack |

An occurrence involving a medium RPA meets the reporting criteria of CAR 901.49 on the same terms as any other aircraft, and operations cease until analysis and corrective action are complete.

---

## 4. Hazard Identification and Risk Assessment

### 4.1 Purpose

This section establishes the hazard identification and risk assessment procedures for Program RPAS operations, aligned with Safety Manual (Safety Management System) Pillar 2 and JARUS SORA methodology.

### 4.2 Risk Assessment Methodology

#### 4.2.1 SORA Framework Integration

The Program uses the JARUS SORA framework for systematic risk assessment:
- **Ground Risk Class (GRC):** Assessment of risk to persons on ground
- **Air Risk Class (ARC):** Assessment of mid-air collision risk
- **SAIL:** Combined Specific Assurance and Integrity Level

#### 4.2.2 Probability Definitions

| Level | Descriptor | Definition | Frequency |
|-------|------------|------------|-----------|
| 5 | Frequent | Likely to occur many times | >1 per 100 flights |
| 4 | Probable | Likely to occur sometimes | 1 per 100-1000 flights |
| 3 | Remote | Unlikely but possible | 1 per 1000-10,000 flights |
| 2 | Improbable | Very unlikely | 1 per 10,000-100,000 flights |
| 1 | Extremely Improbable | Almost inconceivable | <1 per 100,000 flights |

#### 4.2.3 Severity Definitions

| Level | Descriptor | People | Equipment | Operations |
|-------|------------|--------|-----------|------------|
| 5 | Catastrophic | Multiple fatalities | Aircraft destroyed | Ops terminated |
| 4 | Hazardous | Serious injury/fatality | Major damage | Major disruption |
| 3 | Major | Injury requiring medical | Substantial damage | Significant impact |
| 2 | Minor | Minor injury | Minor damage | Some impact |
| 1 | Negligible | No injury | Negligible damage | Little impact |

### 4.3 Program RPAS Hazard Register

#### 4.3.1 Technical Hazards

| ID | Hazard | Controls | P | S | Initial | Resid. | Notes |
|----|--------|----------|---|---|---------|--------|-------|
| T01 | Fly-away | RTH failsafe, geofence, pilot intervention | 2 | 4 | Medium | Low | GPS/IMU or C2 loss |
| T02 | Battery failure | Pre-flight checks, battery management, fire bag | 2 | 4 | Medium | Low | Cell damage, thermal event |
| T03 | Propulsion failure | Redundant motors, pre-flight inspection | 2 | 3 | Medium | Low | Motor/ESC failure |
| T04 | GPS failure | ATTI mode training, RTH procedure | 3 | 3 | Medium | Low | Signal loss, interference |
| T05 | C2 link loss | Link loss procedure, RTH activation | 3 | 3 | Medium | Low | Range exceeded |
| T06 | Sensor failure | Pre-flight checks, mission abort if critical | 3 | 2 | Medium | Low | Camera/gimbal malfunction |
| T07 | Firmware error | Firmware currency, manufacturer updates | 1 | 4 | Medium | Low | Software bug |

#### 4.3.2 Operational Hazards

| ID | Hazard | Controls | P | S | Initial | Resid. | Notes |
|----|--------|----------|---|---|---------|--------|-------|
| O01 | Mid-air collision | ADS-B In, VOs, see-and-avoid, ATC coord | 2 | 5 | High | Medium | Traffic conflict |
| O02 | CFIT | Terrain awareness, altitude verification | 2 | 3 | Medium | Low | Poor SA |
| O03 | Lost link at range | Range planning, link monitoring | 3 | 2 | Medium | Low | C2 exceeded |
| O04 | Airspace infringement | Geofencing, altitude limits, training | 2 | 3 | Medium | Low | Planning error |
| O05 | Third party injury | M1 controlled area, population avoidance | 2 | 5 | High | Medium | Ground impact |
| O06 | Property damage | Site survey, controlled area | 2 | 2 | Low | Low | Crash/collision |

#### 4.3.3 Environmental Hazards

| ID | Hazard | Controls | P | S | Initial | Resid. | Notes |
|----|--------|----------|---|---|---------|--------|-------|
| E01 | Wind exceedance | Weather monitoring, wind limits | 3 | 3 | Medium | Low | Weather change |
| E02 | Precipitation | IP rating limits, weather briefing | 3 | 2 | Medium | Low | Rain/snow |
| E03 | Icing | Temperature limits, icing avoidance | 2 | 3 | Medium | Low | Cold/moisture |
| E04 | Visibility loss | Visibility minimums, abort criteria | 3 | 3 | Medium | Low | Fog, smoke, dust |
| E05 | Wildlife strike | Wildlife awareness, evasive action | 2 | 3 | Medium | Low | Birds, eagles |
| E06 | EMI interference | Site survey, EMI avoidance | 2 | 3 | Medium | Low | Power lines, transmitters |

#### 4.3.4 Human Factors Hazards

| ID | Hazard | Controls | P | S | Initial | Resid. | Notes |
|----|--------|----------|---|---|---------|--------|-------|
| H01 | Pilot incapacitation | Fitness for duty, crew pairing | 1 | 4 | Medium | Low | Medical event |
| H02 | Fatigue | Duty limits, rest requirements | 3 | 2 | Medium | Low | Extended ops |
| H03 | Distraction | CRM, task focus | 3 | 3 | Medium | Low | SAR scene, comms |
| H04 | Inadequate training | Training program, recurrency | 2 | 3 | Medium | Low | Skills gap |
| H05 | Complacency | SOP compliance, verification | 3 | 2 | Medium | Low | Routine ops |

### 4.4 Risk Treatment

#### 4.4.1 Risk Treatment Options

| Risk Level | Treatment | Authority |
|------------|-----------|-----------|
| Extreme | Eliminate or avoid - operation not permitted | Accountable Executive |
| High | Reduce to Medium or lower before operation | Chief Pilot |
| Medium | Implement additional controls, monitor | PIC |
| Low | Accept, maintain existing controls | PIC |

#### 4.4.2 Hierarchy of Controls

1. **Elimination:** Remove the hazard entirely
2. **Substitution:** Replace with less hazardous alternative
3. **Engineering:** Physical safeguards (geofencing, failsafes)
4. **Administrative:** Procedures, training, SOPs
5. **PPE:** Personal protective measures (last resort)

### 4.5 Population Density Analysis

| Area | Population | Area (km²) | Density | Classification |
|------|------------|------------|---------|----------------|
| Squamish Municipality | 23,000 | 104 | 221/km² | Populated: built-up areas excluded for SFOC flights |
| Whistler Municipality | 13,000 | 161 | 81/km² | Populated: built-up areas excluded for SFOC flights |
| Village of Pemberton and environs | 3,400 | 49 | 69/km² | Populated: built-up areas excluded for SFOC flights |
| Squamish, Cheakamus and Lillooet watersheds | <500 | 1,200 | <0.5/km² | Sparsely Populated - Approved |
| Sea to Sky backcountry and alpine | <200 | 800 | <0.25/km² | Sparsely Populated - Approved |

Built-up areas are excluded for flights under an SFOC. A built-up area is anywhere with infrastructure, housing, encampments, parking or anything else that indicates people or infrastructure at risk who are not part of the operation. Basic and Advanced flights are made in built-up areas under the pilot's certificate and its distance rules.
| Coastal Inlets | <100 | 400 | <0.25/km² | Sparsely Populated - Approved |

*Data source: Statistics Canada Census 2021, BC Stats, local knowledge.*

### 4.6 Reactive Risk Management (Incident-Based)

All incidents reported via Section 6 (Incident Reporting) are analyzed to determine root cause and implement corrective actions. This reactive process ensures learning from events that have already occurred.

#### 4.6.1 Root Cause Analysis Process

| Step | Action | Responsible | Timeline |
|------|--------|-------------|----------|
| 1 | **RECEIVE** incident report via Section 6 procedures | Safety Manager | Upon receipt |
| 2 | **CLASSIFY** incident severity using Section 4.2.3 definitions | Safety Manager | Within 24 hours |
| 3 | **INVESTIGATE** using 5-Why methodology or Fishbone analysis | Safety Manager + PIC | Within 7 days |
| 4 | **DETERMINE** root cause category (see below) | Safety Manager | Within 7 days |
| 5 | **ASSIGN** corrective action with timeline and owner | Safety Manager | Within 7 days |
| 6 | **IMPLEMENT** corrective action | Action Owner | Per assigned timeline |
| 7 | **VERIFY** effectiveness of corrective action | Safety Manager | 30 days post-implementation |
| 8 | **CLOSE** incident with documented resolution | Accountable Executive | Upon verification |

#### 4.6.2 Root Cause Categories

| Category | Examples | Typical Corrective Actions |
|----------|----------|---------------------------|
| Lack of Training | Pilot unfamiliar with procedure, skill gap | Additional training, curriculum update |
| Equipment Failure | Mechanical defect, battery failure, sensor malfunction | Maintenance procedure update, equipment replacement |
| Procedural Gap | SOP unclear, procedure missing, checklist incomplete | SOP revision, new procedure development |
| Human Factors | Fatigue, distraction, complacency, communication failure | CRM training, duty limit enforcement, briefing improvements |
| Environmental | Weather exceeded limits, unexpected conditions | Weather assessment procedure update, limit revision |
| Design Deficiency | Aircraft limitation, software bug | Manufacturer notification, operational limitation |

#### 4.6.3 Investigation Documentation

All investigations must document:
- Incident description and timeline
- Environmental conditions at time of occurrence
- Equipment involved (serial numbers, firmware versions)
- Personnel involved
- Evidence collected (flight logs, video, witness statements)
- Root cause determination with supporting rationale
- Corrective actions with owners and deadlines
- Safety Manager and AE sign-off

### 4.7 Proactive Risk Management (The Hazard Registry)

The Program maintains a Master Hazard Registry to proactively identify and manage hazards before they cause incidents. This aligns with SMS Pillar 2 (Safety Risk Management) and COR Element 2 (Hazard Identification).

#### 4.7.1 Hazard Registry Structure

The Master Hazard Registry (maintained in Excel/Database) contains:

| Field | Description | Example |
|-------|-------------|---------|
| Hazard ID | Unique identifier | T01, O03, E05 |
| Identified Hazard | Clear description of the hazard | "Cold Weather Battery Failure" |
| Source | How hazard was identified | Incident, inspection, training, manufacturer notice |
| Date Identified | When hazard was entered | 2026-03-01 |
| Category | Technical, Operational, Environmental, Human Factors | Technical |
| Likelihood | Probability rating (1-5) | 3 |
| Severity | Severity rating (1-5) | 4 |
| Initial Risk | Pre-mitigation risk level | High |
| Mitigation | Control measures implemented | "Battery warmers required <5°C, pre-flight temp check" |
| Residual Risk | Post-mitigation risk level | Medium |
| Status | Open, In Progress, Closed, Monitoring | Monitoring |
| Owner | Person responsible for hazard management | Chief Pilot |
| Review Date | Next scheduled review | 2027-03-01 |

#### 4.7.2 Hazard Identification Sources

Hazards are identified through multiple channels:

| Source | Mechanism | Frequency |
|--------|-----------|-----------|
| Incident Reports | Reactive - post-event | Continuous |
| Safety Observations | Crew safety reports | Continuous |
| Training Events | Observed during training | Per session |
| Inspections | Pre/post-flight, maintenance | Per flight/interval |
| Manufacturer Notices | DJI safety bulletins, firmware notes | As issued |
| Regulatory Updates | Transport Canada, JARUS | As published |
| Industry Events | Other operators, BCSARA network | As learned |
| Operational Changes | New equipment, procedures, areas | Per change |

#### 4.7.3 Hazard Registry Workflow

```
IDENTIFY → ASSESS → MITIGATE → DOCUMENT → MONITOR → REVIEW
```

**Step 1 - IDENTIFY:** Any crew member may submit a hazard identification via the Safety Report form or direct communication to Safety Manager.

**Step 2 - ASSESS:** Safety Manager assesses likelihood and severity using Section 4.2.2 and 4.2.3 definitions, calculates initial risk level using Section 1.3.1 Risk Matrix.

**Step 3 - MITIGATE:** Develop control measures using Hierarchy of Controls (Section 4.4.2). For High/Extreme risks, obtain AE approval before proceeding.

**Step 4 - DOCUMENT:** Enter hazard into Master Registry with all required fields. Update relevant SOPs, checklists, or training materials.

**Step 5 - MONITOR:** Track effectiveness of controls through SPIs (Section 1.4.1), incident reports, and crew feedback.

**Step 6 - REVIEW:** Annual review of all hazards, or immediate review following any related incident.

### 4.8 Change Management Process

Before any significant change to RPAS operations, a Change Risk Assessment must be conducted to identify and mitigate new risks introduced by the change.

#### 4.8.1 Change Triggers

Change management is mandatory when:

| Trigger Category | Examples |
|------------------|----------|
| **New Equipment** | New aircraft type, new payload, new controller, new software |
| **New Operations** | BVLOS expansion, night operations, new geographic area |
| **New Regulations** | Transport Canada updates, SFOC changes, airspace changes |
| **New Personnel** | New role responsibilities, organizational changes |
| **Modified Procedures** | SOP revisions, checklist changes, training updates |
| **Infrastructure Changes** | New charging equipment, storage facilities, transport vehicles |

#### 4.8.2 Change Risk Assessment Process

| Step | Action | Responsible | Documentation |
|------|--------|-------------|---------------|
| 1 | **IDENTIFY** the change and its scope | Initiator | Change Request Form |
| 2 | **ASSESS** potential impacts on current operations | Operations Manager | Impact Assessment |
| 3 | **IDENTIFY** new hazards introduced by the change | Safety Manager | Hazard Identification |
| 4 | **EVALUATE** risk using Section 4.2 methodology | Safety Manager | Risk Assessment |
| 5 | **DEVELOP** mitigations for identified risks | Operations Manager | Mitigation Plan |
| 6 | **APPROVE** change per risk acceptance authority (Section 1.3.2) | Per risk level | Approval Record |
| 7 | **IMPLEMENT** change with appropriate training/communication | Operations Manager | Implementation Record |
| 8 | **MONITOR** effectiveness post-implementation | Safety Manager | Monitoring Report |
| 9 | **UPDATE** Hazard Registry with any new hazards | Safety Manager | Registry Update |

#### 4.8.3 Change Assessment Questions

The Change Risk Assessment must address:

1. **What is changing?** Clear description of the proposed change
2. **Why is the change needed?** Operational, regulatory, or safety driver
3. **What could go wrong?** Identification of potential failure modes
4. **How likely is failure?** Probability assessment
5. **What are the consequences?** Severity assessment
6. **Are current SOPs sufficient?** Gap analysis
7. **What additional controls are needed?** Mitigation development
8. **Who needs to know?** Communication plan
9. **Who needs training?** Training requirements
10. **How will effectiveness be verified?** Monitoring plan

#### 4.8.4 Change Approval Authority

| Risk Level Introduced | Approval Authority | Additional Requirements |
|----------------------|-------------------|------------------------|
| Low | Chief Pilot | Document decision |
| Medium | Chief Pilot + Safety Manager | Risk assessment documented |
| High | Accountable Executive | Full change package, board notification if required |
| Extreme | Not Approved | Change not permitted without significant redesign |

### 4.9 Hazard Register Maintenance

- **Review frequency:** Annual or after any incident
- **Update triggers:** New operations, equipment changes, incidents
- **Responsible:** Chief Pilot with SMS Manager oversight
- **Approval:** Accountable Executive for new High/Extreme risks
- **Retention:** Hazard Registry records retained for minimum 5 years
- **Audit:** Internal audit of Hazard Registry annually per Section 1.4.3

#### 4.9.1 Hazard Status Definitions

| Status | Definition | Action Required |
|--------|------------|-----------------|
| **Open** | Newly identified, awaiting assessment | Complete assessment within 7 days |
| **In Progress** | Mitigations being developed/implemented | Complete implementation per timeline |
| **Closed** | Risk reduced to acceptable level, controls verified | Annual review only |
| **Monitoring** | Controls in place, ongoing monitoring required | Track SPIs, review quarterly |
| **Archived** | No longer applicable (equipment retired, procedure eliminated) | Retain record, no active management |

---

## 5. Detect and Avoid

### 5.1 Purpose

To establish the procedures for collision avoidance and separation planning. This policy ensures compliance with Canadian Aviation Regulations (CARs) 901.17 and 901.18, ensuring that Program RPAS operations do not create a collision hazard with manned aircraft, other RPAS, or ground obstacles.

### 5.2 Right of Way and General Separation

- **Yielding:** In accordance with CAR 901.17, the RPAS pilot shall give way to all power-driven heavier-than-air aircraft, airships, gliders, and balloons
- **Proximity:** No pilot shall operate an RPAS at a distance that creates a risk of collision with another aircraft (CAR 901.18)
- **Operational Priority:** If a manned aircraft is detected entering the operational volume, the RPAS operation is secondary - the RPAS must yield immediately

### 5.3 Detection Methods

Crew members must employ a multi-layered approach to detecting hazards:

| Method | Description |
|--------|-------------|
| Visual Scanning | Continuous scanning of the airspace from takeoff to landing. Use the "Block Method" (systematic sector scanning) to identify threats. |
| Audible Scanning | Remain alert to auditory cues (engine noise/rotor slap) which often precede visual contact. |
| Radio Monitoring | A crew member holding a valid ROC-A shall monitor the appropriate local frequency (e.g., 126.7 MHz) to build a mental picture of local traffic. |
| Electronic Aids | Utilize ADS-B In to assist in detection. Electronic aids are supplemental and do not replace visual vigilance. |

### 5.4 Traffic Conflict Management

The Program categorizes airspace conflicts into tiers. Crew members must execute the following actions based on the threat level:

| Level | Definition | Mandatory Action |
|-------|------------|------------------|
| 1 | Planned Approach - Aircraft is known/expected and flight path is communicated | Ground the RPAS prior to arrival |
| 2 | Announced Entry - Aircraft enters area with radio communication/notice | Restrict RPAS to <400' AGL and maintain 1 km horizontal separation |
| 3 | Non-Threat - Unannounced aircraft detected; trajectory poses no risk | Continue operation; increase vigilance |
| 4 | Potential Conflict - Unannounced aircraft; trajectory may intersect | Return to Home (RTH) or Hover & Hold at safe altitude |
| 5 | Critical Threat - Unannounced aircraft; immediate collision risk | **EXECUTE DESCEND PROTOCOL IMMEDIATELY** |

### 5.5 Simultaneous Operations (SIMOPS)

When multiple Program RPAS are operating in the same airspace:

- **Briefing:** Pilots must coordinate prior to takeoff
- **Altitude Stratification:** e.g., Drone A at 40m, Drone B at 80m
- **Geographic Separation:** e.g., Drone A works North of the river, Drone B works South
- **Communication:** Pilots must maintain constant verbal communication regarding position and battery status
- **Staggered Logistics:** Takeoffs and landings should be staggered; emergency landings (low battery) take priority

### 5.6 Ground and Obstacle Avoidance

- **Site Survey:** A physical site survey must be conducted to identify wires, trees, and towers
- **Clearance:** Takeoff and Landing Zones (TO/ALZ) must be kept clear of non-essential personnel and vehicles
- **Geofencing:** Where possible, geofences should be set to prevent the RPAS from entering restricted airspace or high-risk ground areas

---

## 6. Incident and Accident Reporting

### 6.1 Purpose

To establish the protocols for documenting, investigating, and reporting RPAS occurrences. This policy ensures the Program complies with Canadian Aviation Regulations (CARs) 901.49 and Transportation Safety Board (TSB) requirements, while fostering a "Just Culture" focused on safety improvement rather than blame.

### 6.2 Immediate Cessation of Operations

In accordance with CAR 901.49(1), the Pilot in Command (PIC) must immediately cease all operations if any of the following occur:

| Trigger | Description |
|---------|-------------|
| Injury | Any injury to a person requiring medical attention |
| Contact | Unintended contact between the RPAS and any person |
| Damage | Unanticipated damage to the airframe, control station, payload, or C2 links that adversely affects flight characteristics |
| Excursion | The RPAS breaches its horizontal or vertical safety boundaries (geofence breach) |
| Collision | Any collision with, or risk of collision with, another aircraft |
| Fly-Away | The RPAS becomes uncontrollable or goes missing |
| Police/CADORS | Any incident requiring a police report or resulting in a CADORS entry |

### 6.3 Reporting Requirements

#### 6.3.1 Mandatory Reporting (Immediate)

> **The following incidents MUST be reported to Transport Canada:**

- Any injury to persons
- Any damage to property
- Collision or near-collision with manned aircraft
- Flyaway or loss of control
- Operations in prohibited airspace

#### 6.3.2 Internal Reporting (Within 24 Hours)

Report to Operations Manager:
- Equipment malfunctions
- Near-miss incidents
- Abnormal occurrences
- Airspace conflicts
- Any safety concerns

### 6.4 Reporting Matrix (External Agencies)

| Occurrence Type | Agency to Notify | Timeline | Contact |
|-----------------|------------------|----------|---------|
| Collision with Manned Aircraft | TSB & Transport Canada | Immediate | TSB: 1-819-994-3741 |
| Serious Injury (Person) | TSB | Immediate | TSB: 1-819-994-3741 |
| Accident Involving RPAS >25kg | TSB | Immediate | TSB: 1-819-994-3741 |
| Fly-Away into Controlled Airspace | NAV CANADA (ATC) | Immediate | Local ATC / FIR Shift Manager |
| SFOC Violation / Incident | Transport Canada | As per SFOC | Via Drone Management Portal or SFOC form |
| Minor Damage / Internal Error | the Program Internal Only | Within 24 hours | Internal Log |

### 6.5 Incident Report Form

#### Program RPAS INCIDENT REPORT

**Section 1 - Basic Information**

| Field | Information |
|-------|-------------|
| Report Date: | |
| Incident Date/Time: | |
| Location: | |
| Aircraft: | |
| Pilot in Command: | |
| Other Crew: | |
| Operation Type: | [ ] Training  [ ] SAR  [ ] Exercise  [ ] Other |
| Weather Conditions: | |
| Standard Scenario: | [ ] STSC-003  [ ] STSC-004  [ ] N/A |
| Incident Category: | [ ] Accident  [ ] Serious Incident  [ ] Occurrence |
| Injuries: | [ ] Yes  [ ] No  If yes, describe: |
| Property Damage: | [ ] Yes  [ ] No  If yes, describe: |

**Section 2 - Incident Description**

(Describe what happened, actions taken, outcome)

**Section 3 - Contributing Factors**

[ ] Human factors  [ ] Equipment  [ ] Environmental  [ ] Procedural  [ ] Other

**Section 4 - Immediate Actions Taken**

| Field | Information |
|-------|-------------|
| Reported By: | |
| Signature: | |
| Date: | |

### 6.6 Reporting Workflow

| Step | Action |
|------|--------|
| Step 1 | **Immediate Response:** Ensure safety of all personnel, secure scene and equipment, provide first aid if required, contact emergency services if needed |
| Step 2 | **Initial Notification (Within 1 hour):** Notify Operations Manager by phone. If serious, notify Accountable Executive |
| Step 3 | **Documentation (Within 24 hours):** Complete Incident Report Form, gather photos/video/logs, identify witnesses |
| Step 4 | **Submission:** Submit form to Operations Manager. Transport Canada submission if required |
| Step 5 | **Follow-up:** Participate in investigation, implement corrective actions |

### 6.7 Internal Investigation and Analysis

- **Requirement:** Before resuming operations with the involved equipment or crew, the PIC must conduct an analysis to determine the root cause (CAR 901.49(1)(b))
- **Corrective Action:** Specific measures must be implemented to prevent recurrence
- **Log Entry:** The incident must be logged in the Program records (AirData or Physical Log)

### 6.8 Investigation Form

#### RPAS Incident/Accident Investigation Form

**Section 1 - RPAS Information**

| Field | Information |
|-------|-------------|
| Type/Model: | |
| Registration #: | |
| Weight Category: | [ ] <250g  [ ] 250g-25kg  [ ] >25kg |

**Section 2 - Occurrence Details**

| Field | Information |
|-------|-------------|
| Date/Time: | |
| Location (Lat/Long): | |
| Pilot in Command: | |
| Visual Observer: | |
| SFOC Number (if applicable): | |

**Section 3 - Impact Assessment**

| Question | Response |
|----------|----------|
| Injuries? | [ ] No  [ ] Yes (Describe & Contact TSB) |
| Collision with Manned Aircraft? | [ ] No  [ ] Yes (Contact TSB) |
| Property Damage? | [ ] No  [ ] Yes (Describe below) |
| RPAS Damage? | [ ] Minor  [ ] Major/Destroyed |

**Section 4 - Narrative Description**

(Describe the sequence of events, weather conditions, and control inputs leading to the event)

**Section 5 - Root Cause Analysis**

(Why did this happen? e.g., Mechanical failure, Pilot error, Signal interference)

**Section 6 - Corrective Actions**

(What will be done to prevent recurrence?)

### 6.9 Record Keeping

- **Duration:** In compliance with CAR 901.49(2), records of the incident analysis and corrective actions must be retained for a minimum of 12 months from the date of creation
- **Availability:** These records must be made available to the Minister of Transport upon request

---

## 7. Quality Assurance Program

### 7.1 Introduction

This Quality Assurance Program (QAP) establishes a systematic approach to ensuring consistent quality in Program RPAS operations per CAR 901.217(1)(c).

### 7.2 Quality Policy

The Program is committed to excellence in all RPAS operations. We will:
- Meet standards
- Ensure consistency
- Verify compliance
- Correct deficiencies
- Continuously improve

### 7.3 Document Control

#### 7.3.1 Controlled Documents

| Document Type | Review Cycle |
|---------------|--------------|
| SMS Manual | Annual |
| Operations Manual | Annual |
| MCM | Annual |
| Training Manual | Annual |
| Checklists/Forms | 2 years |

#### 7.3.2 Document Control Elements

Each controlled document includes:
- Document number
- Version number
- Effective date
- Review date
- Approval signature
- Revision history

#### 7.3.3 Amendment Procedure

A controlled document is amended when operations change or when it no longer meets the Canadian Aviation Regulations (CAR 901.217(2)). The amendment is approved, entered in the document's revision history and published to the Program site, which is the controlled copy. Members are told of each amendment when it is published (CAR 901.217(3)). The manuals are available to the Minister on request (CAR 901.217(4)).

### 7.4 Records Retention

| Record Type | Retention Period |
|-------------|------------------|
| RPOC Certificate | Permanent |
| Safety/Audit reports | 5 years |
| Flight logs | 2 years |
| Training records | Employment + 2 years |
| Maintenance records | Aircraft life + 2 years |

### 7.5 Internal Audit Program

#### 7.5.1 Audit Schedule

| Audit Area | Frequency | Auditor | Scope |
|------------|-----------|---------|-------|
| Operations Compliance | Quarterly | Chief Pilot | Flight ops, site surveys, airspace |
| Maintenance Program | Quarterly | Designated Auditor | Aircraft, batteries, equipment |
| Training Program | Semi-annual | Chief Instructor | Records, currency, competency |
| Safety Reporting | Semi-annual | Safety Manager | Reports, hazards, incidents |
| SORA Compliance | Annual | External (if possible) | SORA documentation, OSOs |
| Full SMS Audit | Annual | AE + External | Complete system review |

#### 7.5.2 Internal Audit Process

| Step | Action | Responsible | Timeline |
|------|--------|-------------|----------|
| 1 | **PLAN** - Develop audit plan with scope and criteria | Auditor | 2 weeks before |
| 2 | **NOTIFY** - Inform auditees of audit schedule | Auditor | 1 week before |
| 3 | **PREPARE** - Gather checklists, previous findings, records | Auditor | Before audit |
| 4 | **CONDUCT** - Execute audit using checklist, interview personnel | Auditor | Per schedule |
| 5 | **DOCUMENT** - Record findings with objective evidence | Auditor | During audit |
| 6 | **REPORT** - Prepare audit report with findings classification | Auditor | Within 7 days |
| 7 | **REVIEW** - Present findings to management | Auditor | Within 14 days |
| 8 | **FOLLOW-UP** - Verify corrective actions completed | Auditor | Per timeline |

#### 7.5.3 Operations Compliance Audit Checklist

| Ref | Audit Item | CAR Reference | Compliant | Finding |
|-----|------------|---------------|-----------|---------|
| OPS-01 | Site survey completed for each flight | 901.27 | [ ] | |
| OPS-02 | Weather assessment documented | 901.34-35 | [ ] | |
| OPS-03 | Crew fitness verified (IMSAFE) | 901.19 | [ ] | |
| OPS-04 | Flight authorization obtained | Operations Manual 5 (Operating Authority) | [ ] | |
| OPS-05 | Airspace requirements met | 901.20-26 | [ ] | |
| OPS-06 | VLOS/BVLOS parameters maintained | STSC-003/004 | [ ] | |
| OPS-07 | Pre-flight inspection completed | 901.29 | [ ] | |
| OPS-08 | Post-flight inspection completed | Forms & Maintenance Manual 1 (Maintenance Control) | [ ] | |
| OPS-09 | Flight logs accurate and complete | 901.223 | [ ] | |
| OPS-10 | Emergency procedures available | 901.217 | [ ] | |

#### 7.5.4 Training Program Audit Checklist

| Ref | Audit Item | CAR Reference | Compliant | Finding |
|-----|------------|---------------|-----------|---------|
| TRN-01 | Training program documented | 901.219 | [ ] | |
| TRN-02 | All pilots have valid TC certificates | 901.54-66 | [ ] | |
| TRN-03 | Flight currency maintained (90-day) | 901.56 | [ ] | |
| TRN-04 | Annual proficiency check completed | Training Manual | [ ] | |
| TRN-05 | Standard Scenario endorsements current | 901.219 | [ ] | |
| TRN-06 | Training records complete and accessible | 901.223 | [ ] | |
| TRN-07 | Trainers meet qualification requirements | Training Manual | [ ] | |
| TRN-08 | Recurrency training completed on time | 901.219 | [ ] | |
| TRN-09 | Competency assessments documented | 901.219 | [ ] | |
| TRN-10 | Human factors training current | 901.219 | [ ] | |
| TRN-11 | Annual Training Effectiveness Review completed and recorded (Training Manual 10.6) | 901.219 | [ ] | |

#### 7.5.5 Maintenance Program Audit Checklist

| Ref | Audit Item | CAR Reference | Compliant | Finding |
|-----|------------|---------------|-----------|---------|
| MNT-01 | MCM current and accessible | 901.221 | [ ] | |
| MNT-02 | PRM designated and qualified | 901.220 | [ ] | |
| MNT-03 | Pre-flight inspections completed | 901.29 | [ ] | |
| MNT-04 | Maintenance schedule followed | Forms & Maintenance Manual 1 (Maintenance Control) | [ ] | |
| MNT-05 | Defects recorded and tracked | Forms & Maintenance Manual 1 (Maintenance Control) | [ ] | |
| MNT-06 | Aircraft registration current | 900.13 | [ ] | |
| MNT-07 | Markings visible and compliant | 900.14 | [ ] | |
| MNT-08 | Firmware versions documented | Forms & Maintenance Manual 1 (Maintenance Control) | [ ] | |
| MNT-09 | Battery records maintained | Forms & Maintenance Manual 1 (Maintenance Control) | [ ] | |
| MNT-10 | Maintenance records retained (24 months) | 901.48 | [ ] | |

#### 7.5.6 Safety Management Audit Checklist

| Ref | Audit Item | CAR Reference | Compliant | Finding |
|-----|------------|---------------|-----------|---------|
| SMS-01 | Safety policy current and communicated | 901.218 | [ ] | |
| SMS-02 | Hazard registry maintained | 901.218 | [ ] | |
| SMS-03 | Risk assessments completed | 901.218 | [ ] | |
| SMS-04 | Safety reports investigated | 901.218 | [ ] | |
| SMS-05 | Corrective actions tracked to closure | 901.218 | [ ] | |
| SMS-06 | SPIs monitored and reported | Safety Manual (Safety Management System) | [ ] | |
| SMS-07 | Safety meetings conducted | Safety Manual (Safety Management System) | [ ] | |
| SMS-08 | Non-punitive reporting protected | 901.218 | [ ] | |
| SMS-09 | Change management applied | Safety Manual (Safety Management System) | [ ] | |
| SMS-10 | Management review conducted | 901.218 | [ ] | |

#### 7.5.7 Annual System Audit

Once per year, the Safety Manager (or an external auditor/peer from another SAR group) shall conduct a Full System Audit covering all program areas.

**Audit Scope - Sample Review:**
- Flight Logs (AirData) vs. Site Surveys (Did we do a survey for every flight?)
- Training Records (Are certifications current?)
- Maintenance Logs (Was the firmware update tested?)
- Hazard Registry (Are hazards actively managed?)
- Incident Reports (Were corrective actions completed?)

**Sample Size:** Minimum 10% of flights in the audit period, or 10 flights, whichever is greater.

> **COR Alignment:** This audit also serves as the annual maintenance audit for the COR Safety Program.

#### 7.5.8 Audit Findings Classification

| Classification | Definition | Action Required | Timeline |
|----------------|------------|-----------------|----------|
| **Critical** | Immediate safety risk or regulatory violation | Stop operations, immediate corrective action | Immediate |
| **Major** | Significant non-compliance affecting safety | Corrective action plan required | Within 30 days |
| **Minor** | Minor non-compliance, low safety impact | Corrective action at next opportunity | Within 90 days |
| **Observation** | Improvement opportunity, not non-compliance | Consider at next review | At discretion |

#### 7.5.9 Audit Report Template

| Program RPAS INTERNAL AUDIT REPORT | |
|---------------------------------|---|
| **Audit Number:** | AUD-[YEAR]-[NUMBER] |
| **Audit Type:** | [ ] Operations  [ ] Training  [ ] Maintenance  [ ] SMS  [ ] Full System |
| **Audit Date(s):** | |
| **Auditor(s):** | |
| **Audit Scope:** | |
| **Documents Reviewed:** | |
| **Personnel Interviewed:** | |
| **Previous Audit Findings Status:** | |

| Finding # | Classification | Description | Evidence | CAP Required |
|-----------|----------------|-------------|----------|--------------|
| | | | | |
| | | | | |

| **Audit Summary:** | |
| **Total Findings:** | Critical: ___  Major: ___  Minor: ___  Observations: ___ |
| **Overall Compliance:** | [ ] Satisfactory  [ ] Needs Improvement  [ ] Unsatisfactory |
| **Auditor Signature:** | _________________________ Date: _________ |
| **AE Review:** | _________________________ Date: _________ |

### 7.6 Corrective Action Process

**Process:** IDENTIFY -> DOCUMENT -> CONTAIN -> INVESTIGATE -> CORRECT -> VERIFY -> CLOSE

#### 7.6.1 Corrective Action Timelines

| Finding Level | Containment | Corrective Action |
|---------------|-------------|-------------------|
| Critical | Immediate | 7 days |
| Major | 24 hours | 30 days |
| Minor | As needed | 90 days |

#### 7.6.2 Findings and Corrective Actions

| Step | Description |
|------|-------------|
| Non-Compliance | Any gap found (e.g., "Pilot A is missing their ROC-A copy") is logged as a "Finding" |
| Corrective Action Plan | A specific plan with a due date is created to fix the finding (e.g., "Pilot A will upload ROC-A by Friday") |
| Closure | The Accountable Executive signs off on the audit once all CAPs are closed |

### 7.7 Continuous Improvement

The Program commits to continuous improvement through:
- Systematic identification of opportunities
- Data-driven decisions
- Learning from experience
- Stakeholder feedback

### 7.8 Management Review

| Review Type | Frequency | Participants |
|-------------|-----------|--------------|
| Full Management Review | Annual | AE, Chief Pilot |
| Quarterly Status | Quarterly | Chief Pilot |
| As-needed | As required | As appropriate |

The Full Management Review includes the results of the Annual Training Effectiveness Review (Training Manual 10.6) and any changes made to training as a result.

---

### 7.9 Third-Party Audit Program

#### 7.9.1 Purpose

Per SAIL II OSO#24 requirements, the Program maintains a third-party audit program to provide independent verification of operations, safety management, and regulatory compliance. Third-party audits supplement internal quality assurance to ensure objectivity.

#### 7.9.2 Designated Third-Party Auditor

| Organization | Aeria Solutions Ltd |
|--------------|---------------------|
| Type | Licensed RPOC Operator |
| Location | Sea to Sky corridor, BC (local) |
| Qualifications | Transport Canada RPOC holder, industry experience |
| Contact | Via the Program Accountable Executive |

#### 7.9.3 Audit Scope

| Audit Area | Scope | OSO Reference |
|------------|-------|---------------|
| Operations Manual | Procedures, checklists, compliance | OSO#01 |
| Safety Management | SMS effectiveness, reporting culture | OSO#01, OSO#08 |
| Training Program | Records, competency assessment, currency | OSO#09 |
| Maintenance Program | Records, airworthiness, defect tracking | OSO#03, OSO#07 |
| SORA Compliance | OSO evidence, risk assessment validity | All OSOs |
| Equipment Standards | C3 link, HMI, flight envelope protection | OSO#06, OSO#17, OSO#18 |

#### 7.9.4 Audit Schedule

| Audit Type | Frequency | Deliverable |
|------------|-----------|-------------|
| Full RPOC Audit | Annual | Formal audit report |
| SORA/OSO Review | Annual (with full audit) | OSO compliance matrix |
| Follow-up Audit | As required | Finding closure verification |

#### 7.9.5 Audit Process

| Step | Action | Responsible | Timeline |
|------|--------|-------------|----------|
| 1 | Schedule audit with Aeria Solutions Ltd | Accountable Executive | 30 days prior |
| 2 | Provide documentation package to auditor | Chief Pilot | 14 days prior |
| 3 | Conduct entrance meeting | AE + Auditor | Day of audit |
| 4 | Execute audit per agreed scope | Auditor | Per schedule |
| 5 | Conduct exit meeting with preliminary findings | Auditor | End of audit |
| 6 | Receive formal audit report | Auditor | Within 14 days |
| 7 | Develop corrective action plan | Chief Pilot | Within 14 days |
| 8 | Submit corrective actions to auditor | Chief Pilot | Per timeline |
| 9 | Verification of closure | Auditor | Per timeline |

#### 7.9.6 Documentation Requirements

| Document | Purpose | Retention |
|----------|---------|-----------|
| Audit Agreement | Terms and scope | Duration of relationship |
| Audit Reports | Findings and observations | 5 years |
| Corrective Action Records | Response to findings | 5 years |
| Closure Evidence | Verification of corrections | 5 years |

#### 7.9.7 Auditor Independence

The third-party auditor must:
- Not have been involved in creating the procedures being audited
- Have no financial interest in the Program operations beyond audit fees
- Maintain confidentiality of the Program proprietary information
- Provide objective, evidence-based findings

---

## 8. Emergency Contacts

### 8.1 Aviation Emergency Contacts

| Contact | Phone | When to Call |
|---------|-------|--------------|
| FIC Kamloops (Uncontrolled Airspace Emergency) | **1-866-541-4101** | Fly-away, airspace emergency |
| Vancouver FIC | 1-866-WXBRIEF | Airspace emergency, traffic conflict |
| Vancouver Centre | (604) 775-8800 | Controlled airspace issues |
| JRCC Victoria (SAR Coordination) | 1-800-567-5111 | SAR coordination |

### 8.2 Regulatory Contacts

| Contact | Phone | When to Call |
|---------|-------|--------------|
| Transport Canada RPAS | 1-800-305-2059 | Regulatory questions |
| TSB Hotline | 1-800-387-3557 | Reportable occurrence per CAR 901.49 |
| TSB Direct | 1-819-994-3741 | Serious incidents |

### 8.3 the Program Contacts

| Contact | Phone | When to Call |
|---------|-------|--------------|
| Program Lead: Dustin Wales | 604-849-2345 | All flight emergencies; program questions, updates, and inquiries |
| the Program Operations | [SAR phone] | All incidents during SAR tasking |
| Accountable Executive | [Contact on file] | Serious incidents |

### 8.4 General Emergency

| Contact | Phone |
|---------|-------|
| Emergency Services | **911** |
| Squamish General Hospital | 38140 Behrner Drive, Squamish |
| Whistler Health Care Centre | 4380 Lorimer Road, Whistler |
| Pemberton Health Centre | 1403 Portage Road, Pemberton |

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
| 2026-03-10 | 1.1 | Missing emergency procedures added | Dustin Wales |
| 2026-03-26 | 1.2 | Third-party audit program added (7.9) | Dustin Wales |
| 2026-08-11 | 2.0 | Regulatory update (CARs Jan 2026, SORA v2.5); S2S rebrand; multi-organization generalization | Dustin Wales |
| 2026-08-12 | 2.1 | Regional scope wording; aircraft eligibility; payload delivery risk assessment added (3.11); competence-based progression wording | Dustin Wales |
| 2026-08-13 | 2.2 | Visual observer provisions apply to all operation types; old document IDs replaced with section references | Dustin Wales |
| 2026-11-23 | 2.3 | BVLOS requires Level 1 Complex; no BVLOS above 400 ft AGL | Dustin Wales |
| 2026-12-03 | 2.4 | Training effectiveness review added to the audit checklist | Dustin Wales |
| 2026-12-08 | 2.5 | STSC-003 provisions aligned with the application: altitude limit wording, uncontrolled airspace only, built-up areas excluded for SFOC flights only. Accountable Executive resources, missed safety targets and amendment procedure wording added. SAIL IV corrected to SAIL II; training citation corrected to CAR 901.219; aircraft figures corrected; Squamish-only entries generalized; three duplicated subsections removed | Dustin Wales |

**Document Author:** Dustin Wales

**Questions, updates, inquiries:** Dustin Wales, 604-849-2345

### Document History

This manual consolidates the Program's earlier standalone policies, procedures, and forms into a single document. **Those earlier documents are superseded: this manual is the authoritative source for the material it contains.** References throughout this suite point to sections of these manuals, not to separate documents held elsewhere.


---

**END OF SAFETY & EMERGENCY MANUAL**

*This document is part of the Program RPAS Operator Certificate (RPOC) documentation package.*
