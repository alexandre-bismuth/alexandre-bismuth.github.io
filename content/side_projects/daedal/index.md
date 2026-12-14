---
title: "Daedal: Describe the Problem, Get the Build That Fixes It"
date: 2026-12-14
tags: []
author: "Alexandre Bismuth"
description: "AI-assisted engineering: describe the problem, and Daedal designs the build, tests it with simulation and deterministic checks, then prints it on your own machine or orders it from a supplier."
summary: "Make (almost) anything with AI + your hands. Describe the problem, and Ariane designs the build, tests it with simulation and deterministic checks, then prints it on your own machine or orders it from a supplier."
cover:
    image: "cover.jpg"
    alt: "Daedal landing page: Make (almost) anything with AI + your hands, with a flower on a stick that glows red when the soil is dry"
---

---

<div class="buttons" style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:10px;margin:14px 0 10px 0;">
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://daedal.build"><span class="button-inner">Website</span></a>
  <a class="button" style="flex:1;text-align:center;margin:0;padding:5px 10px;background:rgba(0,0,0,0.1);" href="https://daedal.build/#early-access"><span class="button-inner">Get early access</span></a>
</div>

---

##### Make (almost) anything with AI + your hands

Describe the problem. Get the build that fixes it. Daedal is AI-assisted engineering: build physical devices in one-shot. It is for students who already build things, some with Claude Code: describe the problem, and Ariane designs the build, tests it with simulation and deterministic checks, then prints it on your own machine or orders it from a supplier.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="hero.jpg" alt="Daedal landing page with the example of a flower on a stick that glows red when the soil is dry" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Example: a flower on a stick that glows red when the soil is dry.</figcaption>
</figure>

---

##### Five steps. You decide what matters.

**1. Every build starts with an idea.** Say what you want and the parts you have. Co-design your build with Ariane.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="step-1.jpg" alt="Step 1 of 5: an alert for a dog's water bowl, with Ariane's two questions and the requirements written down" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Confirm: is this what you asked for?</figcaption>
</figure>

**2. Approve and simulate failures in all conditions.** Before you see it, Ariane finds and fixes the failures you would hit: the circuit, the firmware, the fit, the strength, the printer.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="step-2.jpg" alt="Step 2 of 5: the design with the list of checks run before you see it" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Confirm: does it look right?</figcaption>
</figure>

**3. Use your tools or order it from a verified supplier.** Your own printer, mill or laser, with the job prepared for it. Or a supplier Daedal is connected to, at a fixed price and delivery date.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="step-3.jpg" alt="Step 3 of 5: print it on your printer or order it from a supplier, with example time, price and date" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Confirm: approve the order.</figcaption>
</figure>

**4. Being made.** Ariane follows every job end-to-end and keeps you updated.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="step-4.jpg" alt="Step 4 of 5: a printer at work and the status of the water-bowl alert, being printed" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">Daedal is on it.</figcaption>
</figure>

**5. Putting it together.** A step-by-step personalized assembly guide that knows you. Ask about any step.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="step-5.jpg" alt="Step 5 of 5: an assembly guide step with what you should see, what to check if not, and an answered question" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">In your hands, with a guide.</figcaption>
</figure>

---

##### How Daedal goes beyond Claude Code

+ **It designs it and checks it before you pay.** Everything you agreed has a check on the real design: the fit, the printer, the circuit.
+ **It picks the maker, or uses your printer.** Print farms, workshops and board factories, or your own printer. Daedal follows every job.
+ **The best price for your build.** Daedal uses your inventory when it can, and finds the best suppliers near you.
+ **It walks you through putting it together.** A guide written from your build, with what you should see at each step.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="comparison.jpg" alt="Comparison table of what ChatGPT or Claude, expert CAD and electronics tools, print and fab services, and Daedal each do" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">What ChatGPT or Claude, expert design tools, print services and Daedal each do.</figcaption>
</figure>

What you ask for becomes requirements with numbers and tolerances, each with how it is verified. Checks run on the real design and record evidence with its margin. Circuits and firmware run before anything is bought: the circuit simulator is compared with ngspice on 37 circuits, the ATmega328P core with avr8js on 400 programs. Agents prepare; people approve.

---

##### The pro tools, built in

The engineering runs on the tools experts use, with each result in plain words: SolidCraft for computer-aided design, KiCad, ESPHome, PlatformIO and Arduino CLI for electronics production, FieldCraft, Litz and sindr for simulation, and PrusaSlicer, OrcaSlicer and Bambu Studio for 3D printing.

One set of commands serves the app, the command line and any AI agent. Every capability is a typed command with a declared effect. The app, the `daedal` command line and AI agents (MCP) share them.

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="under-the-hood.jpg" alt="Under the hood: the app, the command line and any AI agent over MCP all go through one command bus to 3D design, electronics, simulation, firmware, printing, makers, assembly and portfolio" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">The surfaces are thin; the commands do the work.</figcaption>
</figure>

---

##### Every build lands in your shared portfolio

<figure style="margin:14px auto 4px auto;text-align:center;">
  <img src="portfolio.jpg" alt="An example profile with four builds, the page of an air-quality monitor build, and a feed of other people's builds" style="width:100%;">
  <figcaption style="font-size:0.82em;opacity:0.75;margin-top:6px;">An example profile, a build page and a feed. Any build can be the start of yours: "Make one like this".</figcaption>
</figure>

---

##### From an idea to a thing you built

Daedal is in early access. Ask for a place at [daedal.build](https://daedal.build/#early-access).
