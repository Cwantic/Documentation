---
layout: default
title: Tee
nav_order: 5
parent: Finite Element Analysis
---

# Tee analysis

MetaPiping proposes a detailed analysis of tee.

After piping analysis, the tees can be examined.

![Image](../../Images/FEATee2.png)

* Select a load case or mode (1).
* Select the **stress** button (2).
* Select a tee by multi-selecting the 2 runs and the branch (3).
* Click on one of the **Analysis** buttons (4).

The **selection mode** is automatically set to **Element** when clicking on **stress** button.

The 3 elements can be selected in any order. For convenience, the element located directly behind the branch can be selected in place of the actual branch:

![Image](../../Images/FEATee3.png)

Click [here](https://documentation.metapiping.com/Analysis/FEA/#1-analysis) to have more information about *Elastoplastic*, *Pm+Pb* and *Fatigue* analysis.

## 1. Template

Only one template is proposed for the tee :

* 3D bricks : second order 20-node hexahedrons for curved volumetric element

If other analysis exists for the same **Tee**, the same **Load** and the same **Analysis type**, a window will appear.

Example:

![Image](../../Images/FEATee12.png)

* Select **New analysis** to start a new analysis from scratch.
* Or select an existing analysis to reopen it :

![Image](../../Images/FEATee13.png)

Some properties and results are shown.

Click OK to reload the analysis.

## 2. New analysis

![Image](../../Images/FEA0.png)

3 finite element analysis:

* ElastoPlastic
* Pm+Pb
* Fatigue

![Image](../../Images/FEATee16.png)

If you choose to create a **New analysis**, you have to define a name to the analysis (that doesn't already exist) :

![Image](../../Images/FEATee15.png)

The **Finite Element Analysis Window** appears (3D brick template).

![Image](../../Images/FEATee17.png)

* Select a configuration (1)
* Fill the properties (2)

### 2.1 Configurations

3 situations of tee are possible:

![Image](../../Images/FEATee1.png)

* Situation A: 90° tees with the same diameter for the run and the branch are accepted.
* Situation B: 90° tees with a branch diameter smaller than the run diameter are accepted.
* Situation C: Tees with an angle other than 90° are not accepted.

Depending on the situation and the configuration (see below), different properties are shown.

#### 2.1.1 Situation A

    90° tees with the same diameter for the run and the branch

1 possible configuration:

| Sketch e |
| -------- |
| ![Image](../../Images/BrickTeeE256x256.png) |
| ![Image](../../Images/FEATee8.png) |
| ![Image](../../Images/FEATee14.png) |

#### 2.1.2 Situation B

    90° tees with a branch diameter smaller than the run diameter

4 possible configurations:

| Sketch a | Sketch b | Sketch c | Sketch d |
| -------- | ---- | ---- | ---- |
| ![Image](../../Images/BrickTeeA256x256.png) | ![Image](../../Images/BrickTeeB256x256.png) | ![Image](../../Images/BrickTeeC256x256.png) | ![Image](../../Images/BrickTeeD256x256.png) |
| ![Image](../../Images/FEATee4.png) | ![Image](../../Images/FEATee5.png) | ![Image](../../Images/FEATee6.png) | ![Image](../../Images/FEATee7.png) |
| ![Image](../../Images/FEATee9.png) | ![Image](../../Images/FEATee9.png) | ![Image](../../Images/FEATee10.png) | ![Image](../../Images/FEATee11.png) |


### 2.2 Properties

Once the configuration selected, you have to fill some properties (example with Pm+Pb analysis - Sketch a):

![Image](../../Images/FEATee17.png)

> Rem: Pm+Pb and fatigue analysis need **Stress Classification Line** (SCL) location.
> The SLC lines on tee are located on the fillet angle with orange color.
> You can define the number of lines on 1/4 of branch and along the fillet.

The loads, material, diameters and wall thicknesses come directly from the piping model!

### 2.3 Meshing

Choose a **mesh size** and a **thickness division**, then click on **v** button.

#### 2.3.1 Situation A

    90° tees with the same diameter for the run and the branch

This situation proposes also a **Meshing mode**:

* Hexahedra
* Tetrahedra
* Hybrid

*A) Hexahedra meshing:*

![Image](../../Images/FEATee19.png)

After several seconds, the assembly is totally meshed.

![Image](../../Images/FEATee18.png)

All groups appears on the right. You can show/hide each group for a better visualization.

You can see the number of nodes and finite elements in the bottom of the screen:

This example: ![Image](../../Images/FEATee20.png)

The **Code_Aster** button is now available for a complete calculation.

*B) Tetrahedra meshing:*

![Image](../../Images/FEATee22.png)

Rem: The thickness division is not used for this meshing mode.

After several seconds, the assembly is totally meshed.

![Image](../../Images/FEATee21.png)

All groups appears on the right. You can show/hide each group for a better visualization.

You can see the number of nodes and finite elements in the bottom of the screen:

This example: ![Image](../../Images/FEATee23.png)

Rem: The number of element in the thickness depend on the mesh size:

![Image](../../Images/FEATee27.png)

The **Code_Aster** button is now available for a complete calculation.

*C) Hybrid meshing:*

![Image](../../Images/FEATee25.png)

After several seconds, the assembly is totally meshed.

![Image](../../Images/FEATee24.png)

All groups appears on the right. You can show/hide each group for a better visualization.

You can see the number of nodes and finite elements in the bottom of the screen:

This example: ![Image](../../Images/FEATee26.png)

The **Code_Aster** button is now available for a complete calculation.

*D) Interior fillet option:*

In the settings, an option let the user choose if the interior of the fillet is a surface receiving the branch loading or not.

| Option 1 | Option 2 |
| -------- | ---- |
| ![Image](../../Images/FEATee28.png) | ![Image](../../Images/FEATee29.png) |
| ![Image](../../Images/FEATee31.png) | ![Image](../../Images/FEATee30.png) |

#### 2.3.2 Situation B

    90° tees with a branch diameter smaller than the run diameter

Choose a **mesh size** and a **thickness division**, then click on **v** button.

![Image](../../Images/FEATee32.png)

This situation proposes only an **Hexahedra meshing**:

![Image](../../Images/FEATee33.png)

### 2.4 Finite element analysis

Click on the **Code_Aster** button to launch a detailed calculation (1):

Colored results appears with a corresponding legend (2).

![Image](../../Images/FEATee34.png)

A result panel appears where the type of results can be choose and some informations are shown (3).

Type of results in *ElastoPlastic* analysis:

| Property | Unit Metric | Unit USA | Remark |
| -------- | ---- | ---- | ---- |
| Groups | - | - | |
| Displacements | mm | in | Use **Factor** to amplify the deformation |
| Stresses | N/mm² | ksi | |
| Strains | % | % | |
| Iso-displacements | mm | in | Use **Factor** to amplify the deformation |
| Iso-stresses | N/mm² | ksi | |
| Iso-Strains | % | % | |

Type of results in *Pm+Pb* analysis:

![Image](../../Images/FEATee40.png)

| Property | Unit Metric | Unit USA | Remark |
| -------- | ---- | ---- | ---- |
| Groups | - | - | |
| Displacements | mm | in | Use **Factor** to amplify the deformation |
| Stresses | N/mm² | ksi | |
| Iso-displacements | mm | in | Use **Factor** to amplify the deformation |
| Iso-stresses | N/mm² | ksi | |

The *Pm Max Ratio* and *Pm+Pb Max Ratio* are calculated and located at one of the SCL (Pm in red - Pm+Pb in green).

![Image](../../Images/FEATee39.png)

You can open the **B3200** report by pressing the small *Folder* button that show the evaluation of **Pm** and **Pm+Pb** at each *Stress Classification Line*.

Type of results in *Fatigue* analysis:

![Image](../../Images/FEATee38.png)

| Property | Unit Metric | Unit USA | Remark |
| -------- | ---- | ---- | ---- |
| Groups | - | - | |
| Temperatures | °C | °C | |
| Displacements | mm | in | Use **Factor** to amplify the deformation |
| Stresses | N/mm² | ksi | |
| Iso-Temperatures | °C | °C | |
| Iso-displacements | mm | in | Use **Factor** to amplify the deformation |
| Iso-stresses | N/mm² | ksi | |

All result can be shown with a selected *Transient* and a selected *Time step*.

The *Usage Factor Max* is calculated and located at one of the SCL.

You can see an animation of the result by pressing the small **play** button.

You can select the groups to be shown. Special group A, B, C and D let you hide quarter of the tee for a better view (4).

### 2.5 Report

A report can be generated based on a template and "*tables*" file.

![Image](../../Images/FEA16.jpg)

* Select a template (**open** button) or edit template (**pencil** button) (1).
* Select a *tables* file (**open** button) (2).
* Click on the **Report** button to generate the report (3).

> Use the default template Cwantic_FEA_Piping_template_SI

> The template is copy from the settings to the analysis' directory and can be locally modified before report generation (requires Microsoft Word).

The **select document window** (example for table) :

![Image](../../Images/FEA15.jpg)

* Select the document (1)
* Click OK (2)

After generation, the report receive the name of the analysis. 

You can **edit** the final report by clicking on the **pencil** button (requires Microsoft Word) :

![Image](../../Images/FEAReducer10.png)

Click [here](https://documentation.metapiping.com/Settings/Reporting.html) to have more information about the reporting mechanism.

#### 2.5.1 Keywords

The keyword is useful to make a correspondence between the **template** and the **table** document but with specific decorators :

    $$keyword$$ for the template
    [keyword] for the table


| Keyword | Description | Remark |
| -------- | ---- | ---- |
| STUDY NAME | The name of the current study | No table |
| ANALYSIS NAME | The name of the current analysis | No table |
| PICTURE | Take a picture (§5.2) | No table |
| CONFIG PICTURE | The picture of the current config | No table |
| MESH RESULTS | The list of all mesh results | table [MESH RESULTS] |
| CONFIGURATION NAME | The name of the current configuration | No table |
| ELEMENT PROPERTIES | The element properties | table [ELEMENT PROPERTIES] |
| MESH SIZE | The meshing properties | table [MESH SIZE] |
| ELEMENTNAME | The name of the current element | No table |
| LOADCASE | The current load case | No table |
| STATIC EQUILIBRIUM | The static equilibrium value | No table |
| DISPLACEMENT MAX | The displacement max | No table |
| STRESS MAX | The stress max | No table |
| STRAIN MAX | The strain max | No table |
| FASTENER RATIO MAX | The max ratio on all fasteners | No table |

>CONFIG PICTURE for tee 'Sketch e' =

![Image](../../Images/FEATee36.png)

#### 2.5.2 Picture

It is possible to include pictures in the report with use of the keyword **PICTURE**.

When the software encounters this keyword, it simply makes a screenshot of the 3D engine.

It is possible to change the kind of visualization via a **JSON structure** just after the keyword separated by a semicolon character :

    $$PICTURE;{...}$$

JSON parameters :

| Parameter | Description | Default value |
| -------- | ---- | ---- |
| Groups | An array of visible group name | Empty list = all groups will be visible |
| View | Orientation of the camera | 35 (= FrontFaceTopLeft - see below) |
| ResultType | Result category | 0 (= Group - see below) |
| Factor | Amplification factor of the displacements | 1 |
| Dim | 1 = show dimensions | 1 |

View values :

        Front                   = 0
        Right                   = 1
        Rear                    = 2
        Left                    = 3
        Top                     = 4
        Bottom                  = 5
        Isometric               = 6
        Dimetric                = 7
        Trimetric               = 8
        FrontFaceBottom         = 9
        FrontFaceRight          = 10
        FrontFaceTop            = 11
        FrontFaceLeft           = 12
        RightFaceBottom         = 13
        RightFaceRight          = 14
        RightFaceTop            = 15
        RightFaceLeft           = 16
        BackFaceBottom          = 17
        BackFaceRight           = 18
        BackFaceTop             = 19
        BackFaceLeft            = 20
        LeftFaceBottom          = 21
        LeftFaceRight           = 22
        LeftFaceTop             = 23
        LeftFaceLeft            = 24
        BottomFaceBottom        = 25
        BottomFaceRight         = 26
        BottomFaceTop           = 27
        BottomFaceLeft          = 28
        TopFaceBottom           = 29
        TopFaceRight            = 30
        TopFaceTop              = 31
        TopFaceLeft             = 32
        FrontFaceBottomLeft     = 33
        FrontFaceBottomRight    = 34
        FrontFaceTopLeft        = 35
        FrontFaceTopRight       = 36
        BackFaceBottomLeft      = 37
        BackFaceBottomRight     = 38
        BackFaceTopLeft         = 39
        BackFaceTopRight        = 40

Result type values :

        Group = 0
        Displacement = 1
        Stress = 2
        Strain = 3
        Compression = 4
        IsoDisplacement = 5
        IsoStress = 6
        IsoStrain = 7
        IsoCompression = 8

Example for a displacement view :

![Image](../../Images/FEATee35.png)

```
    $$PICTURE;{“ResultType”:1,“View”:36,“Dim”:0,“Groups”:[“B”,“C”,“D”]}$$
```

>ResultType = 1 for a "Displacement" view

>View = 36 for a FrontFaceTopRight view (Only TOP + FRONT + RIGHT faces of the gray cube are visible)

>Dim = 0 will hide the dimensions

>Groups = ["B", "C", "D"] will show only these groups (and not "A")

## 3. Conclusion

The analysis is terminated.

You can keep this analysis on disk by closing the window and answer **Yes** to the question :

![Image](../../Images/FEA19.jpg)

This analysis will be proposed on the window of §1 for the same element, load and template.
