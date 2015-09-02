This is some documentation written by CDW with the purpose of providing some insight into the design of the CARMA plug-in tool. It also has some discussion of the points in the architecture that provide access to either the underlying CARMA project, or the Eclipse plug-in UI thread.

## Overview of the tool.

![Work flow](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/Workflow.png)

The current state of the tool provides the modeller with an Editor in which they can design a model, a Simulator, and some UI tools for creating simulations.

The CARMA plugin tool
* xtext
* ms
* ui
* Tests
* Resources

## The packages that create the work flow

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/WorkflowPackages.png)

## The threads of the workflow

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/WorkflowThreads.png)

## Summary workflow

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/WorkflowFull.png)

## xText / Editor / Italy

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/xText.png)

xText
* editor (.carma)
* validator, and type checking
* code generator (.java)
* CarmaSystem

## Simulator / Italy

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/simulation.png)

MS
* Simulator

## ExperimentJob / Edinburgh

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/ExperimentJob.png)

## Experiment Wizard

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/Experiment%20Wizard.png)

UI
* Wizard
* Views

## Laboratory View

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/Laboratory%20View.png)

## Experiment Results View

![](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/handOver/Experiments%20Result%20View.png)

## Better statistical presentation

## Project configuration
Tests/Resources
* packages used to test the tool
* resources like screenshots used on this wiki










