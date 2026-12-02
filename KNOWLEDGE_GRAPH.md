# Academic Knowledge Graph

This map connects courses through concepts stated in the repository's syllabi and teaching resources. **Prerequisite** marks a relationship explicitly named by a syllabus. **Concept bridge** means the resources share a study topic; it does not claim an official prerequisite.

```mermaid
flowchart LR
  DLD[Digital Logic Design] -->|foundation and application| MPMC[Microprocessor and Microcontroller]
  MCE[Mathematics for Communication Engineering] -->|explicit prerequisite| DSP[Digital Signal Processing]
  SS[Signals and Systems] -->|explicit prerequisite| DSP
  DCOM[Digital Communication] -->|explicit prerequisite| CCN[Computer Communication Networks]
  DSA[Data Structures and Algorithms Laboratory] -.->|supports a stated prerequisite| DBMS[Database Management System]
  DBMS[Database Management System] -.->|concept bridge| DMW[Data Mining and Warehousing]
  DMW -.->|forecasting concepts| ADA[Advanced Data Analytics]
```

## Learning paths

| From | To | Connection | Evidence in this repository |
| --- | --- | --- | --- |
| [Digital Logic Design](sy-extc/sem3-dld/Digital%20Logic%20Design.md) | [Microprocessor and Microcontroller](sy-extc/sem3-mpmc/Microprocessor%20and%20Microcontroller.md) | **Foundation and application.** Digital Logic Design covers number systems, combinational and sequential circuits, and data converters. The MPMC syllabus lists fundamentals of digital electronics as prior knowledge, then covers 8086/8051 architecture and peripheral interfacing, including ADC and DAC. | [DLD syllabus](sy-extc/sem3-dld/syllabus-dld_2025-26.pdf) · [MPMC syllabus](sy-extc/sem3-mpmc/syllabus-mpmc_2025-26.pdf) |
| [Mathematics for Communication Engineering](sy-extc/sem3-mce/Mathematics%20for%20Communication%20Engineering.md) and [Signals and Systems](sy-extc/sem4-ss/Signals%20and%20Systems.md) | [Digital Signal Processing](ty-extc/sem5-dsp/Digital%20Signal%20Processing.md) | **Explicit prerequisites.** The DSP syllabus names both courses as prerequisites. DSP then treats discrete-time systems, Z-domain analysis, DTFT/DFT/FFT, convolution, and FIR/IIR filter design. | [Mathematics for Communication Engineering syllabus](sy-extc/sem3-mce/syllabus-mce_2025-26.pdf) · [DSP syllabus](ty-extc/sem5-dsp/syllabus-dsp_2026-27.pdf) |
| [Digital Communication](ty-extc/sem5-dcom/Digital%20Communication.md) | [Computer Communication Networks](ty-extc/sem5-ccn/Computer%20Communication%20Networks.md) | **Explicit prerequisite.** The networks syllabus lists basics of digital communication as prior knowledge, then moves into layered networks, data link control, IP addressing, routing, transport, and application protocols. | [Digital Communication syllabus](ty-extc/sem5-dcom/syllabus-dcom_2026-27.pdf) · [Computer Communication Networks syllabus](ty-extc/sem5-ccn/syllabus-ccn_2026-27.pdf) |
| [Data Structures and Algorithms Laboratory](sy-extc/sem3-dsa_lab/Data%20Structures%20and%20Analysis%20of%20Algorithms%20Laboratory.md) | [Database Management System](ty-extc/sem5-dbms/Database%20Management%20System.md) | **Support for a stated prerequisite.** The DBMS syllabus lists Data Structure and Programming Logic as prerequisites. The lab experiment list provides practice with sorting, searching, stacks, queues, linked lists, trees, and breadth-first search. | [DBMS syllabus](ty-extc/sem5-dbms/syllabus-dbms_2026-27.pdf) · [Data structures lab experiment list](sy-extc/sem3-dsa_lab/doc-dsa-list_of_exps_2025-26.pdf) |
| [Database Management System](ty-extc/sem5-dbms/Database%20Management%20System.md) | [Data Mining and Warehousing](hn-datasc_for_ea/sem5-hn_dmw/Data%20Mining%20and%20Warehousing.md) | **Concept bridge, not a stated prerequisite.** DBMS covers relational models, SQL, normalization, queries, and transactions. The data warehouse material describes databases as source systems, ETL into a warehouse, dimensional schemas, and OLAP for analysis. | [DBMS syllabus](ty-extc/sem5-dbms/syllabus-dbms_2026-27.pdf) · [Honours syllabus](hn-datasc_for_ea/syllabus-honours-data_science_for_emerging_analytics.pdf) · [Data warehouse design](hn-datasc_for_ea/sem5-hn_dmw/ppt-hn_dmw-mod2.1_data_warehouse_design.pdf) · [OLTP and OLAP](hn-datasc_for_ea/sem5-hn_dmw/ppt-hn_dmw-mod2.2_olap_oltp_olam.pdf) |
| [Data Mining and Warehousing](hn-datasc_for_ea/sem5-hn_dmw/Data%20Mining%20and%20Warehousing.md) | [Advanced Data Analytics](hn-datasc_for_ea/sem4-hn_ada/Advanced%20Data%20Analytics.md) | **Concept bridge, not a stated prerequisite.** The OLAP resource includes historical trend analysis and sales forecasting; the analytics resource develops time-series forecasting, including ARIMA for non-stationary data. | [Honours syllabus](hn-datasc_for_ea/syllabus-honours-data_science_for_emerging_analytics.pdf) · [OLAP resource](hn-datasc_for_ea/sem5-hn_dmw/ppt-hn_dmw-mod2.2_olap_oltp_olam.pdf) · [ARIMA/SARIMA resource](hn-datasc_for_ea/sem4-hn_ada/ppt-hn_ada-mod3.1-3.2.pdf) |

## Using the graph

- Follow the course links to reach each subject index and its local resources.
- Follow the evidence links to see where each connection comes from.
- Dates in file names are retained as supplied. Check the document itself for its version and cohort before treating it as current.
- This page and the subject indexes use ordinary relative Markdown links. In Obsidian, these links create note connections for Graph View.

[Back to repository homepage](README.md)
