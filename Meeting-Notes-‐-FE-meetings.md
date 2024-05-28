# FE concept discussion 28.04
**Participants:** Celine, Lucas

**Content**
We had a meeting with the goal of creating a concept for the frontend. We started with first mockups and developed them further. Major topics of discussion included the functionality of the search, the integration of a 3D view, and the ability to compare maps. Our Product Owner Oli provided us with a list of requirements which we went through afterwards. We further expanded our mockup and prepared questions for the PO.

![UIconcept drawio](https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/58625805/8cf107ad-1b2d-4ab8-8255-967c57d71d25)
<img width="1025" alt="Bildschirmfoto 2024-04-30 um 13 04 29" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/58625805/560bbfea-72a8-4b2f-b601-3da145132d98">

<img width="294" alt="Bildschirmfoto 2024-04-30 um 13 03 49" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/58625805/7b01c481-061e-48ac-8bd8-56bdcebe9ebb">

<img width="661" alt="Bildschirmfoto 2024-04-30 um 13 04 06" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/58625805/6bc6d208-0f0b-4739-80fe-9dd0a8215bf3">

**To-Do**
* Lucas: refinement of the UI
* Celine: Documentation

# FE refinement 3.05
**Goal:** Discuss FE concepts based on previously created requirements: (https://docs.google.com/document/d/1Y8mXNuit3eA8AI3zsE1gk8xR9Givt_Uvndifn5rclHE/edit#heading=h.nyheprkbuwq0)
**Participants:** Oli, Celine, Lucas, Emil

**Content**
Celine and Lucas presented the (refined) UI Frontend and we discussed various aspects like:
* Search functionality
* Map Visualization
* Synchronisation Issues between different map views
* Pinning Mechanics

We discussed every requirement that Oli created in an initial Requirement list and expanded on it. 

**FE team concept**

<img width="631" alt="image" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/46463790/4d003ca1-441a-42b7-91c5-b5fbff2b9553">

**PO concept**

<img width="595" alt="image" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/46463790/0dab70f5-03eb-47e5-83d0-3eb4c97c6ed9">

**Keep in mind**
* Open apis / external apis (for routes, satellite images, etc) 
* Accessibility
* 3D view constraints

**To-Do**
1. Clarify scope with IP
2. Clarify priority with IP
3. Simplify FE concept for presenting, getting started, prioritizing

**Simplified version by Oli**

This should be the basis of what will be implemented in the upcoming sprint(s), may be refined after meeting with IP

**Draft for presenting to IP** 

<img width="612" alt="image" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/46463790/7cc1d2d9-f81a-43cd-8559-67d6060a4341">

**Draft for presenting to IP** 

For beginning of the implementation, Oli split it into 2 different view:

<img width="654" alt="image" src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/46463790/34ba2b27-9d0f-454f-9937-5591f7ea40c5">

# FE refinement 8.05
**Goal:** Create and assign ticket for Sprint 2 for frontend vertical
**Participants:** Tanja, Emil, Celine and Lucas

**What we will need to implement (UI perspective)**
1. Basic layout 
   a. Header
   b. Left-side (multimap)
   c. Right-side (data view)
2. Multimap component (keeps track of zoom, location)
   a. TabController Component
   b. Map Component
   c. Pop-up for add. Map Views -> Pop-up Container necessary
   d. 3D View 
3. Load data component (=”arrow”)
   a. After selecting a location on the map user needs to click this button to load the data into the data view component.
4. DataView Component
   a. Favorite Component
   b. SearchBar Component
   c. KeyValues Component (x3)
      i. Hover effect - popup component - question about loading the specific dataset

**Keep in mind:**
* Check integration for material ui (add as a subtask to multimap)
* The task “Popup Map Selection” P2 2 (Lucas) is going to the future sprint

**To-Do**
1. PO will create tickets on the feature board and assign them to team members 
2. PO will create tickets for future sprints

# FE refinement 27.05
**Participants:** Lucas, Oli

**Goal**
Frontend working state idea, and sprint preperation

**Content**
* Discuss satellite image integration done by lucas: only few free available sources, insufficient quality. -> use dop40 available from opengeodata bavaria
* Sprint preparation meeting: talk about state of the art for front end, scope of product and next steps
* Design decisons: Change map marker, implenment border for germany, "ignore" other countries besides germany in visualization, use phosphor markers

