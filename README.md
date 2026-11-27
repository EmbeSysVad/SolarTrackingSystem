# Automated Solar Tracking System

An embedded, light-intensity-based solar tracking system designed to maximize solar energy conversion by continuously aligning the solar panel toward the sun.

## Overview
Conventional energy sources are limited and polluting, whereas solar energy is renewable and clean. Because the sun moves from East to West throughout the day, a fixed solar panel cannot capture maximum sunlight at all hours. This project addresses that by automatically adjusting the solar panel's orientation to always face the direction of maximum light intensity.

## Key Features & Working Principle
* **3-Sensor LDR Array:** Uses three Light Dependent Resistors (LDRs)—two positioned in the East (sunrise) and West (sunset) directions, and one mounted directly on the solar panel—to detect the sun's position.
* **Microcontroller-Based Control:** The microcontroller continuously measures the LDR outputs, determines the optimal direction for maximum power generation, and drives the motor accordingly.
* **Automated Daily Tracking:** Tracks solar movement from East to West during the day and resets the panel orientation toward the East in the morning.
* **Self-Sustaining Power & Battery Backup:** Includes battery backup for morning reset and low-light operation. Once the solar panel generates sufficient power, the battery backup automatically disengages so the system runs independently while also generating power for home use.

## Project Documentation
View the complete block diagram, schematic diagram, and prototype photos in the project report:
* [Solar Tracking System Documentation (PDF)](./Solar_Tracking_System.docx.pdf)

## Contact
* **Name:** Dinesh Vaghela
* **Email:** dinesh.t.vaghela@gmail.com
