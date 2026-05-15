#########################
MTAOS Pointing Correction
#########################

.. abstract::

  This tech note outlines the implementation of the Active Optics System (AOS) pointing corrections for the Simonyi Survey Telescope at the Vera C. Rubin Observatory.
  When the Maint Telescope Active Optics System (MTAOS) applies corrections to the optical surfaces, these adjustments can induce secondary pointing offsets.
  Because these offsets are predictable based on the telescope's optical model, they can be pre-emptively compensated.
  This document details the mechanism for applying these corrections, specifically focusing on how the pointing component processes the data and how the integrated control system responds to these updates.

Introduction
============

In general, corrections applied by the MTAOS to the optics will also result in telescope pointing offsets.
This is most apparent when we apply hexapod tip/tilt or translational corrections.
These offsets in the hexapods will cause predictable image offsets in the focal plane, which can be compensated by the pointing control loop.

The first step in the implementation is deriving the transformation matrix that maps specific optical degrees of freedom (DoF) to their resulting pointing offsets.
The system accounts for 50 DoF in total: five for each hexapod (x, y, z, rx and ry) and 10 bending modes for each mirror (M1M3 and M2).
Consequently, the transformation is defined by a 50×2 sensitivity matrix, which characterizes the contribution of each degree of freedom to the :math:`\Delta x` and :math:`\Delta y` pointing offset.
These offsets are calculated in OCS coordinates and are, therefore, rotation invariant.

The pointing correction is obtained by matrix multiplication of the 1d degree of freedom vector by the 50x2 2d transformation matrix:

.. math::

   p = P \times DoF

where :math:`p` is the pointing correction :math:`P` the transformation matrix and :math:`DoF` the degree of freedom vector.
The pointing correction must be in mm offset in the focal plane.

When these offsets are sent to the pointing component, they are applied to the "pointing origin".
This ensures that the astronomical coordinates of the target remain unaffected while the physical telescope pointing is adjusted to compensate for the optical shift.
Since these offsets are initially defined in camera coordinates, they are intrinsically dependent on the camera's orientation.
Consequently, the offsets must be de-rotated into a fixed frame before application.
This is achieved by multiplying the previously derived offsets by the rotation matrix:

.. math::

   p' = p \times R(-r)

where :math:`p'` represents the de-rotated offsets applied to the pointing origin, :math:`p` are the offsets derived from the :math:`DoF`, :math:`R` is the 2D rotation matrix and :math:`r` is the physical rotator angle position at the time when the offset is applied.
This mechanism ensures consistent pointing stability regardless of the current rotator state, providing the foundation for the validation procedures described in the following section.

Validating Pointing Correction
==============================

To validate the accuracy of the calculated pointing corrections, we analyzed pointing errors from the night of 2026-04-21, which was primarily dedicated to Feature-Based Scheduler (FBS) observations using AOS closed-loop control.
For that we retrieved the pointing errors for all science observations acquired in that night, alongside the optical state derived by the MTAOS.
Since pointing corrections are yet available in ConsDB, the data was retrieved from RubinTV data files.
The pointing errors are expressed in terms or RA and Dec, in arcsec.
To compare these with the modeled corrections, they must be transformed into the OCS coordinate system by de-rotating the offsets using the sky position angle.

In general, when sky position angle is zero the Declination axis is aligned with y-axis and (North up) and the Right Ascension axis is aligned with the x-axis (West right).
However, The LSSTCam coordinates have a :math:`\sim -90` degrees rotation, meaning that at sky position angle 0 Right Ascension aligns with the y-axis and Declination aligns with the x-axis, but increasing in the opposite direction.
With that in consideration, we can calculate the camera x and y offsets from the RA and Dec offsets by de-rotating them using the sky angle:

.. math::

   x_{cam} = \Delta RA * \cos(PA-90^\circ) - \Delta Dec * \sin(PA-90^\circ)

   y_{cam} = \Delta RA * \sin(PA-90^\circ) + \Delta Dec * \cos(PA-90^\circ)

where :math:`\Delta RA` and :math:`\Delta Dec` are the computed Right Ascension and Declination pointing errors, respectively, and :math:`PA` is the sky position angle (here expressed in degrees).

We can compare the measured offsets derived from the telemetry with the predicted offsets calculated from the optical degrees of freedom using the transformation matrix.
However, as previously noted, the predicted offsets are defined in OCS coordinates.
To facilitate a direct comparison with the observed errors, the predictions must be transformed into the camera coordinate frame by applying a rotation based on the physical rotator angle:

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

One primary challenge in enabling MTAOS pointing corrections is ensuring synchronization within the standard slew-and-expose sequence. The current closed-loop procedure follows this sequence:

* Wait for the exposure to be ingested.

* Await the results from the wavefront estimation pipeline once ingestion is complete.

* Process the wavefront errors through the Optical Feedback Controller to retrieve the target optical state and degrees of freedom for the system.

* Await for the camera shutter to be closed.

* Apply the new optical state.

This procedure is generally effective when pointing corrections are disabled.
However, we have observed synchronization issues when corrections become available late in the slew process, occasionally resulting in hexapod motion persisting after the shutter has opened for the subsequent visit.

Integrating pointing corrections exacerbates this timing conflict.
The core of the issue lies in the slew logic: the control script prioritizes waiting for the telescope mount to reach its target position before checking the remaining system components.
This sequential approach is designed to manage the M1M3 slew flag, which must be toggled based on telescope motion.
Consequently, the script only verifies the readiness of secondary components - some of which may have already completed their moves - after the mount is in position, creating a bottleneck that delays the application of late-arriving AOS corrections.

To mitigate this issue, we implemented a synchronization mechanism that allows SAL Scripts to explicitly control the timing of correction applications.
Instead of the closed-loop process waiting autonomously for the camera shutter to close, it now yields until the issueCorrection command is received.

Correspondingly, the ``track_target_and_take_image_lsstcam`` SAL Script was updated to check for available MTAOS corrections immediately prior to the start of a slew.
If corrections are pending, the script triggers them before initiating the mount movement.
This shift ensures that both AOS and pointing corrections are initiated at the earliest possible stage of the slew operation, allowing sufficient time for the system to settle before the next exposure begins.

Conclusion
==========

The implementation of AOS-induced pointing corrections ensures that the Simonyi Survey Telescope maintains high pointing fidelity even as the MTAOS optimizes the optical state.
By deriving a :math:`50 \times 2` sensitivity matrix and accounting for camera-frame de-rotation, we have established a predictable model for these offsets.
Furthermore, the synchronization update to the closed-loop feature in the MTAOS CSC and in the ``track_target_and_take_image_lsstcam`` script resolves critical timing conflicts by moving correction applications to the beginning of the slew sequence.

While the current linear model shows strong agreement on the x-axis, the observed offsets on the y-axis suggest that future work should focus on updating hexapod lookup tables and pointing model zero points.
This will ensure the system operates within the linear regime of the transformation matrix, further refining the coordinate stability of the Vera C. Rubin Observatory.

