## Project is completed!
**(The same steps can be repeated for another MRI database)**  

The processed Chinese MRI library (SLIM) can be downloaded from here:  
https://cloudstor.aarnet.edu.au/plus/s/1GnvkRJaj4LrmoO

This library is ready to use with MEMES3.  
On Mac Pro 5 (in analysis room), MEMES3 takes 11 minutes to run using the Chinese library (294 MRIs) and the scaling factors [0.99:0.01:1.01].

---

### Project aim
- Prepare MRI databases for use with MEMES (https://github.com/Macquarie-MEG-Research/MEMES)  

### Project description
- For each MRI scan in the database, create a mesh (i.e. scalp surface). This will be used for matching with Polhemus data (i.e. digitised head surface) collected from each MEG participant, to select a winner MRI for that participant.  
- Then compute a headmodel and sourcemodel for each MRI scan, to be used in MEG source reconstruction.

MRI databases to work on:
- SWU SLIM (Chinese database, 574 T1-structural, defaced)
- Cam-CAN (653 T1-structural, defaced) _[applied for access on 31 Aug, can take up to 4 weeks]_  
- OMEGA (220 T1-structural, some are patients) _[access granted on 11 Oct, but repository is temporarily offline as they revise the distribution format. Expected to be available around December 2018]_  

### Steps (from Robert):
1. Realign the MRI into BTI coordinate system  
2. Mark fiducial points (save this information for later)  
3. Segment the original MRI (scalp) and apply the transforms from steps 1+2 to create your mesh  
4. Segment the original MRI (brain)  
5. Create singleshell headmodel and apply the transforms from steps 1+2  
6. Create 5/8/10mm sourcemodel aligned to MNI space from the original MRI and apply the transforms in 1+2  
7. If you want to be extra fancy you could create a 3D cortical mesh in Freesurfer (definitely not necessary but interesting nonetheless).  

### Workflow:
- PACE students mark fiducials & create scalp mesh (adjust segmentation threshold if necessary). This covers steps 1~3 (mark_fiducials.m)
- Run script to automatically create headmodel & sourcemodel for each MRI. This covers steps 4~6 (create_headmodel_sourcemodel.m)
- Now the MRI database is ready. Simply supply the path to this database when calling MEMES3.m
