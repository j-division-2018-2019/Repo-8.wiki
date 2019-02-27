## Clustering of subsystems:
![screenshot 34](https://user-images.githubusercontent.com/47129364/53484092-02100880-3aa9-11e9-8598-b1f95c1f4cce.png)


## Weight assigned to prioritized objective:
Objective|Weightage
-|-
Accuracy|9
Rugged|7
Portability|5
Affordability|3
Aesthetics|2


## Pugh Chart:
Objective|Weightage|Design 1|Design 2|Design 3|Design 4
-|-|-|-|-|-
Accuracy|9|-|++|+|Datum
Rugged|7|0|0|0|Datum
Portability|5|--|-|-|Datum
Affordability|3|-|-|-|Datum
Aesthetics|2|+|+|+|Datum
negative score|-|-22|-8|-8|0
positive score|-|2|20|11|0
total|-|-20|18|3|0

## Justification:
Design|Objective|Score given|Justification
-|-|-|-
1|Accuracy|-1|From a bulk input providing single button for sorting will not be easier for the inclined cylindrical tube as compared to model 4 since there are chances of flipping.
-|Rugged|0|Not comparable to model 4.
-|Portability|-2|Because of the inclined cylindrical tube the model is not better than Model 4 in portability.
-|Aesthetics|1|Model 4 is very simple in appearance as compared to this model.
-|Affordability|-1|Model 4 does not contain any extra components other than the basic components required hence, it is cheaper.
2|Accuracy|2|It is highly efficient to convert bulk input into single input and so to maintain accuracy in sorting.
-|Rugged|0|Not comparable to model 4.
-|Portability|-1|Model 4 is much easy to carry as compared to this model.
-|Affordability|-1|Model 4 does not contain any extra components other than the basic components required hence, it is cheaper.
-|Aesthetics|1|Because of the vibratory bowl this model is more attractive than model 4.
3|Accuracy|1|The automatic turntable is able to generate single input more efficiently as compared to model 4.
-|Rugged|0|Not comparable to model 4.
-|Portability|-1|Because of turntable model 4 is much easy to carry as compared to this model.
-|Affordability|-1|Model 4 does not contain any extra components other than the basic components required hence, it is cheaper.
-|Aesthetics|1|Model 4 is very simple in appearance as compared to this model.
4|Accuracy|0|Datum
-|Rugged|0|Datum
-|Portability|0|Datum
-|Affordability|0|Datum
-|Aesthetics|0|Datum

## Selected Design:

## Identified List of Subsystems:
S.No.|Subsystem 
-|-
1.|Storing 
2.|Detection
3.|Sorting
4.|Dispensing
5.|Notifying and displaying count


## Interaction Details:
Material interaction: Solids,liquids, and gases that flow from one subsystem to the next.

Energy interaction: Energies that must be transmitted or shielded between sub systems.

Data interaction: Signals(tactile, acoustic, electrical, visual, etc.) that must be processed from one subsystem to the next.

Spatial interaction: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems.

## System Interaction Details Table:
Sub System 1:

Interaction|sub system 2|sub system 3|sub system 4|sub system 5
-|-|-|-|-
Energy interaction|0|0|0|0
Data interaction|0|0|0|0
Material interaction|1|0|0|0
Spatial interaction|1|0|0|0

Sub System 2:

Interaction|sub system 1|sub system 3|sub system 4|sub system 5
-|-|-|-|-
Energy interaction|0|0|0|0
Data interaction|0|1|0|0
Material interaction|1|1|0|0
Spatial interaction|0|1|0|0

Sub System 3:

Interaction|sub system 1|sub system 2|sub system 4|sub system 5
-|-|-|-|-
Energy interaction|0|0|0|0
Data interaction|0|1|1|0
Material interaction|0|1|1|0
Spatial interaction|0|1|1|0

Sub System 4:

Interaction|sub system 1|sub system 2|sub system 3|sub system 5
-|-|-|-|-
Energy interaction|0|0|0|0
Data interaction|0|0|1|1
Material interaction|0|0|1|1
Spatial interaction|0|0|1|0

Sub System 5:

Interaction|sub system 1|sub system 2|sub system 3|sub system 4
-|-|-|-|-
Energy interaction|0|0|0|0
Data interaction|0|0|0|1
Material interaction|0|0|0|1
Spatial interaction|0|0|0|0



