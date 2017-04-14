This extension provides the process and the tooling for Dataflow configuration on JEE and .NET Dataflow analysis in AIP.

# Supported AIP Versions 

AIP 7.3.x
AIP 8.0.x
AIP 8.1.x
AIP 8.2.x

# Introduction
This is the home page for *Dataflow SME kit*, a package containing material aimed to industrialize the required Dataflow configuration for *CAST AIP User Input check Dataflow Analysis*.
It is distributed as an extension, published on the Labs NuGet server.

# How to start ?
1. *Download* the extension
1. *Read* the CAST IQ session presentation (Product IQ Session - May 2016 - Dataflow - v01.02.pptx)
1. *Read* PSTS-SecurityAnalyzerTutorial.pdf
1. *Read* WwSEs-HowtoindustrializeDataflowblackboxcreationforAIP8.x.pdf (or the 7.3.x version)
1. *Train* yourself with sample source code and 90% of the configuration from folder [9. Training]
1. Material is classified in different folders.

# Content of this extension
## Content of [0. Documentation]
### WwSEs-HowtoindustrializeDataflowblackboxcreationforAIP8.x.pdf
### WwSEs-HowtoindustrializeDataflowblackboxcreationandcleanSecurityAnalyzer.log.secondaryonAIP7.3.x.pdf
### WwSEs-HowtoreadSecurityAnalyzerinonego.pdf
### WwSEs-ArchitecturereviewforDataflowanalysis.pdf
### WwSEs-Dataflowconfigurations.pdf
### WwSEs-DataflowTKB.pdf
### WwSEs-SampleDataflowanalysisLogbook-Shopizer.pdf

1. Content of [1. Patches for 8.x]
2. 8.0.1.01 (HF01 for 8.0.1 and 8.0.2)
2. 8.0.1.06 (HF06  for 8.0.1)
2. 8.1.0.05 (HF05 for 8.1.0)

1. Content of [3. LINQPad Queries]
2. 1.Clean.log.secondary.linq           for AIP 7.3.x mostly (Process#1).
2. 1bis. AllNoImplementationFound.linq  for AIP 8.0+, Process#2
2. 1old.Clean.log.secondary OLD.linq
2. 2.GenerateBlackboxXMLfromCSV.linq    for all AIP versions. Process#1 & Process#2.
2. 8.0.0ExploreCASTILwithC#.linq        a grasp of the CASTIL API. undocumented.

1. Content of [4. SQL external]
2. External_Java.SQL
2. External_NET.SQL

1. Content of [5. Blackbox for .NET]
several blackbox files for .NET applications.

1. Content of [6. Blackbox for JEE]
several blackbox files for JEE applications.

1. Content of [9. Training]
2. Source_Code_SDF_JEE_TRAIN_v2.1.0.rar                   --> source code to analyze your first application dataflow configuration
2. J2EE_blackboxes_AIP_8.1.0_SDF_JEE_TRAIN_v2.1.0.rar     --> solution for this exercise
2. WwSEs-SampleDataflowanalysisLogbook-SDF_JEE_TRAIN.pdf  --> analysis logbook (configuration steps) for this exercise