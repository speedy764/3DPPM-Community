# 3DPPM at a glance

[Deutsch](3DPPM_DEMO_DE.md) | **English** · [Community](../README.en.md) · [Download](https://github.com/speedy764/3DPPM-Community/releases)

**Develop print profiles systematically – from your first test print to a proven profile.**

3D-Print Profile Management (3DPPM) helps you optimise 3D printing settings, document experiments consistently and compare their results. Individual test prints become a reproducible profile whose development you can revisit and share with the 3D printing community.

> **Our example:** A PLA test piece with a target dimension of 20 mm should be dimensionally accurate and have a clean surface finish. We deliberately change the outer wall speed and observe the outcome. The screenshots use example data from the help shipped with 3DPPM v0.1.769; the settings are not universal printing recommendations.

## 1. Manage profiles and experiments

**Profile and experiment management** keeps the information for a printing task together: printer, filament, nozzle, slicer, parameters, experiments, status and ratings. You can see what has already been tested and which experiment is selected.

![Profile and experiment management showing workflow progress, experiment list, parameters and rating](images/demo/en/01-profile-management.png)

## 2. Create a profile

Start with a **3MF file**, a **JSON slicer profile**, a **3DPPM template**, or create a profile manually.

![Four ways to create a new profile](images/demo/en/02-create-profile.png)

Then define the primary goal, printing setup, parameters to be investigated and rating criteria. Our example focuses on **dimensional accuracy and surface finish**. Layer height and wall count remain unchanged.

![Profile editor with printing setup, print parameters, goal description and weighted rating criteria](images/demo/en/03-profile-definition.png)

## 3. Follow the guided workflow

3DPPM shows your progress and guides you from defining the profile through criteria, baseline and experiment ratings to completing the profile. The guided workflow makes it clear which steps are complete and which still need attention.

![Workflow progress with five phases: define profile, criteria and weights, baseline, rate experiments, complete profile](images/demo/en/04-guided-workflow.png)

**Your process:** Define profile → Define experiments → Print experiments → Rate experiments → Complete profile.

## 4. Define, print and rate experiments

Baseline V00 records the starting settings. For a further experiment, you can use an existing experiment as a starting point and deliberately change individual parameters. In V02 we reduce the outer wall speed from **60 to 40 mm/s**. Descriptions, notes and images record what was printed and observed.

![Edit an experiment showing the baseline and changed outer wall speed values](images/demo/en/05-edit-experiment.png)

After printing, rate the quality against the defined criteria or record measurements, target values and tolerances. Here, dimensional accuracy is evaluated using a measurement series.

![Measurement entry with target, tolerance, actual measurements and calculated deviations](images/demo/en/06-measurements.png)

## 5. Compare experiments and select the best

**Experiment evaluation and comparison** puts ratings, parameter values and changes side by side. In this example, V00 scores 2.5/5, V01 scores 3.5/5, and V02 scores 5/5. You decide which experiment best meets the goal and mark it with the gold star.

![Experiment evaluation with parameter comparison, rating comparison, chart and selected best experiment V02](images/demo/en/07-experiment-evaluation.png)

## 6. Complete and reuse the profile

**Profile evaluation** summarises the entire experimental series: goal achievement, quality rating, progress across experiments and final parameters. In this example, V02 delivers a good surface finish and a mean measurement of 20.00 mm. The final outer wall speed is documented as 40 mm/s.

![Completed profile with final print parameters, experiment development, quality evaluation and documented result](images/demo/en/08-profile-evaluation.png)

You keep not only the setting, but also the knowledge of **why it was chosen**. The completed profile can serve as the starting point for further experiments, be reused through the available export functions, or be shared as a 3DPPM profile.

## Try it yourself

- [Download 3DPPM](https://github.com/speedy764/3DPPM-Community/releases)
- [Getting started](GETTING_STARTED.en.md) · [FAQ](FAQ_EN.md)
- [Share experiences, questions and feature requests with the community](https://github.com/speedy764/3DPPM-Community/issues)
