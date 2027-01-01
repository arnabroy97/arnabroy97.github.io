---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

Living systems are organized across many scales, from the machinery inside a cell to tissues and whole organisms. They are also active: they constantly use energy to generate forces, move and change shape. I want to understand how complex behavior emerges in these systems out of equilibrium, and the role that mechanics plays in it.

I approach these questions as a theorist. I build analytical and computational models using ideas from statistical physics, soft matter and nonlinear dynamics, and work closely with experiments. My broad interests include:

* Active forces and shape change in soft and living matter
* Mechanics of the cytoskeleton
* Pattern formation in developmental processes such as tissue morphogenesis
* Collective behavior and dynamics of cell migration

How do active gels shape themselves?
======

Cells and tissues change shape as they grow, move and develop. Many of these changes are driven by the cytoskeleton, where myosin motors pull on a network of actin filaments. I study a simpler version of this system: contractile gels made of actin filaments, crosslinkers and myosin motors. Starting as flat disks, gels with the same composition can turn into **domes, saddles or wrinkles**, depending on their initial geometry. My aim is to explain how active forces select these shapes.

**The model.** I treat the gel as an active, poroelastic material, which means an elastic network filled with fluid. As the motors contract the network, fluid is squeezed out. My continuum models couple this fluid flow to the elasticity of the network, the active stress from the motors, the alignment of the actin fibers, and the catch-bond behavior of myosin, whose binding depends on the force it carries. I solve the equations using analytical methods and finite-difference simulations in Python.

**What we are learning.** When active stress varies across the gel, different regions contract by different amounts, and this mismatch can make a flat gel buckle out of the plane. Thickness matters too. Fluid leaves thick and thin gels differently, so they contract at different rates and develop different strain patterns. The model captures trends in the contraction measured in experiments by particle image velocimetry.

This work is carried out with Dr. Kinjal Dasbiswas at UC Merced and our experimental collaborator Dr. Anne Bernheim-Groswasser at Ben-Gurion University of the Negev.

[See my talks on this work]({{ base_path }}/talks/)
