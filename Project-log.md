## Fri 24 Aug, 10am
First meeting with PACE students (Josh & Emily, both are CogSci undergrads).  
Intros, overview of project, explain task (first step is marking fiducials) & demo, tour of department.

**Work arrangement:**  
  Every Tue/Wed, on site (in RA room or analysis room).  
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

**Note: _This does not mean you should mark the "0" side of x-axis as left. In fact, FieldTrip displays a flipped image (i.e. in radiological convention)! To be sure you have marked the left/right side correctly, use ft_determine_coordsys to plot the MRI in 3D - if it's upside down, then you've marked incorrectly._**  

**_You can also check in MRIcron - it automatically reads the orientation info from the Nifti header & labels L/R when displaying the MRI. These labels can be trusted. I've compared the MRI displayed in MRIcron and in Fieldtrip, it shows that FieldTrip is displaying the left side on the right (and vice versa)._**  

2. "Warning: the estimated units are not very decisive, assuming that the units are mm"  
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
A: The segmentation plot looks ok - should work just fine! We just need to exclude the corresponding points (e.g. all points below nasion) from the Polhemus data we collected, so that it won't try to match those points. I didn't digitise any points on the face anyway, so we might not need to exclude anything.
<br><br>
_- need to realign nifti MRI to BTi format (step 1) before marking fiducials? or just set cfg.coordsys = 'bti' when calling ft_volumerealign?_  
A: Depends on the input MRI. Sometimes they are rotated 90 degrees (i.e. head is not upright). In this case, we convert it to BTi format (Step 1) so that the coordinates will be referenced against nas/lpa/rpa (i.e. now the head will be upright).
<br><br>
_- How to do quality check?_  
A: Grab a typical .hsp file (i.e. digitised headshape). Plot the MRI in 3D (ft_determine_coordsys), and overlay the headshape points onto it (ft_plot_headshape).  
See "create_mesh_library.m" OR "create_child_template_data.m" on github.
<br><br>
_- Ask Robert to have a look at my script & the marking results from practice session. Make sure the output will work with MEMES._  
A: Robert will set up a proper script on Monday (10 Sep). We'll run it through 1 MRI to make sure it works.  


## Tue 11 Sep, 10am
Location: RA 11 & 12  
- copy to RA computers: updated script & all MRI scans in SLIM database
- 3 changes:
   - Left/right-side needs to be reversed!
   - Added quality check steps
   - Need to move the script from one subject folder to the next

**Problems encountered:**
- ft_plot_headshape crashes sometimes (Matlab 2013b). Sometimes rerun works, sometimes it doesn't.  
*Solution:* if it keeps crashing, comment out this line (i.e. don't plot the headshape, only plot MRI and sensor locations).

**Q & A**
- Why are the initial_realign images all showing the head tilted forward? Is this correct?  

A: because of the way the BTi coordinate system is defined. The nasion is usually higher than the lpa/rpa in an upright head, so to bring the x-axis horizontal, it's normal for the head to tilt forward. http://www.fieldtriptoolbox.org/faq/how_are_the_different_head_and_mri_coordinate_systems_defined#details_of_the_4dbti_coordinate_system

Paul suggested checking the fieldtrip definition of lpa/rpa, as these definitions might vary between different software. http://www.fieldtriptoolbox.org/faq/how_are_the_lpa_and_rpa_points_defined It seems that fieldtrip doesn't endorse a particular definition, as long as you are aware of which definition you are using and use it consistently throughout.

## Fri 21 Sep: Meeting with Robert
Worked on new script ("create_headmodel_sourcemodel.m") to create headmodel & sourcemodel for each MRI in the database, based on mri_realigned (produced from the manual steps in "mark_fiducials.m"). 
- testing out the new script on the first 193 MRIs that have already been marked => results are saved to "D:\Judy\PACE\SLIM-database-marked\" on Analysis Computer 5
- Robert will modify MEMES script ("MEMES2.m") on Monday, so that it can work with any MRI database (at the moment it's customised for the HCP database)

## Fri 5 Oct: After various discussions with Robert & Paul
- Robert has created MEMES3.m to work with any generic MRI database. He also fixed an issue that messes up the sensor locations when two adjacent marker coils are bad. MEMES3 is all working well now.
- A number of MRIs in the SLIM database generated meshes with holes during scalp segmentation. So far, around 30% had holes:
   - half of these had quite small holes, these meshes are probably fine especially if the holes are in the lower half of the head, where we did not collect any headshape points)
   - the remaining half (i.e. 15%) had larger holes / forehead chopped off, these would cause a problem during coreg & need to be removed from the MRI database

After reporting to Paul, we decided we can forgo all 30% of them (i.e. we throw out scans with any holes / other problems), as we will still have 300+ scans to use.

## Tue 16 Oct - final MRI/mesh database completed!

Have now identified all meshes with holes / forehead chopped off / other weirdness, and removed all of these from the processed MRI database ("SLIM-completed" folder). This leaves us with **294 final scans in the database** (out of a total of 487) (i.e. 193 were removed).  

We have an additional 86 **_marked_** scans available, but Josh found most of these (78 of them) to be problematic. We can extract the 6 ok ones from this set if needed. Located on M3 HDD at "E:\PACE\SLIM-database-marked\20181016_Josh_total86[new]", the associated list of bad scans is in the same folder.