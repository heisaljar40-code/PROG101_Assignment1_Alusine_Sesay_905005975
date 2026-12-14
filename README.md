# FloodWatch SL: Flood Early-Warning Alert System for Freetown

## 1. The Problem
Many Freetown communities face flooding and landslides every rainy season. Low-lying settlements such as **Kroo Bay, Susan's Bay and Kissy**, and hillside areas such as **Regent**, are the most exposed. Warnings are often late, inconsistent or hard to understand, and readings are interpreted manually. This leads to avoidable loss of life, damaged homes and lost livelihoods. The 14 August 2017 Regent mudslide and Freetown floods showed how serious the risk is.

## 2. The Solution
**FloodWatch SL** is a logical design for a monitoring-and-alert system. For each monitored community it:
1. Reads the 24-hour rainfall (mm) and river level (m).
2. Validates the readings and asks again if they are invalid.
3. Classifies the flood risk as **LOW, MEDIUM or HIGH**.
4. Displays a clear alert message for that risk level.
5. Produces a summary so officials know how many communities are at each level.
6. Repeats for as many monitoring rounds as needed.

## 3. Risk Rules
| Risk Level | Rule |
|---|---|
| **HIGH** | `rain >= 100 mm AND (river >= 5.0 m OR community is on a hillside)` |
| **MEDIUM** | `rain >= 50 mm OR river >= 3.0 m` |
| **LOW** | Otherwise |

> Threshold values are illustrative. In real use they would be calibrated with the Sierra Leone Meteorological Agency and disaster management officials.

## 4. Programming Logic Concepts Demonstrated
| Concept | Where it is used |
|---|---|
| Computational thinking | Decomposition, pattern recognition, abstraction, algorithm design |
| Variables and data types | `rain`, `river` (Real); counters (Integer); `risk`, names (String); `hillside` (Boolean) |
| Constants | `RAIN_MEDIUM`, `RAIN_HIGH`, `RIVER_MEDIUM`, `RIVER_DANGER`, `MAX_RAIN`, `MAX_RIVER` |
| Decision structures | IF / ELSE IF / ELSE in risk calculation and alert messages |
| Boolean logic | AND / OR combining rainfall, river level and hillside status |
| Repetition structures | FOR (each community), WHILE (invalid input), REPEAT-UNTIL (another round) |
| Functions and modules | `isValid`, `getValidReading`, `calculateRisk`, `getAlertMessage`, `displayAlert`, `displaySummary`, `MAIN` |

## 5. Sustainable Development Goals
- **SDG 11** Sustainable Cities and Communities (target 11.5: reduce deaths and people affected by disasters)
- **SDG 13** Climate Action (target 13.1: strengthen resilience to climate-related hazards)
- **SDG 3** Good Health and Well-being

## 6. Open Source and Digital Public Good
The design is intended to be released under the **MIT Licence** so that communities, scientists and local developers can inspect the risk rules, adapt them to their district, translate alerts into local languages (Krio, Mende, Temne) and extend the system to SMS, USSD or radio. This supports the goal of registering it as a **Digital Public Good**: open licence, public documentation, platform independence, no personal data, and clear SDG relevance.

## 7. Sample Scenarios
| Community | Rain (mm) | River (m) | Hillside | Expected Result |
|---|---|---|---|---|
| Congo Town | 20 | 1.5 | No | LOW |
| Kissy | 80 | 3.5 | No | MEDIUM |
| Kroo Bay | 130 | 5.5 | No | HIGH |
| Regent | 120 | 2.0 | Yes | HIGH (landslide risk) |
| Kissy | 100 | 1.0 | No | MEDIUM (boundary case) |
| Susan's Bay | -10 | 2.0 | No | Invalid: re-enter readings |

## 8. Main Flowchart
```mermaid
flowchart TD
    A([START]) --> B[Define constants and community lists]
    B --> C[Set counters to 0 and i = 0]
    C --> D{i < NUM_COMMUNITIES?}
    D -- Yes --> E[[CALL getValidReading]]
    E --> F[[CALL calculateRisk]]
    F --> G[[CALL displayAlert]]
    G --> H[Update HIGH / MEDIUM / LOW counter]
    H --> I[i = i + 1]
    I --> D
    D -- No --> J[[CALL displaySummary]]
    J --> K[/INPUT again: Y or N/]
    K --> L{again = Y?}
    L -- Yes --> C
    L -- No --> M([END])
```
Flowchart images (PNG) and the editable draw.io file are in the [`flowcharts`](flowcharts) folder.

## 9. Repository Structure
```
PROG101_Assignment1_StudentName_StudentID/
├── README.md                          Project overview (this file)
├── algorithm.md                       Step-by-step algorithm
├── pseudocode.txt                     Structured pseudocode
├── FloodWatch_SL_Algorithm.docx       Algorithm (formatted document)
├── FloodWatch_SL_Pseudocode.docx      Pseudocode (formatted document)
├── Report/
│   ├── FloodWatch_SL_Report.docx      Full assignment report
│   └── FloodWatch_SL_Report.pdf       PDF copy of the report
└── flowcharts/
    ├── FloodWatch_SL_Flowcharts.drawio  Editable draw.io file (3 pages)
    ├── main.png / main.mmd              Main program flowchart
    ├── validate.png / validate.mmd      getValidReading function
    └── risk.png / risk.mmd              calculateRisk function
```

## 10. How to View the Work
1. Read this README for the overview.
2. Open `Report/FloodWatch_SL_Report.pdf` for the full report.
3. Open `algorithm.md` and `pseudocode.txt` for the logic.
4. View the PNG files in `flowcharts/`, or open the `.drawio` file at [app.diagrams.net](https://app.diagrams.net) to edit them.

## 11. Version Control
This repository was built with Git and GitHub using regular commits as each part of the design was completed (problem analysis, algorithm, pseudocode, flowcharts, report). See the commit history for the development timeline.

## 12. Licence
Released under the **MIT Licence** (proposed). Anyone may use, adapt and share this design with attribution.

---
*Prepared by [ALUSINE SESAY] for PROG101, Limkokwing University of Creative Technology, Sierra Leone.*
