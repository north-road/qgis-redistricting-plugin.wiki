# Reviewers
To be reviewed by:
- Senior Electoral Advisor (Greg Byrom)
- Deputy Surveyor General (Anselm Haanen)

Other interested parties:
- Developer consultant / contract (Nyall Dawson / North Road?)
- Representation Commission (RC) chair (Natalie McNaught)

# Definitions:
<ul><li><b> Electorate</b> - An area represented by a particular parliamentary seat in the New Zealand parliament. NOTE: The word Electorate in New Zealand is used in place of "Electoral District" in other parts of the world, i.e. it means an area, not the people within it. The boundaries of an electorate are defined by the meshblock boundaries and cannot deviate from these - this application does not define boundaries (the Representation Commission may however request a boundary movement (split/nudge) on the basis of decisions made during the redistricting process).</li>
<li><b> Meshblock</b> - an area defined by Statistics NZ within which the population is known (from the latest census). An electorate is made up of multiple meshblocks. Meshblocks have two separate populations: a General Population (GEP) which is used in calculating General Electorate populations, and a Maori population (MEP) used in calculating Maori electorate populations.</li>
<li><b> Scenario</b> - a particular set of electorates into which meshblocks are categorised, that the Representation Commission has decided to save for further work, or as a candidate for a provisional, proposed or final set of electorates.</li>
<li><b> Split/Nudge</b> - a change to the boundary of a Statistics NZ meshblock, either by splitting an existing meshblock in two (resulting in creation of a new meshblock) or by moving the boundary between one meshblock and another to reduce the size of one and increase the size of the other.</li>
<li><b> GEP</b> - General Electoral Population, from Statistics NZ</li>
<li><b> MEP</b> - Maori Electoral Population, from Statistics NZ</li>
<li><b> General Electorate</b> - an electorate of which the General population is known from adding up the GEP from the meshblocks within it. General Electorates do not overlap with each other but do overlap with Maori electorates. North Island and South Island General Electorates have slightly different population quotas and can be treated separately.</li>
<li><b> Maori Electorate</b> - an electorate of which the Maori population is known from adding up the MEP from the meshblocks within it. Maori Electorates do not overlap with each other but do overlap with General electorates. Maori Electorates cover the whole of New Zealand and all have the same population quota.</li>
<li><b> Quota</b> - The target population for an electorate. (NOTE: North Island, South Island and Maori electorates have slightly different quotas due to the way quotas are calculated).</li>
<li><b> Tolerance</b> - A variation above or below the quota for an electorate which is allowed for when generating electorate areas. This is defined as +/-5%.</li>
<li><b> Projections</b> - the projected percentage variation of an electorate's projected population from the projected quota in 2020 and 2023. Provided by Statistics NZ.</li></ul>


# Business requirements
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| B1 | Electoral Redistricting | Application is to provide electoral redistricting function for the New Zealand Electoral Commission (EC), as required by the Representation Commission (RC), to create electorates in accordance with the wishes of the RC. Populations of meshblocks are provided by Statistics New Zealand. The application must allow electorates to be adjusted and refined multiple times (each occurrence referred to as a scenario, see B2). | Electoral redistricting is able to be performed by technical representatives and the Senior Electoral Advisor, at the direction of the Representation Commission members or the Surveyor General, both in the office and in Commission meetings | M |
| B2 | Scenario Management | The application must be able to save multiple electorate scenarios, and be able to import and export scenarios from other application instances and re-number them as required (See B15) - for this purpose a scenario should be stored as a set of files or a Geodatabase. All scenarios should be editable. Only ONE scenario can be active at any given time. The base information (Scenario 1) uses the existing electorates (from previous RC cycle), with current population data (from the most recent census). | <ul><li>Ability to create and save a scenario, with populations and percentages for each electorate</li><li>Scenarios created/saved is a function of the application and works as expected</li></ul> | M |
| B3 | Population projection (see Definitions) | When the scenario population data is returned from Statistics NZ, the application must be able to read and display the ACTUAL populations as well as the PROJECTED percentage changes for future years | Can work with projected population statistics for out-years, not just current data | M |
| B4 | Import new meshblock layer | Application must be able to import meshblock data to replace an older layer at time of update and/or split/nudge of a meshblock, and update all scenarios with it (See F16) | Application can use the new meshblock layer without further configuration | M |
| B5 | Re-categorise meshblock(s) | In any scenario, the application must have the ability to re-categorise meshblocks from one electorate to another (See F1) and update population counts of electorates (See B8). Application must visually distinguish between electorates (thematic mapping), show the variation from the electorate's quota, and any variations greater than the limits should be flagged to be dealt with | Meshblocks can be re-categorised to a new electorate easily and populations/percentages recalculated | M |
| B6 | Identify change | Identify changed areas - overlay old electorates with new electorates to see where changes have occurred, for a particular scenario | Change areas can be easily identified visually and populations in them can be assessed | O |
| B7 | Documentation | User documentation is required for: <ul><li>The user interface</li><li>The redistricting process within the application</li><li>Importing meshblock patterns from Statistics NZ for use in the application</li><li>Exporting electorates at the end of the redistricting process</li><li>Sending meshblock categorisations to Statistics NZ for population calculations</li></ul>Technical documentation is required for: <ul><li>All code associated with the application</li><li>All database details used in the application</li><li>All installation and configuration details, including installation of contextual data</li></ul> | Documentation is available for users to use the application and refer to during use, as well as for future application support | M |
| B8 | Recalculating populations and percentage diferences from quota | Recalculating populations of electorates when meshblocks are re-categorised from one electorate to another. | Recalculation of populations happens immediately every time a proposed change is made | M |
| B9 | Optimise speed | Optimise speed in terms of: <ul><li>Meshblock re-categorisation to a new electorate </li><li>Population/percentage recalculation speed </li><li>Speed of opening scenarios.</li><li>QA checks on contiguity of electorates (See F14)</li></ul> | User satisfaction with the speed of opening/closing scenarios and of meshblock re-categorisation between electorates is high | M<br/><br/><br/>M<br/><br/>S<br/><br/>C |
| B10 | Numbering of electorates | Electorates should be able to be numbered when a scenario is saved | Data can be entered to number electorates so that when a new electorate is created, the electorate numbers can be updated accordingly, and the new electorate named | M |
| B11 | Testing | Testing is required as follows:<ul><li>Functional testing - that the application can perform basic redistricting functions</li><li>Performance testing - meeting user expectations</li><li>Security testing - ensure security of the data during transactions with Statistics NZ</li><li>User Acceptance Testing - ensure the users are able to use the application to perform all of their requirements | Testing built into the development phase and tests are considered a pass | M |
| B12 | Log all operations | Application must store a log of all changes made to the Electorate ID column of the Meshblocks table, including: <ul><li>The scenario the operation applies to</li><li>Date/Time of the change</li><li>Name of the user performing the operation</li><li>What change was made i.e. From and To electorates</li><li>The version of the meshblock table the change was applied to</li></ul> | Application is able to track all operations performed and enables the user to review and undo (see F11) the operations as required | M |
| B13 | Track split and nudge requests | Application must enable the storage of meshblocks that the RC wishes to split and/or nudge, and enable the operator to draw on-screen where the split/nudge needs to occur, so this information can be fed back to Statistics NZ via a GIS file. Performing the split/nudge is out of scope (See NF3). | Operator is able to draw requests for splits/nudges on-screen and save the results which will be sent to Statistics NZ by secure email | S |
| B14 | Offline working | Application must not solely rely on the API and must have the ability to work independently of network access | Can run without network access and perform all tasks except API interaction | M |
| B15 | Multiple users at the same time | The application shall use a manual method to transfer data between multiple instances of the application on different computers. A single computer will be used as the "master" copy and scenarios created on other computers will be replicated to the master copy on a manual basis using scenario management (See B2). This will be managed by the users between them and will not require database locking. Scenarios that start from older scenarios but include newer changes than the current scenarios on the master computer will need to be managed by the users manually. This will be handled by copying the scenario files between computers | The application is able to be used on multiple computers and any changes made replicated across to all other computers running the application using manual file copying | M |

A scenario consists of: <ul><li>Table of all meshblocks, electorate scenario they are assigned to, scenario numbers (columns S1, S2 etc)</li><li>Table of electorates with populations, percentages, and projections.</li></ul>

# Functional requirements
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| F1 | Re-categorise meshblock(s) from one electorate to another | Application must have the ability to recategorise meshblocks from one electorate to another (See B5). The method for doing this is to be determined based on simplicity and intuitiveness, but may consist of one or more of: <ul><li>Mouse click to select one or multiple meshblocks, re-categorise by dragging on the on-screen map window</li><li>Dragging the boundary between two electorates across one or multiple meshblocks to add and subtract those meshblocks from the electorates on either side of that boundary</li></ul>Recalculations must happen immediately at the completion of the operation | Meshblocks can be re-categorised in an efficient and simple to understand way, and populations re-calculated, using the mapping interface and/or attribute tables | M<br/><br/><br/><br/><br/><br/>S<br/> |
| F3 | API Interaction | Application passes scenario information for a specified scenario to the API developed by Statistics NZ as per the [2018 Census - Electoral API Interface Design Document](https://linzone/id:A2863965), and accepts recalculated electorate population and projection data from the API | Interaction with API endpoints working as expected | M |
| F4 | Population and percentage display | When re-categorising meshblocks from one electorate to another, populations and percentages should be displayed on the affected electorates on the main map screen | Population/percentage of quota display on map, as well as the variation from the quota, works as expected | M |
| F5 | Visualisation of meshblock categorisations | Application must have a way to tell visually which electorate a meshblock is in (this MAY be based on a standard colour scheme to be pre-determined, at this stage we envisage that colours will be fixed and unchangeable except for that of the electorate boundaries) and allow the user to change the symbols/colours of label text. | Can distinguish which meshblocks are in which electorates visually, e.g. by colour and clearly defined electorate boundaries | M |
| F6 | Output electorates | Application must have a way to aggregate the meshblocks (internal to the electorates) to create a spatial table of electorates with populations, percentages of quota, and projections. This also includes dissolving out the offshore areas that have no populations. (This requirement may affect the way F1 is performed) <ul><li>This should be linked to the electorates table so we can produce maps from it</li></ul> | Spatial dissolve to create a new electorate set from the latest meshblock set works as expected | M |
| F7 | Layer control | Application must have basic layer control – scale management and override, switch layers off and on, switch labelling off and on, etc | Layer control implemented | M |
| F8 | Legend | Application must show a legend on-screen, and be able to customise it automatically based on which layers are currently on/off | Legend implemented | S |
| F9 | Contextual information | Application must be able to display contextual information / layers as required to support meshblock reclassification decisions and as supplied by LINZ, styled as required (styles to be determined) | Multiple layers of contextual information can be displayed on each map window and switched on and off by the user | M |
| F10 | Security | Application must be capable of working through a secure connection to transmit and receive data via the Statistics NZ API, transport integration will be secured to TLS1.2 standard, mutual authentication will apply with IP whitelisting (if possible) | Application works through a secure connection possibly with a VPN to a whitelisted IP address | M |
| F11 | Undo facility | Multiple levels of undo | User is able to undo previous operations back to a previously known-good situation without corrupting the scenario. This is for the currently active scenario, the undo memory is not retained if the scenario is changed | S |
| F12 | Offshore meshblocks | Application must contain the ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones - only meshblocks with population make a difference to electorate populations; offshore meshblocks still need to be included in electorates but aren't required to be recategorised by the commission (except in cases where the resulting boundary would run along the coastline) | Offshore meshblocks tagged and able to be selected by non-spatial query | S |
| F13 | Local data storage | Application must have the ability to store the scenario data with population stats calculated and returned by the API, for offline working (See B14) as well as metadata: <ul><li>The scenario ID</li><li>Date/Time</li><li>Name of the operator saving the scenario</li><li>The version of the meshblock table the change was applied to</li><li>Any other metadata deemed necessary</li></ul> | Working offline works as expected | S |
| F14 | Contiguity and sense check | When meshblock boundaries are dissolved leaving behind the electorates, a check will be run to ensure all electorates are contiguous - except the ones that are known not to be (list to be provided by Statistics NZ). Each meshblock must only belong to ONE General Electorate (GED) and ONE Maori electorate (MED) | Contiguity check is able to identify any electorates that aren't contiguous and should be, or ones that are which shouldn't be | M |
| F15 | Data export | Export the specified scenario data (Provisional / Proposed / Final electorates) along with a log of the data exported including all required log details (See B12) | Data export works as expected and data can be imported into a third-party GIS or web mapping application, or portions used for media release | M |
| F16 | Data import | Import the latest meshblock set from Stats NZ via API (usually after a split/nudge or other reasons why the meshblock pattern changes - at least one major update is expected during the time the commission is sitting) and apply the new pattern across all current scenarios. Meshblock pattern versions need to be tracked so we know which pattern we are working with | Application is able to import and work with a new meshblock pattern replacing the old one seamlessly including the possibility for new or changed meshblocks (requiring recalculation of populations, percentages of quota and projections for all current scenarios - see B4) | M |
| F17 | Speed Optimisation for scenarios | Scenario opening speed needs to be as fast as possible. This can be achieved by: <ul><li>When looking up the same tables they don’t need to be closed and re-opened. Closing a scenario and opening another should involve re-categorisation of the assigned meshblocks for each electorate, not closing and re-opening the meshblock table </li><li>Changes to a scenario only need to involve assigned meshblocks.</li></ul> | Scenarios take minimal time to load | C |
| F18 | Simplified user interface | Application should hide standard software functionality which is not required for the redistricting functions, but make this functionality available when a user selects an "Advanced" working mode | Users are able to perform all redistricting functions with a simplified user interface but are still able to perform other GIS functions within the application such as drawing splits/nudges etc. using Advanced mode | S |

# Out of scope of development contract (Not to be done by application)
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| NF1 | Electorate mapping | North Island, South Island and Maori electorate maps, as well as national GED electorate map | Electorate maps able to be produced | M |
| NF2 | Mini-maps | Produce mini-maps output for Surveyor-General reports showing where the boundary was and where it's going to, for each change from previous electorates | Mini-maps output able to be produced | M |
| NF3 | Splits/Nudges | Splitting and Nudging of electorate boundaries which will be performed by Statistics NZ at the request of the RC | Splits/Nudges are able to be exported as GIS files as per requirements of the RC and imported as complete meshblocks via a new meshblock pattern | O |


# Non-Functional Requirements
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| F2 | Multi-Window functionality | Application requires multiple map windows showing different map scales and different layers at the same time on the same screen | Able to see the effects of changes made in one window immediately in another in context | M |


# Notes
<li> Many of the requirements above could be a function within the application implemented by a button or similar user interface control. Each needs to be documented.</li>
<li> Some functions here may require no development as they are built-in software functions, these will only need to be exposed to the user interface rather than built from scratch.</li>
<li> The meshblock pattern will be 'frozen' during the time in which the commission is sitting, to ensure no splits/nudges are made by Statistics NZ on request from territorial authorities - this may however be updated during the development phase.


# Assumptions
<li> The application and all produced mapping will use the current NZTM projection</li>
<li> Development will be based on QGIS, version to be determined. It is envisioned that QGIS 3.0 will be most suitable for this project to reduce development time, this will depend on its release date</li>
<li> The data used for development will be based on the data used for the previous RC cycle, and any new data required will be supplied by LINZ</li>
<li> RC members will be able to propose splits/nudges of meshblocks via the application, and their requests will be passed back to Statistics NZ as per NF3. Statistics NZ will perform the split/nudge</li>


# Dependencies
<li> LINZ/Stats NZ to supply a full list of meshblocks that can be excluded from the QA processes</li>
<li> LINZ/Stats NZ to supply a full list of oceanic meshblocks and their electorates</li>


# Prioritisation scale - MoSCOW method (https://en.wikipedia.org/wiki/MoSCoW_method)
<ul><b>M</b> - "Must have" - Mandatory requirement. The product is not acceptable unless these requirements are satisfied</ul>
<ul><b>S</b> - "Should have" - High Priority requirement. The product is acceptable without it, but with constraints that may mean other requirements are not able to be met, and workarounds would need to be found.</ul>
<ul><b>C</b> - "Could have" - Desirable requirement. Would enhance the product, but the product is not unacceptable if absent. Implement unless the cost is too high or the timeframe can not be met.</ul>
<ul><b>O</b> - "Optional" requirement. Product functions that may or may not be worthwhile</ul>
<ul><b>W</b> - "Won't have" (this time). Product functions that can be left to another development cycle or to be implemented in future support.</ul>


# Deliverables
(LINZ to review all deliverables before acceptance)

### Design documentation (2 weeks, 5-16 March 2018)

| **#** | **Deliverable Name** | **Delivery lead responsibility / Delivery contributor** | **Description** |
| --- | --- | --- | --- |
| 1 | Database design document | **North Road** / LINZ | Detailed design containing model & architecture |
| 2 | User Interface Design Document | **North Road** / LINZ | Detailed design containing workflow and implementation of individual functions, including API interaction |

### Functions for major mandatory requirements: (8 weeks, 4 per deliverable including sub-tasks, 19 March - 11 May)
(Only major mandatory requirements specified here; other requirements are sub-tasks of these)

| **#** | **Deliverable Name** | **Delivery responsibility** | **Description** |
| --- | --- | --- | --- |
| 3 | Electoral redistricting capability | **North Road** | Ability to perform the basic functions of electoral redistricting: <li>Categorisation of meshblocks into electorates</li><li>Population and projection recalculations</li> Re-calculate populations, percentages of difference from the quotas, and projections, on the basis of categorisations made during the process, as per requirements above |
| 4 | Scenarios database | **North Road** | Management of scenarios including ability to store and retrieve scenarios for later and continue work on them, and update each with latest meshblock populations |
| 5 | API interaction & security | **North Road** | Ensuring the application utilises the Statistics NZ API to obtain the latest population calculations |

### Development Specifications: (2 weeks, 14-25 May)

| **#** | **Deliverable Name** | **Delivery responsibility** | **Description** |
| --- | --- | --- | --- |
| 6 | Database Development Specification | **North Road** | Containing data flow diagrams and any database code (PL/SQL) required |
| 7 | User Interface Development Specification | **North Road** | Unit-tested code and release documentation, functional specifications, design limitations |

### Other documentation required: (2 weeks, 28 May - 8 June)

| **#** | **Deliverable Name** | **Delivery lead responsibility** / Delivery contributor | **Description** |
| --- | --- | --- | --- |
| 8 | Deployment documentation | **North Road** | How to deploy the application from scratch on a PC |
| 9 | Test plan | LINZ / **North Road** | Test types, what to test, when, and remedial actions. Includes testing during software development to ensure code works correctly |
| 10 | User documentation | **North Road** / LINZ | Manual for users describing how to use the application |
| 11 | Project summary | LINZ / **North Road** | Summary of project development, testing and deployment, and any lessons learned from the process |

