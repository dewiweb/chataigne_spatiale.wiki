+ INSTRUCTIONS to use [blender2chataigne.py](https://github.com/dewiweb/chataigne_spatiale/blob/master/blender_files/blender_scripts/blender2chataigne.py) script to export 2D/3D BEZIER\
  and POLY selected curves usable next in Chataigne(file > import) as Mapping(s) in a new sequence:\
  -- Launch blender in commandline/terminal, draw and choose a curve, launch the script in scripting panel\
  -- then, in commandline/terminal:\
  -- choose save path and filename of your *.lilnut file,\
  -- choose an export mode:\
  -- (in 3D mode, curves are converted in 3 Mappings (X,Y,Z) with fixed linear easing.)--\
  -- (Due to the lack of a handle in 3D mode, sub-divide the bezier curves with\
  -- a sufficient index and convert them to poly curves for a clean result.)--\
  -- (in 2D mode, curves are converted in a Mapping2D (projection on XY) with editable easing.)--\
  -- choose a specific length of automation/sequence or use standard one (30sec) --\
  -- choose to close unclosed curves(for cyclic automation) --\
  => You've got your *.lilnut file containing a sequence named like this one!!
  (bezier curves with acute angles could be export with some "noise", so convert them in "Poly" before!!)\
