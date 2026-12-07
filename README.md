# robotic-iv-cannulation
Ultrasound-guided robotic IV cannulation: benchtop research prototype with a 3D kinematic simulator (phantom only)
An open-gantry, ultrasound-guided robotic device for peripheral IV cannulation, being developed as a benchtop research prototype on phantom arms only.

Status: early-stage research and development. This is not a medical device. It has not been tested on humans or animals and must not be used on patients.

The problem

Peripheral IV placement fails on the first attempt more often than it should, especially in children, older adults, patients on chemotherapy and people with difficult veins. Repeated attempts cause pain, delay and complications. This project explores whether an ultrasound-guided robot can place the cannula reliably and gently.

The idea

A gantry holds a linear ultrasound probe over the forearm and guides a cannula in-plane beneath the ultrasound beam. A custom end-effector controls the needle and the catheter separately, so they can move together for the puncture and independently for catheter advancement and needle withdrawal.

Planned sequence:

Approach the skin
Puncture to the vein lumen (flashback confirms entry)
Flatten the insertion angle
Advance slightly
Thread the catheter
Retract the needle

Mechanism details are intentionally not published here yet.

What's in this repository
File	Description
index.html	Interactive 3D kinematic simulator (runs in any browser): forearm phantom, ultrasound probe, six-axis cannula manipulator, step-by-step puncture sequence, probe-clearance and flashback readouts

Drag to orbit, use the sliders to jog each axis, and press Play sequence to watch the full procedure.

Roadmap
[x] Kinematic simulator and collision check
[ ] Stage 1: mechanism prototype on a fixed vein phantom, jogged manually
[ ] Stage 2: automated vein detection and tracking from ultrasound
[ ] Stage 3: closed-loop control with force feedback and repeated phantom trials
Looking for collaborators

Help is welcome in any of these areas:

Mechatronics and robotics (gantry, stepper/lead-screw motion control)
Computer vision and machine learning (ultrasound vein segmentation and tracking)
Embedded systems and controls (Arduino/Raspberry Pi, force sensing)

If you're interested, open an issue or contact me with a short note about your background. Contributors will be acknowledged, and co-authorship on any resulting publication will be discussed up front.

Safety and regulatory note

All work is limited to phantoms and simulation. Any future use with patients would require proper ethical approval, safety certification and regulatory clearance.

Contact

Dr Akshay Phadke : phadke.akshay@gmail.com

License

To be decided. Until a license is added, all rights are reserved.
