# Colisio

**Desktop BIM for building design in Brazil: architecture, reinforced-concrete analysis and detailing, building systems,
quantities and budget, drawings and coordination, in one model.**

[![Latest release](https://img.shields.io/github/v/release/Colisio-BIM/Colisio?label=download&color=1a73e8)](https://github.com/Colisio-BIM/Colisio/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(64--bit)-0078d4)
![Status](https://img.shields.io/badge/status-in%20development-e8710a)

![Colisio — a three-storey row house in cutaway: architecture, concrete structure and building systems in the 3D view](images/colisio-sobrado.png)

> **Language and codes.** The interface is in **Brazilian Portuguese** or **English** (File → Settings → Interface). The
> calculations follow the Brazilian **ABNT NBR** standards, so drawings, sheets and calculation reports come out in
> Portuguese. Button names on this page are the Portuguese ones, as the screenshots show them.

> **A project in progress.** Colisio is under active development: new tools and corrections come out every few days,
> and some parts are still being finished. Every drawing, calculation and quantity it makes must be checked by the
> responsible engineer or architect before it goes to the site. Found something wrong? **[Open an
> issue](https://github.com/Colisio-BIM/Colisio/issues)** — each defect found in a real project becomes a rule the
> program follows from then on, for every project, not a fix of that one drawing.

## Watch: a house built and calculated

![A three-storey row house put together in Colisio discipline by discipline, then calculated: the bending moments over the 3D view](images/colisio-sobrado.gif)

A real 145 m² three-storey row house (*sobrado*), designed in Colisio, put together the way it is built — footings,
columns, beams, slabs, stairs, walls, doors and windows, water, sewer, storm water, gas, electrical and data, the
fittings and the roof, each level from the bottom up —, then calculated: every piece of the structure passes, and the
bending moments of the beams and columns are drawn over the 3D view, turning round. The view is a cutaway: the party wall
on the camera's side is hidden (Hide Element), so the inside shows. **[Full video (MP4, 17 s)](media/colisio-sobrado.mp4)**.

---

## Contents

- [Colisio 1.0](#colisio-10)
- [What's new in 1.0.15](#whats-new-in-1015)
- [What's new in 1.0.13](#whats-new-in-1013)
- [What's new in 1.0.12](#whats-new-in-1012)
- [What's new in 1.0.11](#whats-new-in-1011)
- [Highlights](#highlights)
- [Download and install](#download-and-install)
- [Updates](#updates)
- [Screenshots](#screenshots)
- [Automatic detailing](#automatic-detailing)
- [The interface](#the-interface)
- [Ribbon tabs, one by one](#ribbon-tabs-one-by-one)
- [File formats](#file-formats)
- [Standards](#standards)
- [Projects of Colisio 1.9](#projects-of-colisio-19)
- [AI assistants and scripts](#ai-assistants-and-scripts)
- [Teamwork](#teamwork)
- [Try it with the teaching house](#try-it-with-the-teaching-house)
- [License, third-party software and trademarks](#license-third-party-software-and-trademarks)

---

## Colisio 1.0

Colisio 1.0 is a new program: a full BIM modeller with a Revit-style workflow, and inside it everything Colisio
calculates and draws — the concrete structure, the building systems, the budget and the sheets. Its projects are
`.colisio` files of a new kind. Projects of the earlier program, Colisio 1.9, open in it converted (see
[Projects of Colisio 1.9](#projects-of-colisio-19)).

## What's new in 1.0.15

Projects of Colisio 1.9 open by themselves, and the MCP server shows the assistant every button of every tab.

- **Projects of Colisio 1.9 open in Colisio 1.0**, without 1.9 installed. **File → Open** converts one as a separate task,
  with Cancel, and a report says what came in and what didn't. It brings:
  - the whole model, in the main option of each design option set, with the elements' data and the joins;
  - the room separators, the railings, the loads, the bars placed by hand and the welded meshes;
  - the property line, the grids, the georeference, the Project Information and Colisio's criteria and data.

  Floor finishes and wall claddings become the program's own pieces (**Arquitetura → Revestimento**), tiled ones with
  their layout as the floor's pattern. The networks come in with each system's colours and the fittings drawn. More in
  [Projects of Colisio 1.9](#projects-of-colisio-19).
- **Each tab is an MCP tool.** The MCP server gives the assistant each tab of the window (Arquitetura, Estrutura,
  Sistemas, Gestão…) as a tool, with every button of the tab and what it does. Before, the assistant saw only the
  modelling tools.
- **Other changes.**
  - The Beam tool says what the calculation does with a beam off the columns' axis.
  - A view paints the runs and fittings of every system, so **Desenhar conexões** works in projects with many systems.
  - An IFC railing that rises along a stair has the handrail's height.
  - In 3D, a column of a type with a material has the material's colour.
  - Sprinklers are placed with the library's family, and the ART data works again.

## What's new in 1.0.13

Structural masonry, and an MCP server of Colisio's own.

- **The Alvenaria estrutural (structural masonry) tab**, by ABNT NBR 16868 (parts 1, 2 and 3), apart from concrete. It
  models and calculates in the same model:
  - load-bearing and partition walls in a block family, and the architecture's masonry converted to them;
  - a model check of modulation, courses, lintels, support, bonding, joints and pipes;
  - the concrete transfer storey under the masonry;
  - vertical loads point by point, wind and out-of-plumb on the shear walls, and the design with grout and
    reinforcement;
  - each wall paged in courses and blocks, with its sheets and quantities, priced by SINAPI;
  - results over the 3D view, the memorial, the site control and a new *Aprender a projetar* track.
- **The MCP server is `colisio-mcp.exe`**, installed with the program. It connects an AI assistant to the project open in
  the window, and finds the window by itself at each request. `colisio-<version>.mcpb` is the same server as a Claude
  Desktop extension. An assistant connected before needs connecting again with the command **File → Settings → Agents**
  shows.
- **Fixed in the calculation.** Concrete-block walls weighed as solid concrete; they now weigh as blocks. Calculate again
  any project that has them.

## What's new in 1.0.12

The ribbon fully in Portuguese.

- **Folded panels keep their names whole.** In a narrow window a folded panel's name breaks only between words or after a
  hyphen; a word wider than the button gets smaller letters instead of being cut in the middle.
- **Labels left in English are now in Portuguese**: the **Colaborar** tab, the room separator, building codes, toposolid,
  property line, the publisher, the scripts' buttons, and those of the family editor and of the stair tool.
- **The work plane** is named in the window's language in the 3D view's control bar, the Work Plane dialog and Properties.

The calculations and the engine did not change: projects give the same results as in 1.0.11.

## What's new in 1.0.11

Everything since 1.0.1.

- **The tabs are the program's, as in Revit.** Concrete is part of **Estrutura**, and the building-system tabs
  (plumbing, electrical, lightning protection, data and the Colisio's own) are one **Sistemas** tab. The secondary tools
  are stacked three high, and in a narrow window the last panels fold into a list.
- **Architecture from a DWG.** **Arquitetura → DWG** turns a drawing's walls, doors, windows and stairs into the model,
  joining axes that don't quite meet. Colisio's door, window and fixture families come into the program. Also new: legal
  and built areas, room colours and the area schedule; tiled floors and walls with their layout; a door and window editor
  and sun breakers (brises); callouts, roof plans, door and window schedules, legends, multi-field room tags and the north
  arrow; views side by side, four elevations at once and measured areas.
- **Architecture sheets.** **Arquitetura → Pranchas** lays out the whole set by NBR 6492 and NBR 16752: site plan, floor
  plans, roof plan, sections, elevations and schedules, on a title block. Sheet revisions, sheet renumbering, DWG layer
  standards, delivery to a folder and a draft of the ART/RRT go with it.
- **Structure.** The structure laid out over the architecture, with suggested sections. Also new: trussed and ribbed
  slabs with drop panels, holes through beams, water-tank bases and structural masonry. IFC files from structural
  analysis programs come in with their bars, piles and L-shaped columns, and are calculated.
- **Steel.** The **Metálica** tab: steel columns, beams and purlins in catalogue sections, trusses, bracing, and a whole
  portal-frame shed with its crane runway. All of them are calculated, and the structure gets its outputs.
- **Steel frame and Wood frame.** Two tabs with their wall assemblies (NBR 16970 and NBR 16936), floors, roof framing,
  panelling and panel sheets. A masonry project can be converted to frame and back.
- **Building systems.** New in Sistemas:
  - gutters and downpipes, solar water heating, rainwater reuse;
  - wiring and the vertical diagram, photovoltaic generation;
  - air conditioning, with its terminals connected;
  - waterproofing and soil;
  - cold water and sewer routed automatically around the structure.
- **Site.** **Volumetria → Site**: a survey imported from points or DWG contours, toposolids, platforms, earthwork with cut
  and fill balanced, its memorial and materials, and the project's location on the map.
- **Sun, shadows, walkthroughs and energy.** Cast shadows from the sun at the project's location, date and hour, and a
  walkthrough video through camera views. The building's energy model can be exported to gbXML for EnergyPlus and
  OpenStudio.
- **Schedule and 4D.** The construction schedule with its critical path, costs and S curve, and the model shown as it
  is built, month by month.
- **Modify, as in Revit.**
  - **Array** and **Scale**.
  - **Join Geometry**, **Cut Geometry**, **Unjoin** and **Switch Join Order**: a column cuts the beam, the beam the slab,
    in 3D, sections and quantities.
  - **Split** with a gap, also for beams and pipes; **Trim/Extend** and **Offset** for beams. A beam's holes stay where
    they are when any of these change it.
  - **No eixo**, **Assentar** and **Endireitar**: walls onto the structure's axes, devices onto wall faces, and what came
    in almost square made square.
- **Levels and groups.** A level manager with each level's use (basement, ground, typical, roof) and finished floor; a
  level inserted between two, with the ones above rising; a typical storey duplicated ×N with what is on it. Model groups
  are saved to a file, loaded and reloaded, and a whole storey can be grouped. Also new: model lines, model text and
  wall openings.

## Highlights

- **One model, every discipline.** Architecture, structure and building systems share the same levels, grids and views:
  plans, ceiling plans, sections, elevations, 3D views, schedules and sheets with title blocks. Architecture comes in
  from a DWG, and its sheets are laid out by NBR 6492.
- **A familiar workflow.** A ribbon with a colour for each tab, the Modify tab in context, two-letter shortcuts, the
  Properties palette and the Project Browser, alignment guides while drawing, temporary hide and isolate, phases and
  design options.
- **Concrete structure, analysed and detailed.** Criteria by NBR 6118, loads drawn on the plan or put on the pieces, the
  frame analysed and the pieces designed, and the results drawn over the 3D view: bending moments, shear, axial forces,
  deflections and critical points. Beam systems on slabs, footings generated from the analysis, columns taken down to
  them, tie beams, strip footings, rafts, retaining walls and water tanks. Reinforcement in 3D, with an editor for each
  piece, bars and welded mesh placed by hand, formwork and reinforcement sheets and the calculation report.
- **Structural masonry, modelled and calculated.** Block walls by NBR 16868, from the model check to the paging of every
  wall, its sheets, quantities and budget, with the concrete transfer storey under them.
- **Steel, steel frame and wood frame.** Steel columns, beams, purlins, trusses and a whole portal-frame shed, calculated
  with their connections and fabrication sheets; steel frame and wood frame walls, floors and roofs, panelled, and a
  masonry project converted to frame and back.
- **Building systems, designed.** Cold and hot water, sewer and inspection boxes, storm water, gas, fire protection and
  sprinklers, electrical (points, conduits and panels), communications, lightning protection and air conditioning, each
  sized by its Brazilian standard, with its memorial and its sheets. Runs are drawn in Colisio's systems with market pipe
  types, the system's height and slope, and tees where they join; fittings are listed and drawn as parts. Runs are routed
  around clashes, holes through beams are checked by NBR 6118, and risers are embedded in the walls.
- **Coordination.** Clash detection of the systems against the structure, the architecture and each other, with
  numbered markers in the 3D view. IFC import and export, Revit files read, DWG and DXF drawings and point clouds.
- **Quantities, budget and schedule.** Quantities taken from the model and a budget priced by the SINAPI of the
  project's state, with BDI, the budget sheet, and the descriptive and calculation memorials; the construction schedule
  and the model shown in 4D, month by month; the delivery folder with every sheet, model and memorial.
- **Learn by doing.** *Aprender a projetar* (Gestão → Ajuda): 10 tracks and 75 steps, each checked in your own project,
  with "show me where" on the ribbon and a teaching house to start from.
- **Fast and safe.** A native program: large projects open on their own thread, the window keeps drawing while the
  engine calculates, every change is a step you can undo, and autosave keeps a recovery copy.

## Download and install

**Requirements:** Windows 10 or 11, 64-bit.

1. Open the **[latest release](https://github.com/Colisio-BIM/Colisio/releases/latest)**.
2. Download **`colisio-<version>-windows-x64.msi`**, the installer, and run it. It installs Colisio in
   *Program Files\Colisio* for every user of the computer (Windows asks for an administrator's permission), adds it to
   the Start menu (a desktop shortcut is optional), opens `.colisio` projects, and keeps it up to date.
3. Or download **`colisio-<version>-windows-x64.zip`**, the portable copy: unzip it anywhere and open `colisio.exe`.
   It writes nothing to the registry.

Both carry the calculation engine and what runs it: there is nothing else to install.

The installer is not signed with a Microsoft publisher certificate yet, so the first time Windows may show
*"Windows protected your PC"*: click **More info → Run anyway**. Each release lists the SHA-256 of its files in
`SHA256SUMS`.

## Updates

When it opens, Colisio looks for a newer version in this repository. If there is one, it says so; the installed copy
downloads the new installer, checks it against the SHA-256 GitHub and the release give, closes, installs it and opens
again on the same project. The portable copy is told of the new version and downloaded by hand. Without internet the
check simply does not happen; everything else works offline. **File → Check for updates at startup** turns the check
off.

---

## Screenshots

All on the house of the video, calculated by the program.

| | |
|---|---|
| ![Calculation report of the concrete structure](images/concrete-report.png) | ![Critical points over the 3D view](images/concrete-critical-points.png) |
| **Calcular** — the structure analysed and designed: pieces that pass, loads and reactions, steel, and the criteria used. | **Pontos críticos** — the most loaded points of the structure, numbered over the 3D view, in the colour of how close they are to the limit. |
| ![Cold and hot water sized by NBR 5626](images/systems-water-report.png) | ![Fittings drawn in the model](images/systems-fittings-3d.png) |
| **Água** — each run of cold water with its weights, flow, diameter, speed and pressure, by NBR 5626. | **Fittings** — each one a part of the model, named and sized as it is bought, in the colour of its system. |
| ![Reinforcement editor](images/rebar-editor.png) | ![Aprender a projetar](images/learn.png) |
| **Editar armadura** — a piece's bars as calculated, edited by hand and checked again. | **Aprender a projetar** — the step in hand, what is missing, and where on the ribbon to find it. |

## Automatic detailing

Every drawing below was made by Colisio from the model, with no line drawn by hand. One button per discipline lays out
its sheets, with the title block, legends, sizing tables and material lists; pressed again after a change, it lays
them out again, up to date. Architecture, structure and building systems come from the house of the video (82 sheets). Masonry, steel and
frame come from small sample projects. Each image is the drawing area of a sheet, without the paper round it: click it
to see it full size.

| Discipline | Button | Sheets |
|---|---|---|
| Architecture | Arquitetura → Pranchas de arquitetura | `ARQ`, by NBR 6492 |
| Concrete structure | Estrutura → Desenhos → Fôrmas, Armação | `EST` |
| Structural masonry | Alvenaria estrutural → Paginação → Pranchas | `ALV` |
| Steel | Metálica → Saídas → Pranchas de fabricação | `MET` |
| Steel frame, wood frame | Steel frame / Wood frame → Quadros e saídas → Pranchas de painéis | `LSF`, `LWF` |
| Building systems | Sistemas → Saídas → Pranchas | `HID`, `SAN`, `ELE`, `GAS`, `COM`, `CLI`, `SPDA`, `PPCI` |

### Architecture and structure

| | |
|---|---|
| ![ARQ-02: floor plans of the three storeys](images/detailing/arch-plans.png) | ![ARQ-05: section A](images/detailing/arch-section.png) |
| **ARQ-02 Plantas baixas**: the three storeys, with rooms, areas and dimensions. | **ARQ-05 Corte A**: levels, slabs, beams, stairs and the water tank. |
| ![EST-101: footings with their reinforcement](images/detailing/structure-foundations.png) | ![EST-402: beams with their reinforcement](images/detailing/structure-beams.png) |
| **EST-101 Armação das fundações**: each footing in plan and section, with the bar list and steel summary. | **EST-402 Armação das vigas** (part of the sheet): bars, stirrups and sections of each beam. |
| ![EST-601: stairs with winders and their reinforcement](images/detailing/structure-stairs.png) | |
| **EST-601 Armação das escadas**: the formwork plan of the stair with winders, and the reinforcement of each flight and of the winders. | |

### Structural masonry, steel and frame

| | |
|---|---|
| ![ALV-01: first and second courses](images/detailing/masonry-courses.png) | ![ALV-02: elevation of every wall, block by block](images/detailing/masonry-elevations.png) |
| **ALV-01 Fiadas**: the first and second courses in plan, each block coloured by kind. | **ALV-02 Elevações**: every wall paged block by block, with lintels, bond beams and the block count. |
| ![MET-03: fabrication drawing of a steel column](images/detailing/steel-piece.png) | ![LSF-01: steel frame panels on plan, with the panel list](images/detailing/steel-frame-plan.png) |
| **MET-03 Peça de fabricação**: one column of the shed, with its base plate, holes and notes. | **LSF-01 Planta dos painéis**: the steel frame panels on plan, and the table of panels. |
| ![LSF-02: steel frame panels](images/detailing/steel-frame-panels.png) | ![LWF-02: wood frame panels](images/detailing/wood-frame-panels.png) |
| **LSF-02 Painéis**: each panel's studs and tracks, dimensioned, with its cut list. | **LWF-02 Painéis**: the same for wood frame: studs, plates and blocking. |

### Building systems, one by one

| | |
|---|---|
| ![HID-AF-01: cold water on the ground floor](images/detailing/cold-water-plan.png) | ![HID-AF-05: cold water isometric and sizing table](images/detailing/cold-water-isometric.png) |
| **Cold water** (HID-AF-01): the runs on plan, with diameters and fixtures. | **Cold water** (HID-AF-05): the isometric and the sizing table by NBR 5626 (weights, flow, diameter, speed, pressure). |
| ![HID-AQ-03: hot water on the second floor](images/detailing/hot-water-plan.png) | ![HID-AQ-05: hot water isometric and sizing table](images/detailing/hot-water-isometric.png) |
| **Hot water** (HID-AQ-03): from the solar boiler to the shower and the basin. | **Hot water** (HID-AQ-05): the isometric and its sizing table. |
| ![HID-ANP-01: rainwater reuse on the ground floor](images/detailing/rainwater-reuse-plan.png) | ![SAN-ESG-01: sewer on the ground floor](images/detailing/sewer-plan.png) |
| **Rainwater reuse** (HID-ANP-01): the first-flush filter, the cistern and the non-potable runs. | **Sewer** (SAN-ESG-01): branches, stacks, inspection boxes and the slope to the street, by NBR 8160. |
| ![SAN-PLU-01: storm water on the ground floor](images/detailing/storm-water-plan.png) | ![GAS-02: gas on the first floor](images/detailing/gas-plan.png) |
| **Storm water** (SAN-PLU-01): downpipes and the ground run, by NBR 10844. | **Gas** (GAS-02): from the riser to the cooker, by NBR 15526. |
| ![ELE-01: electrical on the ground floor](images/detailing/electrical-plan.png) | ![ELE-05: load table and single-line diagram](images/detailing/electrical-diagram.png) |
| **Electrical** (ELE-01): points, switches, sockets and conduits, with circuits and wires. | **Electrical** (ELE-05): the load table and the single-line diagram of the panel, by NBR 5410, with the PV inverter. |
| ![COM-01: communications on the ground floor](images/detailing/communications-plan.png) | ![CLI-03: air conditioning on the second floor](images/detailing/hvac-plan.png) |
| **Communications** (COM-01): data, TV, sound, CCTV and intercom points and their conduits. | **Air conditioning** (CLI-03): split units and the bathroom's exhaust fan. |
| ![SPDA-01: lightning protection on the ground floor](images/detailing/lightning-protection-plan.png) | ![PPCI-01: sprinkler heads on the ground floor](images/detailing/fire-protection-plan.png) |
| **Lightning protection** (SPDA-01): the down conductors and the earth ring, by NBR 5419. | **Fire protection** (PPCI-01): sprinkler heads room by room, spaced by NBR 10897 (the pipes to them are drawn with the Pipe tool). |

## The interface

- **Ribbon** with the tabs described below, one Structure and one Systems tab as in Revit, each in a colour of its own, the view outlined in the colour of the tab
  open, and a contextual **Modificar | …** tab that appears with the selection. A second look puts the tools in a
  palette instead of the ribbon.
- **Palettes that dock and float**: **Properties**, **Project Browser** (with a minimap), and the Colisio's panels such
  as *Aprender a projetar*. Any view can float in a window of its own.
- **Views in tabs**: floor and ceiling plans, sections, elevations, 3D views, schedules and sheets. The 3D view has a
  navigation triad, a section box, fly mode (FY) and 3D mice.
- **Drawing like Revit**: two-letter shortcuts (WA wall, DR door, CL column…), editable in **Teclas de atalho**;
  snaps, alignment guides and the Options Bar of each tool; **Find** (Ctrl+K) finds any tool or view by name.
- **View control bar** under each view: scale, detail level, visual style, temporary hide/isolate, and reveal hidden
  elements.
- **Start page** with the recent projects, templates and the sample projects.
- **Autosave and recovery**: a copy kept in the background, offered back if the program closes unexpectedly.
- Light and dark looks, and a dark interface with a light canvas.

---

## Ribbon tabs, one by one

As in Revit, there is one Structure tab and one Systems tab: Colisio's tools are in the program's tabs, in the panel of
the same role or in a panel of their own after them. In order on the ribbon:

### Arquitetura (Architecture)

![Arquitetura tab — the house in 3D, in cutaway](images/tab-architecture.png)

- **Construir**: walls (compound layers, curtain walls), doors and windows, columns, components
  (furniture, fixtures, equipment), roofs by footprint and by extrusion, floors and ceilings.
- **Circulação**: stairs, ramps and railings.
- **Modelo**: model text and model lines.
- **Ambiente e área**: rooms and room separators; **Área legal**, **Área construída**, **Cores dos ambientes**, the
  **Quadro de áreas** and the site's data.
- **Abertura**: shafts through several floors, dormers, and wall openings with a sill.
- **Referência**: levels, the **level manager** (each level's use and finished floor, a level put in between two, the
  typical storey duplicated ×N), grids, the work plane and reference planes.
- **DWG**: **Arquitetura do DWG** — a drawing's walls, doors, windows and stairs made into the model.
- **Revestimento**: tiled floors and walls, their layout, the tile count and enlarged plans.
- **Esquadrias**: the **Editor de janelas**, the **Editor de portas** and **Brise** (sun breakers).
- **Pranchas**: **Pranchas de arquitetura** — the whole set by NBR 6492 and NBR 16752.

### Estrutura (Structure)

![Estrutura tab — the floor plan with the structure](images/tab-structure.png)

- **Estrutura**: structural columns, beams and structural slabs; **Lançar estrutura** over the architecture,
  **Sistema de vigas** on the selected slabs and **Telhado** (the roof framing).
- **Armadura**: bars by rules (**Armar**), **Vergalhão** and **Tela soldada** placed by hand, and **Editar armadura**
  for each piece.
- **Quantitativos**: the steel list and the cut plan.
- **Cálculo**: **Critérios** (concrete, covers, loads, soil, wind…), **Carga** (point, line and area loads drawn on the
  plan or put on the pieces), **Verificar**, **Calcular** (analysis and design by NBR 6118) and **Seções sugeridas**.
- **Abertura**: **Furo na viga**, a hole through a beam, checked by NBR 6118.
- **Fundação**: isolated and strip footings; **Gerar sapatas** from the analysis, **Pilares às sapatas**,
  **Baldrames**, **Sapata corrida**, **Radier** and **Solo**.
- **Peças especiais**: **Arrimo** (retaining walls), **Reservatório** (water tanks), trussed and ribbed slabs with
  drop panels, and water-tank bases.
- **Resultados**: **Momentos**, **Cortantes**, **Normais**, **Flechas** and **Pontos críticos** drawn over the 3D view,
  and **Viga 2D**.
- **Desenhos**: **Fôrmas** and **Armação** — the formwork and reinforcement sheets, in the program's sheets or as PDF.
- **Documentos**: the calculation **Memorial** and its **Resumo**.

![Estrutura tab — bending moments over the 3D view, the roof hidden](images/tab-structure-results.png)

### Alvenaria estrutural (Structural masonry)

![Alvenaria estrutural tab](images/tab-masonry.png)

By ABNT NBR 16868, apart from the concrete structure.

- **Cálculo**: **Dados da alvenaria** (unit, mortar bedding, mortar, grout, steel and the block × prism series),
  **Calcular**, and **Especificar blocos**, which writes each storey's strength on the walls.
- **Modelo**: **Parede portante** and **Parede de vedação** in a block family (M15 and M20, 14 and 19 cm),
  **Converter paredes** from the architecture, **Conferir modelo** (modulation, courses, lintels and sills, support,
  continuity, bonding, movement and control joints, pipes inside load-bearing walls) and **Transição**, the concrete
  storey under the masonry, calculated by the structure's **Calcular**.
- **Paginação**: **Paginar** (each wall in courses and blocks, with the bonding, channel blocks, bars and electrical
  points), **Pranchas** (the 1st and 2nd course plans, the elevations and the quantities) and **Quantitativo** (blocks,
  grout, mortar and steel), which the SINAPI budget also prices.
- **Resultados**: loads, stresses and bracing in X and Y, drawn over the 3D view.
- **Documentos**: the **Memorial** and the site control (**Controle da obra**: lots, prisms and test results).

### Metálica (Steel)

![Metálica tab](images/tab-steel.png)

- **Barras**: steel **Pilar**, **Viga** and **Terça** (purlin) in catalogue sections, **Treliça** (trusses) and
  **Contraventar** (bracing).
- **Galpão**: a whole portal-frame shed with its crane runway, and the steel data.
- **Cálculo**: **Verificar**, **Calcular**, **Otimizar** and **Ligações** (connections).
- **Saídas**: the memorial, the materials, fabrication and the fabrication sheets.

### Steel frame and Wood frame

![Steel frame tab](images/tab-steel-frame.png)

- **Paredes**: the wall assemblies of NBR 16970 (steel) and NBR 16936 (wood): external, internal, wet areas and party
  walls.
- **Esquadrias**: doors and windows in the frame. **Pisos e fundação**: floors, the structure aligned, and the raft.
- **Cobertura**: the roof and its framing.
- **Projeto**: a masonry project converted to frame, and back.
- **Quadros e saídas**: the frames shown, calculated, measured and panelled, and the panel sheets.

![Wood frame tab](images/tab-wood-frame.png)

### Sistemas (Building systems)

![Sistemas tab — the house with its systems in the 3D view](images/tab-systems.png)

- **Opções**: the project's options for the systems.
- **Tubulação e peças**: pipes, plumbing fixtures, fittings and accessories, drawn in Colisio's systems; **Traçado da
  água fria** and **Traçado do esgoto** (routed automatically around the structure), **Água** (cold and hot water,
  NBR 5626), **Esgoto** (sanitary drains and the septic tank, NBR 8160 and 7229), **Caixas de inspeção**, **Pluvial**
  (NBR 10844), **Calhas e condutores**, **Calha**, **Solar** (solar water heating, NBR 15569), **Chuva e reúso** and
  **Impermeabilização**.
- **Gás e incêndio**: **Gás**, **Sprinklers** and **Incêndio** (fire protection).
- **Elétrico**: wires, conduits and cable trays, equipment, devices and lighting, circuits and the panel schedule;
  **Gerar pontos** and **Gerar eletrodutos** (laid out by NBR 5410), **Fiação**, **Comunicações**, **Quadros**,
  **Esquema vertical** and **Geração** (photovoltaic generation).
- **SPDA**: air terminals, down conductors, ground rods and conductors; **Gerar SPDA** and **SPDA** (NBR 5419).
- **Lógica, Dados e Voz**: data and voice outlets, racks, patch panels and cabling.
- **Ar-condicionado**: **Climatização**, **Gerar climatização**, **Terminal de ar** and **Ligar terminais**.
- **Verificar**: **Verificar sistemas**, **Padronizar** (market pipe types), **Registros**, **Derivações a 45°**,
  **Embutir prumadas** (risers into the walls), **Ligar redes**, **Declividades**, **Desviar cruzamentos**,
  **Passagens em vigas**, **Aplicar cálculo**, and drawing or removing the fittings.
- **Saídas**: memorials, the list of materials and fittings, and the system sheets (in the program or as PDF).

### Gestão (Management)

![Gestão tab — quantities measured in the model](images/tab-management.png)

- **Orçamento**: **Dados e BDI**, **Quantitativos** measured in the model, **Orçamento** and the budget **Planilha**.
- **Preços**: **Preços SINAPI** (the state's price base) and the official **Planilha da Caixa**.
- **Cronograma**: the construction schedule with its critical path, costs and S curve, as a workbook, and **4D**: the
  model shown as it is built, month by month.
- **Entrega**: the delivery folder (sheets, models, memorials and workbooks, with what to check), the DWG layer
  standards and **Renumerar folhas**.
- **Documentos**: **Memorial descritivo**, **Memorial de cálculo**, **Materiais**, **Acessibilidade** (NBR 9050),
  **Áreas mínimas**, **Desempenho** (NBR 15575) and a draft of the **ART / RRT**.
- **Normas**: the standards the project follows, and **Normas do Brasil** to apply them.
- **Ajuda**: **Aprender a projetar**.

### Coordenar (Coordinate)

![Coordenar tab — clashes numbered over the 3D view](images/tab-coordinate.png)

- **Colisões**: the systems against the structure, the architecture and each other. Each clash is numbered over the 3D
  view and listed; runs embedded in walls and slabs, and runs through the holes of a beam, are counted apart.

### Inserir (Insert)

![Inserir tab](images/tab-insert.png)

- **Vincular**: link another project, a point cloud, or a CAD drawing.
- **Importar**: import a CAD drawing (DWG, DXF) or a 3D model (OBJ, glTF) as a family.
- **Biblioteca**: **Famílias do Colisio** — doors, windows, fixtures and equipment, brought into the project.

### Anotar (Annotate)

![Anotar tab](images/tab-annotate.png)

- **Cota**: aligned, linear, angular, radial, diameter and arc-length dimensions, spot elevations and coordinates.
- **Detalhe**: detail lines, insulation, revision clouds, detail groups and repeating details.
- **Região**: filled and masking regions. **Texto**, **Medir**, and tags by category or for everything.
- **Anotação**: **Chamada** (callouts), **Planta de cobertura**, **Quadro de esquadrias**, **Legenda**, room tags with
  several fields and the **Norte** (north arrow).

### Volumetria (Massing & Site)

![Volumetria tab](images/tab-massing.png)

- **Massa conceitual**: masses and showing them.
- **Modelo por face**: mass floors, and walls, floors and roofs made on a mass's faces, updated when it changes.
- **Terreno**: a survey imported from points or DWG contours, toposolids, platforms, earthwork with cut and fill
  balanced, and its memorial.
- **Energia**: the building's energy model, and its export to gbXML (EnergyPlus, OpenStudio).

### Colaborar (Collaborate)

![Colaborar tab](images/tab-collaborate.png)

- **Co-Work**: work on the same project with other people on the network (see [Teamwork](#teamwork)).

### Vista (View)

![Vista tab](images/tab-view.png)

- **Gráficos**: Visibility/Graphics, filters, view templates, thin lines, the dark canvas, the graphic display options
  (edges, ambient shadows, and shadows cast by the sun at the project's place, date and hour), and **Camadas** (the view
  by discipline and by system).
- **Criar**: crop, 3D views, duplicate views, sections, elevations (four at once), cameras, walkthroughs (a video
  through camera views) and schedules.
- **Composição de folha**: sheets, title blocks, placing views on them, and the sheets' issues and revisions.
- **Janelas**: views side by side, close inactive views, the interface's palettes, and the **Publicador** (Publisher: PDF and other
  formats in sets).

### Gerenciar (Manage)

![Gerenciar tab](images/tab-manage.png)

- **Materiais**, **Favoritos** and **Plugins**.
- **Configurações**: project information and parameters, purge unused, annotation settings, technical standards, building
  codes, electrical settings, object styles, snaps, project units, keyboard shortcuts, room area calculation, the
  project's language and the classification manager; and the engine (**Motor**: whether it answers).
- **Localização do projeto**: link a model, and the project's location (base point, survey point, shared coordinates,
  the place on the map).
- **Consulta**: select by ID and the IDs of the selection. **Fases**, **Opções de projeto** and **Executar roteiro**.

### PyAddins

![PyAddins tab](images/tab-pyaddins.png)

- **Scripts**: the **Executor** (the scripts' player), **Recarregar**, **Python** and **Novo script**. **Executar**: stop and
  restart.

### Modificar (Modify)

![Modificar tab](images/tab-modify.png)

- **Selecionar** and **Filtro**; **Propriedades** and type properties; the clipboard; **Criar grupo**, a whole level
  grouped, and model groups loaded from a project file, saved to one and reloaded.
- **Geometria**: **Unir**, **Cortar**, **Desunir** and **Alternar ordem** — a column cuts the beam, the beam the slab, in
  3D, sections and quantities; **No eixo** (walls onto the structure's axes), **Assentar** (devices onto wall faces) and
  **Endireitar** (what came in almost square made square).
- **Vista**: hide elements or categories, and override graphics.
- **Modificar**: align, split (also with a gap, for walls, beams and pipes), mirror, move, copy, rotate, scale, trim and
  extend (also to a corner, for beams), offset, array and delete. A beam's holes stay where they are.
- **Demolir** (phases), **Pintar** and **Remover pintura** (a face's material).

---

## File formats

| | Open / import | Save / export |
|---|---|---|
| Project | `.colisio` (also `.bimc`), templates | `.colisio` (with a recovery copy), templates |
| BIM | IFC (open), Revit `.rvt`, other projects linked | IFC4, IFC2x3 |
| CAD | DWG, DXF (import or link, underlay) | DWG, DXF |
| Documents and pictures | — | PDF (vector), SVG, PNG, JPG, JPEG XL, walkthrough video (AVI) |
| 3D | OBJ and glTF as families | glTF (`.glb`), OBJ, STL |
| Survey | point clouds PTS, XYZ, PLY, LAS, E57; survey points (TXT, CSV, XYZ) and contours (DXF, DWG) | — |
| Energy | — | gbXML (EnergyPlus, OpenStudio) |
| Data | SINAPI price base, the official SINAPI workbook (XLSX) | schedules and budget (XLSX, ODS, CSV), BCF |

## Standards

Colisio designs and checks by the Brazilian ABNT standards, among them: **structures** NBR 6118, 6120, 6122 and 6123; **structural masonry** NBR 16868;
**steel and frame** NBR 8800, 14762, 16970 and 16936; **building systems** NBR 5626, 8160, 7229, 10844, 15569, 15527,
15526, 10897, 5410, 5419, 14565 and 16401; **architecture, drawings and performance** NBR 6492, 16752, 9050 and 15575. A new project starts under the Brazilian standards (**Gestão → Normas do Brasil**).

All results are design aids and **must be checked by a licensed professional**.

## Projects of Colisio 1.9

Since 1.0.15, Colisio 1.0 converts a project of Colisio 1.9, the earlier program, when it is opened. Colisio 1.9 doesn't
need to be installed.

- **What comes in.** The model, in the main option of each design option set, with the elements' data and the joins. With
  it:
  - the room separators, the railings, the loads, the bars placed by hand and the welded meshes;
  - floor finishes and wall claddings, as the program's own pieces;
  - the property line, the grids, the georeference, the Project Information and Colisio's criteria and data;
  - the networks, with each system's colours and the fittings drawn.
- **The report.** When the conversion ends, a report says what came in and what didn't.
- **The files.** The 1.9 file stays as it was. The converted project has no file yet: **Save** asks where to write it.
- **For agents.** `colisio_projeto_19 {arquivo, path}` writes the converted project without touching the one open.

A project saved by Colisio 1.0 does not open in Colisio 1.9, which stays available in
**[release 1.9.76](https://github.com/Colisio-BIM/Colisio/releases/tag/v1.9.76)**.

## AI assistants and scripts

- **MCP server.** An assistant such as Claude or Codex can read, build and check the project open in the window, with
  every command of the program and every Colisio calculation as its tools: each tab of the window is a tool, with every
  button of the tab. **File → Settings → Agents** opens the
  agents' port, on this computer only, and shows the command to give the assistant. Agents can also be allowed only to
  read. The server is `colisio-mcp.exe`, in the program's folder:
  - in Claude Code, `claude mcp add colisio -- "C:\Program Files\Colisio\colisio-mcp.exe"`;
  - in Claude Desktop, the release's `colisio-<version>.mcpb` extension.

  It finds the window by itself at each request, so Colisio may open after the assistant. Given a file
  (`colisio-mcp project.colisio`), it works on a project of its own.
- **AI chat.** The Assistant palette talks about the open project with the provider you choose, on your own key.
- **Python scripts.** The PyAddins tab runs your own Python scripts on the model.

## Teamwork

**Colaborar → Co-Work** lets several people work on the same project at once over the local network: the host shares
a join code, guests join with it, every change reaches everyone, and each person undoes their own edits. No server is
needed.

## Try it with the teaching house

**Gestão → Ajuda → Aprender a projetar → Aprender com um exemplo** opens the teaching house at the start of a track, or
complete — architecture, structure and every system — to study and calculate.

---

## License, third-party software and trademarks

Colisio is proprietary software: you may download, install and use it, including professionally — see the
[license](LICENSE). This repository holds only the installers; the source code is not public.

The program includes open-source components under their own licenses (MIT, Apache-2.0, the SIL Open Font License,
Node.js's license and others). Their notices and license texts are installed with it, in its folder: `NOTICE`,
`LICENSE-MIT`, `LICENSE-APACHE`, `fonts\…\OFL.txt` and `motor\node-LICENSE.txt`.

Revit and AutoCAD are trademarks of Autodesk, Inc.; SINAPI is maintained by Caixa Econômica Federal and IBGE; Node.js is a
trademark of the OpenJS Foundation. Colisio is not affiliated with them; their names are used only to describe
compatibility.
