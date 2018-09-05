Project description:
- Creates a mesh library (i.e. scalp surface for each MRI scan). This step is a pre-requisite for using an MRI database in MEMES. https://github.com/Macquarie-MEG-Research/MEMES

MRI databases to work on:
- SWU SLIM (Chinese database, 500+ T1 structural)
- Cam-CAN (applied for access on 31 Aug, can take up to 4 weeks)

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


**TODO - Ask Robert (Thu arvo):**
- nasion area missing in most MRIs in the Chinese database, is this a problem? (sent segmentation results to Robert, waiting on reply)
- need to realign nifti MRI to BTi format (step 1) before marking fiducials? or just set cfg.coordsys = 'bti' when calling ft_volumerealign? 
- How to do quality check?
- Ask Robert to have a look at my script & the marking results from today (on my thumb drive). Make sure the output will work with MEMES.


## Next time
Give them the rest of the SLIM database.