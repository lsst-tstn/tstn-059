#########################
MTAOS Pointing Correction
#########################

.. abstract::

  This tech-note provides an overview on the implementation of the AOS pointing correction for the Simonyi Telescope on the Vera Rubin Observatory.
  When the MTAOS component applies corrections to the optics, these corrections can also induce pointing offsets.
  The expected offsets can be derived from the optical model and can, therefore, be corrected.
  Some details on how this correction is applied are important, namely; how the pointing component handle this corrections and also how the control system as a whole responds to these corrections.

Introduction
============

In general, corrections applied by the MTAOS to the optics will also result in telescope pointing offsets.
This is easily understood when we apply hexapod tip/tilt or translational corrections.
These offsets in the hexapods will cause predictable image offsets in the focal plane.

The first step in the process is to derive the transformation matrix that will generate the pointing offset for a given applied degrees of freedom.
Our system uses 50 degrees of freedom; 5 (x, y, z, rx and ry) for each hexapod and 10 bending modes for each of the mirrors (M1M3 and M2).
Therefore, the transformation matrix consists of a 50x2 matrix containing the effect of each degree of freedom to the x and y pointing offset.
These offsets are calculated in OCS coordinates e.g. rotation invariant.

The pointing correction is obtained by matrix multiplication of the 1d degree of freedom vector by the 50x2 2d transformation matrix:

.. math::

   p = P \times DoF

where :math:`p` is the pointing correction :math:`P` the transformation matrix and :math:`DoF` the degree of freedom vector.
The pointing correction must be in mm offset in the focal plane.

When we apply these offsets to the pointing component we offset the "pointing origin", to ensure the coordinates are unaffected, only the telescope pointing.
These offsets are given in camera coordinates and, as such, depends on the camera rotation.
This means that the offsets needs to be de-rotated before being applied.
This can be done by multiplying the offsets obtained above by the rotation matrix:

.. math::

   p' = p \times R(-r)

where :math:`p'` is the de-rotated offsets to be applied to the pointing origin, :math:`p` are the offsets derived from the :math:`DoF`, :math:`R` is the 2d rotation matrix and :math:`r` is the physical rotator angle position at the time when the offset is applied.

Validating Pointing Correction
==============================

To validate that the calculated pointing correction is correct we investigated the pointing errors from 20260421, a night mostly dedicated to FBS observations using closed loop.
For that we retrieved the pointing errors from Rapid Analyis; this data is not currently available in ConsDB so we had to rely on RubinTV data file.
The pointing errors are expressed in terms or RA and Dec, in arcsec.
These need to be transformed into OCS offsets, which can be done by de-rotating the offsets from the sky position angle.

In general, when sky position angle is zero the Declination axis is aligned with y-axis and (North up) and the Right Ascention axis is aligned with the x-axis (West right).
However, The LSSTCam coordinates have a :math:`\sim -90` degrees rotation, meaning that at sky position angle 0 Right Ascention aligns with the y-axis and Declination aligns with the x-axis, but increasing in the opposite direction.
With that in consideration, we can calculate the camera x and y offsets from the RA and Dec offsets by de-rotating them using the sky angle:

.. math::

   x_{cam} = dRA * \cos(-90+PA) - dDec * \sin(-90+PA)

   y_{cam} = dRA * \sin(-90+PA) + dDec * \cos(-90+PA)

where :math:`dRA` and :math:`dDec` are the computed Right Ascention and Declination pointing errors, respectively, and :math:`PA` is the sky position angle.

We can compare the offsets obtained above with the offsets we calculate from the the degrees of fredom using the transformation matrix.
However, as we mentioned above these offsets are in OCS coordinates and, in order to compare them with the offsets above we need to put them in camera coordinates by rotating them by the camera rotation;


.. math::

   x'_{cam} = x_{dof} * \cos(r) - y_{dof} * \sin(r)

   y'_{cam} = x_{dof} * \sin(r) + y_{dof} * \cos(r)

where :math:`x_{dof}` and :math:`y_{dof}` are the :math:`xy` offset derived from the degrees of freedom in OCS coordinates respectively and :math:`r` is the camera physical rotator angle. 

Bellow we compare the results we get for the night of 20260421.
There is general good agreement between the calculated pointing offset and the derived offset from the degrees of freedom, especially in the x-axis, which has a smaller zero-point offset.
For the y-axis, there is already a large initial offset of around 1-arcmin, which extends beyond 2-arcmin.

.. image:: /_static/pointing_offset.png
   :target: ../_images/pointing_offset.png
   :alt: Pointing offset.

It is important to highlight that the offsets from reference position for the hexapods (especially the camera hexapod) are substantial.
It is likely that at these amplitudes we are out of the linear regime where the transformation matrix would provide better pointing corrections.
We might have to investigate updating the hexapods lookup tables and pointing model zero points in order to reduce the amplitudes of the corrections applied by the AOS and consequently the derived pointig offsets.

Synchronizing AOS/Pointing Correction
=====================================

One issue we have with enabling the pointing correction on the MTAOS is its synchronization with the regular slew and take image sequence.
The close loop procedure is as follows:

- Wait for exposure to be ingested.
- Once exposure is ingested, wait for the results of the wavefront estimation pipeline.
- Once wavefront errors are available, run them through Optical Feedback Controller an retrieve optical state/degrees of freedom to apply to the system.
- Wait until camera shutter is closed.
- Apply optical state.

This procedure works well for the majority of the time, when we are not applying pointing corrections.
However we have noticed some issues when corrections are available later on during the slew process, leading to occasional instances where the hexapods are still moving when the shutter is already open for the next visit.
This issue is made even worse when we also include the pointing corrections. 
The main issue is that the first part of the slew is to wait for the telescope to be in position, only then the script will check the other components in the system.
The operation is split like this to allow enabling and disabling the M1M3 slew flag when it is needed (e.g. when the telescope moves), and then wait for the other components to be ready (some of which will already be in position once the telescope is in position).

In order to mitigate this issue, we included a synchronization mechanism such that SAL Scripts can control when the corrections are applied.
Essentially, instead of waiting for the camera shutter to be closed, the closed loop will now wait for the ``issueCorrection`` command to be issued.
Then, we updated the ``track_target_and_take_image_lsstcam`` SAL Script to check if the MTAOS corrections are ready before the slew start and, if so, issue the correction before starting the slew.
This will ensure that both the AOS and pointing corrections happen early on in the slew operation and are properly handled by the Script.

