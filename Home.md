>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Dataflow SME kit" by IT professionals experienced in operating CAST AIP platform for Application analysis.
***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

This extension provides **the process and the documentation** for Dataflow configuration on JEE and .NET analysis in AIP.
Newest versions of AIP - 8.3.3 and above - are highly recommended.

# Supported AIP Versions 
| AIP version       | supported | comment                                                   |
| ----------------- |:---------:|-----------------------------------------------------------|
| **AIP 8.3.3+**    | `Yes`     | Use Process#3, automated blackboxing of external methods  |
| AIP 8.2.x         | `Yes`     | Use Process#2, approach in one go                         |
| _AIP 8.1.x_ (EOM) | *Yes*     | Use Process#2, approach in one go                         |
| _AIP 8.0.x_ (EOM) | *Yes*     | Use Process#2, approach in one go                         |
| _AIP 7.3.x_ (EOM) | Yes       | Use Process#1, iterative approach from the .log.secondary |

*Yes* ==> some early versions require a patch to run correctly, see folder [1. Patches for 8.x]

# Introduction
This is the home page for **Dataflow SME kit**, a package containing material aimed to industrialize the required Dataflow configuration for **CAST AIP User Input check Dataflow Analysis**.
It is distributed as an extension, published on the **Labs** NuGet server.

# How to start ?
1. **Download** the extension
1. **Read** the CAST IQ session presentation (Product IQ Session - May 2016 - Dataflow - v01.02.pptx)
1. **Read** WwSEs-Dataflow onboarding process for AIP 8.3.3+.pdf
1. **Train** yourself with sample source code and 90% of the configuration from folder [9. Training]
1. Material is classified in different folders.

# Content of this extension
## Content of [0. Documentation]
1. **WwSEs-Dataflow onboarding process for AIP 8.3.3+.pdf**
1. **WwSEs-HowtodefinealternateinputmethodsoralternatetargetmethodsincaseofunsupportedpresentationorSOAframework.pdf**
1. **WwSEs-Dataflow - when do you need to create blackbox.pdf**
1. **WwSEs-CopyofDataflowin8.3.0-whatisnew.pdf**
1. WwSEs-HowtoindustrializeDataflowblackboxcreationforAIP8.x.pdf
1. WwSEs-HowtoindustrializeDataflowblackboxcreationandcleanSecurityAnalyzer.log.secondaryonAIP7.3.x.pdf
1. WwSEs-HowtoreadSecurityAnalyzerinonego.pdf
1. **WwSEs-ArchitecturereviewforDataflowanalysis.pdf**
1. WwSEs-Dataflowconfigurations.pdf                  --> the page that present the blackbox available in folders 5. and 6.
1. WwSEs-DataflowTKB.pdf
1. MYAPP_MethodsToBlackbox_iteration#1.xlsx
1. Alternate_input_methods_preparation.xlsx

## Content of [1. Patches for 8.x]   **- Removed in version 3.0.0**
1. 8.0.1.01 (HF01 for 8.0.1 and 8.0.2)
1. 8.0.1.06 (HF06  for 8.0.1)
1. 8.1.0.05 (HF05 for 8.1.0)

## Content of [3. LINQPad Queries]
1. 1.Clean.log.secondary.linq           -->   for AIP 7.3.x mostly (Process#1).
1. 1bis. AllNoImplementationFound.linq  -->   for AIP 8.0.0 to 8.3.2, Process#2
1. 1old.Clean.log.secondary OLD.linq
1. 2.GenerateBlackboxXMLfromCSV.linq    -->   for all AIP versions. Process#1 & Process#2.
1. 8.0.0ExploreCASTILwithC#.linq        -->   a grasp of the CASTIL API. undocumented.
1. 4.Review on-the-fly BBing decisons from SecurityAnalyzer.log.linq   --> list the decisions made by DFrunner

## Content of [4. SQL external]
1. External_Java.SQL
1. External_NET.SQL

## Content of [5. Blackbox for .NET]
several blackbox files for .NET applications.

## Content of [6. Blackbox for JEE]
several blackbox files for JEE applications.

## Content of [9. Training]
1. Source_Code_SDF_JEE_TRAIN_v2.1.0.rar                   --> source code to analyze your first application dataflow configuration
1. J2EE_blackboxes_AIP_8.1.0_SDF_JEE_TRAIN_v2.1.0.rar     --> solution for this exercise
1. WwSEs-SampleDataflowanalysisLogbook-SDF_JEE_TRAIN.pdf  --> analysis logbook (configuration steps) for this exercise
1. WwSEs-SampleDataflowanalysisLogbook-Shopizer.pdf       --> sample analysis log book for Shopized (JEE) Dataflow analysis.
1. WwSEs-SampleDataflowanalysisLogbook-RecipePortal.pdf   --> sample analysis log book for Recipe Portal (.NET) Dataflow analysis.

## Release Notes

## Version 3.0.0 Release Notes
* First release for 8.3.3+

## Version 3.0.1 Release Notes
* Updates in 3 pages, delivered as .pdf suffixed by -UPDATED
* Documentation on how run DataflowRunner in BAT script (see Process page in pdf above)
* New LINQPad script (4. ) to list the decisions made by the DataflowRunner

## Version 3.0.2 Release Notes     
* Updates in **6 pages**, delivered as .pdf suffixed by -UPDATED     

## Version 3.0.3 Release Notes     
* Updates in **7 pages**, delivered as .pdf suffixed by -UPDATED      
* This release describes AIP 8.3.x up to 8.3.10. With 8.3.11, the log will move to another location.    

## Version 3.1.0 Release Notes 
* Updates in X pages, delivered as .pdf suffixed by -UPDATED       

## Version 3.1.1 Release Notes
* Updates in 6 pages, delivered as .pdf suffixed by -UPDATED     
* New article : 6. Sanitization and Co - how to protect from injection flaws and how to define them in AIP     
* New article : 6bis. Default sanitization configuration     
* This release describes AIP 8.3.x up to *8.3.16*.     

## Version 3.2.0 Release Notes (in preparation )
* Updates in X pages, delivered as .pdf suffixed by -UPDATED    
* New article : 9. How to speed up DataflowRunner step
* This release describes AIP 8.3.x up to *8.3.12*.     



Upside - Backlog for next releases 
* Extension point after_snapshot, to generate a report of the main items found in SecurityAnalyzer_xxxx.log      