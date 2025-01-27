The output directory of TrackRefiner contains the following files:

### Refined Tracking Results and Feature Analysis File
- TrackRefiner.{<i>CellProfiler_Output_CSV_File_Name</i>}_{<i>Elongation_Rate_Method</i>}<b>_analysis</b>.csv

This file contains the results of refined bacterial tracking along with additional features calculated for individual bacteria, their life history, or bacterial families.

Example: 
[Trackrefiner.FilterObjects_Average_analysis.csv](https://github.com/user-attachments/files/18560720/Trackrefiner.FilterObjects_Average_analysis.csv)


To know more about the features reported in this CSV file, refer to [Reported Feature Explanations](https://github.com/Ati-74/Trackrefiner/wiki/Reported-Feature-Explanations).

### Bacterial Neighbor Information File
- TrackRefiner.{<i>CellProfiler_Output_CSV_File_Name</i>}_{<i>Elongation_Rate_Method</i>}<b>_neighbors</b>.csv

This file provides bacterial neighbor information after noise objects have been removed.

Example: 
[Trackrefiner.FilterObjects_Average_neighbors.csv](https://github.com/user-attachments/files/18560713/Trackrefiner.FilterObjects_Average_neighbors.csv)

### TrackRefiner Link Modification Log

- TrackRefiner.{<i>CellProfiler_Output_CSV_File_Name</i>}_{<i>Elongation_Rate_Method</i>}<b>_logs</b>.csv

This file provides information on objects that have been identified as noise and removed by TrackRefiner, bacteria whose links have been modified or removed (flagged as unexpected beginning or unexpected end) by TrackRefiner, and bacteria that lacked links in the CellProfiler output and for which TrackRefiner was unable to create new links.

Example: 
[Trackrefiner.FilterObjects_Average_logs.csv](https://github.com/user-attachments/files/18560891/Trackrefiner.FilterObjects_Average_logs.csv)


**Explanation of Flags in this File**:

`NoiseObject`:

If `True`, the object has been detected as noise and removed by TrackRefiner.

`UnexpectedEnd_by_CellProfiler`:

If `True`, this indicates that the bacterium did not have a link to the next time step in the CellProfiler output, and TrackRefiner couldn’t create a link for it.

`UnexpectedEnd_by_Trackrefiner`:

If `True`, the link of this bacterium to the next time step has been dropped by TrackRefiner, and no new link was created.

`UnexpectedBeginning_by_CellProfiler`:

If True, this indicates that the bacterium did not have a link to the previous time step in the CellProfiler output, and TrackRefiner couldn’t create a link for it.

`UnexpectedBeginning_by_Trackrefiner`:

If `True`, the link of this bacterium to the previous time step has been dropped by TrackRefiner, and no new link was created.

`TrackingLinkModified`:

If `True`, the link of this bacterium to the previous time step has been modified, and a new link was created.

**Note:**
Seeing a bacterium flagged as an unexpected beginning or unexpected end does not necessarily indicate an error. In scenarios such as microfluidic experiments or due to segmentation issues, bacteria may reasonably lack links to previous or next-time steps.

### plots
In the plot folder, the following visualizations have been generated: