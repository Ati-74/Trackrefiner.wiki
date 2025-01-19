### Trajectory_X, Trajectory_Y
The differences in the x-coordinate and y-coordinate between:
   - The target bacterium and source bacterium of a continuity link.
   - The daughter and mother bacterium of a division link.

<b>Unit</b>: micrometer

<b>Note</b>: For unexpected beginning bacteria or those in the first time step of the dataset, this value is set to **NaN**.

### Endpoint1_X, Endpoint1_Y, Endpoint2_X, Endpoint2_Y
Coordinates representing the two endpoints of a bacterium.

**Unit**: micrometer

### ID
A unique numerical identifier assigned to each bacterium for tracking throughout its lifecycle.

### Parent_ID
The ID of the mother bacterium.

**Note**: For bacteria existing in the first time step or with unexpected beginnings, this value is set to **0**.

### Divide_Flag
Indicates whether a bacterium has undergone cell division:
   - **True**: Division occurred. This value is set for all records associated with the bacterium's lifecycle.
   - **False**: Division did not occur.

### Division_Time
The time step at which the bacterium divides, corresponding to the first frame of its daughters' lifecycle.
   - **0**: If no division occurs.

**Note**: This value is set for all records associated with the mothers's lifecycle.

### Daughter_Mother_Length_Change_Ratio
The ratio of the length of a daughter bacterium to its mother during a division.
   - This value is only set in the record corresponding to the **first time step** of the daughter bacterium's life history.

### Daughter_Length_To_Mother
The ratio of the total length of all daughters to the length of the mother bacterium.
   - This value is only set in the record corresponding to the **last time step** of the mother bacterium's life history.

### Max_Daughter_Length_To_Mother
The ratio of the maximum length of the daughters to the length of the mother bacterium.
   - This value is only set in the record corresponding to the **last time step** of the mother bacterium's life history.

### Avg_Daughters_Trajectory_X
The average <a href='Reported-Feature-Explanations#trajectory_x-trajectory_y'>Trajectory_X</a> of the daughter bacteria in a division.
   - This value is only set in the record corresponding to the **last time step** of the mother bacterium's life history.

### Avg_Daughters_Trajectory_Y
The average <a href='Reported-Feature-Explanations#trajectory_x-trajectory_y'>Trajectory_Y</a> of the daughter bacteria in a division.
   - This value is only set in the record corresponding to the **last time step** of the mother bacterium's life history.

### Unexpected_End
True if the bacterium's lifecycle ends before the dataset's last frame and it does not divide.
   - This value is only set in the record corresponding to the **last time step** of the bacterium's life history.

### Unexpected_Beginning
True if the bacterium does not have a source link from the previous time step and appears after the first time step.
   - This value is only set in the record corresponding to the **first time step** of the bacterium's life history.

### Life_History
The total number of time steps a bacterium has been alive.
   - Assigned to all records related to the bacterium's lifecycle.

### Bacteria_Movement
The smallest displacement among the center and endpoints between:
   - The source bacterium and the target bacterium of a continuity link.

**Unit**: micrometer

**Note**: This value is set to **NaN** for:
   - Daughter bacteria at the moment of division.
   - Unexpected beginning Bacteria.
   - Bacteria in the dataset's first time step.