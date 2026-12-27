---
title: "Automated cartridge inspection"
permalink: /research/pharmaceutical-automation/
order: 2
period: "Jan 2025"
context: "DTU project with NNE"
featured: true
diagram: "/assets/inspection.svg"
diagram_alt: "Inspection schematic showing a camera checking a cartridge held by a robot gripper."
summary: "I programmed a Siemens PLC to coordinate camera checks and robotic sorting. Our prototype sorted over 95% of cartridges correctly in system tests."
excerpt: "I programmed the controller that combined camera checks for scratches, bubbles and fill level into a sorting decision for a UR3e robot."
---

In a DTU course with NNE, our team built a prototype to inspect pharmaceutical cartridges. One SICK camera located cartridges in a tray so a UR3e robot could pick them up. A second camera checked each cartridge for scratches, bubbles and the correct fill level.

## Coordinating the camera and robot

A defect could be hidden on the far side of the cartridge. I programmed a Siemens programmable logic controller (PLC) in TIA Portal to trigger the inspection camera before and after the robot rotated the cartridge. The PLC combined the results from both views and told the robot which tray to use.

I also helped configure the warning and stop zones of a SICK nanoScan3 safety laser scanner around the work area.

## System tests

Our prototype correctly sorted **over 95% of cartridges** in the team’s system tests. Changes in lighting sometimes affected defect detection. Our report identified more consistent lighting as a priority before moving beyond the lab.
