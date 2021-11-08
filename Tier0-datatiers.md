## Repack
**Streamer files:**  T0 input files. Detector data sent from P5 to T0 by Storage Manager

**RAW:** Repacked detector data. First datatier that DAS is aware of. Used as input for PromtReco.
* Interested groups: Everyone

## Express
**Streamer files:** (See above).

**FEVT/FEVTHLTALL:** Output of `StreamExpress, ExpressCosmics, HLTMonitor` workflows
* Interested groups: HLT, Tracker

**ALCARECO:** Output of `ExpressAlignment` workflows
* Interested groups: AlCa

**RAW(Express version):** Output of `Calibration` workflows
* Interested groups: AlCa

**DQM:** 
* Interested groups: DQM

**Conditions files (HarvestCondition):** PCL files to be uploaded to CondDB. 
* Interested groups: AlCaDB

**Beamspot files (HarvestLumi)** Output of the Beamspot fit process during PCL.
* Interested groups: RC

## PromptReco
**RAW:** (See above)

**DQM:** 
* Interested groups: DQM

**RAW-RECO:**

**AOD:** Analysis Object Data.

**MINIAOD:** Mini Analysis Object Data. Reduced size/event compared to AOD.

**NANOAOD:** (Coming soon)