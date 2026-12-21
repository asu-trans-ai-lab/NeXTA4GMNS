# Reproducing the figures in the JOSS paper

NeXTA is a **Windows desktop (GUI) application**. It has no command-line or
Python interface, so every analysis in the paper is done through menus. This
page gives the exact menu paths, the input files and the executable to use for
each of the two NeXTA screenshots in `paper/paper.md`: Figure 2 (OD-pair and
path filtering) and Figure 3 (NGSIM space-time diagram). Figure 1 is the
computational-graph diagram and is not a software output.

Tested on Windows 11 (x64). Windows 10/11, 64-bit, is required. There is no
installer and no admin rights are needed: download or clone this repository
and double-click the executable. The executables do not import the MFC or
Visual C++ runtime DLLs, so no redistributable has to be installed.

## Which executable do I run?

The repository contains three executables. They are different builds. The
two screenshots in the paper (Figures 2 and 3) show the "NeXTA Version 3 Beta"
interface, and the **2024 NGSIM build** is the one in this repository that
matches it.

| Executable | Version / date | Use it for |
|---|---|---|
| `2Dtrajectory_visulization/NEXTA_4_NGSIM_0911_2024.exe` | "NeXTA Version 3 Beta (64-bit)", built 2024-09-11 | **Paper Figure 3** (NGSIM space-time diagram). Has the `Tools > NGSIM Tools` menu. Opens legacy NeXTA project files only, not GMNS `node.csv`. |
| `release/NEXTA.exe` | "NeXTA-GMNS v0.9", built 2025-02-23 | **GMNS networks** (`node.csv`, `link.csv`, `agent.csv`, ...), link performance, paths and the OD/path filter dialog (the equivalent of **paper Figure 2**). This is the build that corresponds to `Nexta_source_code/`. It has no NGSIM tools. |
| `2Dtrajectory_visulization/NeXTA4_Trajectory_package/NEXTA_4_Trajectory.exe` | 2015 | Legacy build with the same NGSIM tools as the 2024 build. Kept because the tutorial in `2Dtrajectory_visulization/README.md` was written for it. Use the 2024 build instead. |

## Figure 3: NGSIM space-time diagram of Lane 2

Input: the NGSIM sample `trajectories-0400-0415.txt` (about 1.26 million
records, 2,052 vehicles, 7 lanes). It is stored **inside**
`2Dtrajectory_visulization/NeXTA4_Trajectory_package.zip` (179 MB once
unzipped) and is not present in the unzipped folder next to it. The NGSIM
data are published by FHWA: <https://ops.fhwa.dot.gov/trafficanalysistools/ngsim.htm>.

1. Unzip `2Dtrajectory_visulization/NeXTA4_Trajectory_package.zip` to any
   folder. This produces `trajectories-0400-0415.txt`.
2. Run `2Dtrajectory_visulization/NEXTA_4_NGSIM_0911_2024.exe`. The title bar
   reads `NeXTA Version 3 Beta (64-bit) - [Untitled]`.
3. Choose **Tools > NGSIM Tools > Activate Space-Time View for Visualizing
   NGSIM Data**. A file dialog opens. Select `trajectories-0400-0415.txt`.
4. Wait about 30 seconds while the file loads. A message box reports
   `Load 2052 vehicles from the vehicle trajectory file ...`. Click OK.
5. The space-time diagram opens (Lane 1 first). Choose **Tools > NGSIM Tools >
   Lane 2**. The plot title becomes `Time-Space Graph: Lane 2 (observed)`,
   which is the view in Figure 3.
6. Zoom with the mouse wheel. Click and drag in the plot to draw a
   measurement line: the plot title then reports the time range, distance
   range, speed, vehicle count, density `k` and flow `q` along that line (the
   blue line in Figure 3). Further tools (vehicle IDs, cumulative flow,
   density contour, CDF/PDF, export) are under the same `NGSIM Tools` menu and
   are described in `2Dtrajectory_visulization/README.md`.

The window size and zoom level affect exactly what is visible, so the plot
will not be pixel-identical to the figure.

## Figure 2: OD-pair and path filtering

Figure 2 shows the OD-pair / path filtering dialog. The paper's screenshot
was taken in the 2024-era build (the dialog is titled "Find/Filter Vehicles")
with a Fort Worth network. The same dialog exists in the current GMNS build,
where it is titled "Find/Filter Agents", and works on the GMNS sample data in
this repository:

1. Run `release/NEXTA.exe`. The title bar reads `NeXTA-GMNS v0.9...`.
2. Choose **File > Open Traffic Network Project...** and select
   `release/ASU_network_minimum_data_set/node.csv`. A "File Loading Status"
   box appears; click OK. The Tempe/ASU network opens over its background
   image.
3. Choose **Project > Route Assignment Dialog (Ctrl+P)**. The *Find/Filter
   Agents* dialog opens with panels 1-3 of Figure 2: **1** OD pair filter
   (origin zone, destination zone, mode type, minimum number of agents,
   passing impact links), **2** OD list (157 OD pairs for this dataset) and
   **3** path list. This build has no vehicle-list panel (panel 4 in
   Figure 2); that panel exists only in the "Version 3 Beta" build.

The numbers differ from Figure 2 because the dataset differs.

## Other GMNS samples

`release/Phoenix_miniumum_data_set/`, `release/chicago_sketch/`,
`GMNS_Network_Examples/6_node_net/` and `GMNS_Network_Examples/Freeway_Interchange/`
load the same way in `release/NEXTA.exe` (File > Open Traffic Network
Project, select `node.csv`). `README.md` and `docs/readme.md` describe the data
files and the editing and visualization tools in more detail.
