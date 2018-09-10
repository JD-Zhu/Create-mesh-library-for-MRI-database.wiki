Project description:
- Prepare MRI databases for use with MEMES (https://github.com/Macquarie-MEG-Research/MEMES)
- For each MRI scan in the database, create a mesh (i.e. scalp surface), which will be used for matching with Polhemus data (i.e. digitised head surface) from each MEG subject to select a winner MRI. Also compute a headmodel and sourcemodel, to be used in MEG source reconstruction.

MRI databases to work on:
- SWU SLIM (Chinese database, 574 T1-structural, defaced)
- Cam-CAN (653 T1-structural, defaced) _[applied for access on 31 Aug, can take up to 4 weeks]_  

Steps (from Robert):
1. Realign the MRI into BTI coordinate system  
2. Mark fiducial points (save this information for later)  
3. Segment the original MRI (scalp) and apply the transforms from steps 1+2 to create your mesh  
4. Segment the original MRI (brain)  
5. Create singleshell headmodel and apply the transforms from steps 1+2  
6. Create 5/8/10mm sourcemodel aligned to MNI space from the original MRI and apply the transforms in 1+2  
7. If you want to be extra fancy you could create a 3D cortical mesh in Freesurfer (definitely not necessary but interesting nonetheless).  

## Fri 24 Aug, 10am
First meeting with PACE students (Josh & Emily, both are CogSci undergrads).  
Intros, overview of project, explain task (first step is marking fiducials) & demo, tour of department.

**Work arrangement:**  
  Every Wednesday, on site (in RA room or analysis room).  
  Need to complete 32 hours by early November (i.e. ~10 weeks).

**TODO:**
- set up scripts _[Done]_  
- find out about lab induction _[Lesley: not needed]_

**My progress:**
1. Which side is left and which side is right?  
A: Nifti format uses the RAS orientation:
     - The x-axis increases from left to right _[also confirmed by authors of the database]_  
     - The y-axis increases from posterior to anterior  
     - The z-axis increases from inferior to superior  
https://brainder.org/2012/09/23/the-nifti-file-format/  
http://www.fieldtriptoolbox.org/faq/how_are_the_different_head_and_mri_coordinate_systems_defined  

2. Warning: the estimated units are not very decisive, assuming that the units are "mm"  
A: The information on units is contained in mri.hdr.niftihdr.xyzt_units (where "mri" is the output of ft_read_mri). Here the unit is "mm" - so all good.  
How to read the xyzt_units field? (see comments section for a detailed example)  
https://brainder.org/2012/09/23/the-nifti-file-format/


## Wed 5 Sep, 10am
Location: RA 11 & 12

Plans:
- Set up fieldtrip on those computers
- Demo scripts
- Give them a sample MRI database for practice (20 MRIs each).  
Important to check left/right side of x-axis: 0 is on the left.

Outcome:
All completed. 
<br><br>

**Meeting with Robert (Fri 7 Sep, 4:30pm):**
<br><br>
_- nasion area missing in most MRIs in the Chinese database, is this a problem?_  
A: The segmentation plot looks ok - should work just fine! We just need to exclude the corresponding points (e.g. all points below nasion) from the Polhemus data we collected, so that it won't try to match those points.
<br><br>
_- need to realign nifti MRI to BTi format (step 1) before marking fiducials? or just set cfg.coordsys = 'bti' when calling ft_volumerealign?_  
A: Depends on the input MRI. Sometimes they are rotated 90 degrees (i.e. head is not upright). In this case, we convert it to BTi format (Step 1) so that the coordinates will be referenced against nas/lpa/rpa (i.e. now the head will be upright).
<br><br>
_- How to do quality check?_  
A: Grab a typical .hsp file (i.e. digitised headshape). Plot the MRI in 3D, and overlay the headshape points onto it. 
See "create_mesh_library.m" OR "create_child_template_data.m" on github.
<br><br>
_- Ask Robert to have a look at my script & the marking results from practice session (on my thumb drive). Make sure the output will work with MEMES._  
A: Robert will set up a proper script on Monday (10 Sep). We'll run it through 1 MRI to make sure it works.  


## Next time (Tue 11 Sep)
Give them the rest of the SLIM database.