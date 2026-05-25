# UST Ideal vs Market Curve Visualizer

A simple student Excel project for visualizing the difference between an ideal Treasury futures carry curve and actual market futures pricing.

The goal of this project is not to perfectly model CME Treasury futures delivery mechanics. Instead, it is meant to visually show how market futures curves can diverge from a simplified carry equilibrium approximation.

The workbook compares:

* An “ideal” futures curve generated from:

  * CTD bond value
  * repo/SOFR funding
  * CTD yield
  * conversion factor
  * time to delivery

Against:

* Actual market futures prices for:

  * front month
  * next month

The output is a simple graph showing:

* Ideal curve
* Market curve
* Curve distortion
* Calendar spread distortion

This project was built as a student educational tool focused on:

* curve intuition
* carry structure
* futures market visualization
* and understanding how real market pricing can diverge from simplified equilibrium assumptions.

## Model Approximation

The workbook uses a simplified carry approximation:

F ≈ (CTD × e^((repo - yield) × time)) / conversion factor

This is NOT intended to be a production Treasury futures pricing model.

It does not fully model:

* delivery optionality
* accrued interest mechanics
* coupon schedules
* implied repo
* wildcard options
* CTD switching
* or full invoice pricing behavior.

The purpose is educational visualization, not institutional pricing precision.

## What I Learned

One of the most useful parts of building this project was manually debugging the model against hypothetical equilibrium inputs.

During testing, I caught and corrected a percentage scaling bug after noticing the implied carry curve behaved inconsistently relative to the repo/yield spread assumptions.

That debugging process helped reinforce:

* sanity checking outputs
* validating economic intuition
* and not blindly trusting spreadsheet results.

## Tools

* Microsoft Excel
* Simple carry approximation math
* Graph visualization

## Notes

This project is intentionally simple:

* no APIs
* no Bloomberg data
* no automation
* no over-engineering

Just a clean educational visualization project for learning Treasury futures curve behavior and market distortion concepts.
