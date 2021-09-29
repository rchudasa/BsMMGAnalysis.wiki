## Run2 2018 UL conditions
- ### Flat pT photon sample 
  CMSSW_10_6_20
  - [GEN-SIM Script](https://github.com/rchudasa/Bs2MuMuGamma/blob/main/mcProduction/GENToSIM_2018_cfg.py)
  - [DIGI-RAW Script](https://github.com/rchudasa/Bs2MuMuGamma/blob/main/mcProduction/DIGIToRaw_noPU2018_cfg.py)
  - [AODSIM Dataset](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FSinglePhotonFlatPt1To20_GENSIM_Run2018%2Frchudasa-crab_SinglePhotonFlatPt1To20_default_RecoAOD_Run2018-648c701074ba72c4e16eb15dae8f7a8f%2FUSER&instance=prod/phys03)
  - For low pT threshold customization checkout the https://github.com/rchudasa/Bs2MuMuGamma repo. 
     - [AODSIM Dataset](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FSinglePhotonFlatPt1To20_GENSIM_Run2018%2Frchudasa-crab_SinglePhotonFlatPt1To20_RecoAOD_Run2018-d48d3ae33a83287d507e004307cac9d6%2FUSER&instance=prod/phys03)
- ### Flat pT electron sample 
  - GEN-SIM : [/DoubleElectronFlatPt1To20_GENSIM_Run2018/rchudasa-crab_DoubleElectronFlatPt1To20_GENSIM_Run2018-ac9673766c1aec8e2155fea161b26af7/USER](https://cmsweb.cern.ch/das/request?input=%2FDoubleElectronFlatPt1To20_GENSIM_Run2018%2Frchudasa-crab_DoubleElectronFlatPt1To20_GENSIM_Run2018-ac9673766c1aec8e2155fea161b26af7%2FUSER&instance=prod%2Fphys03)
  - AOD : [/DoubleElectronFlatPt1To20_GENSIM_Run2018/rchudasa-crab_DoubleElectronFlatPt1To20_RecoAOD_Run2018-648c701074ba72c4e16eb15dae8f7a8f/USER](https://cmsweb.cern.ch/das/request?input=%2FDoubleElectronFlatPt1To20_GENSIM_Run2018%2Frchudasa-crab_DoubleElectronFlatPt1To20_RecoAOD_Run2018-648c701074ba72c4e16eb15dae8f7a8f%2FUSER&instance=prod%2Fphys03)
- ### Flat pT pion sample 
  - GEN-SIM : [/DoublePi0FlatPt1To20_GENSIM_Run2018_correctEta/rchudasa-crab_DoublePi0FlatPt1To20_GENSIM_Run2018_correctEta-fd99b7ab52e8e7d9d9b1e36213873f36/USER](https://cmsweb.cern.ch/das/request?input=%2FDoublePi0FlatPt1To20_GENSIM_Run2018_correctEta%2Frchudasa-crab_DoublePi0FlatPt1To20_GENSIM_Run2018_correctEta-fd99b7ab52e8e7d9d9b1e36213873f36%2FUSER&instance=prod%2Fphys03)     
  - DIGI-RAW : [/DoublePi0FlatPt1To20_GENSIM_Run2018_correctEta/rchudasa-crab_DoublePi0FlatPt1To20_DIGIRAW_Run2018_correctEta-90dc514e085fa459e583caaa5f197926/USER](https://cmsweb.cern.ch/das/request?input=%2FDoublePi0FlatPt1To20_GENSIM_Run2018_correctEta%2Frchudasa-crab_DoublePi0FlatPt1To20_DIGIRAW_Run2018_correctEta-90dc514e085fa459e583caaa5f197926%2FUSER&instance=prod%2Fphys03)
  - AOD: [/DoublePi0FlatPt1To20_GENSIM_Run2018_correctEta/rchudasa-crab_DoublePi0FlatPt1To20_RecoAOD_Run2018_correctEta-648c701074ba72c4e16eb15dae8f7a8f/USER](https://cmsweb.cern.ch/das/request?input=%2FDoublePi0FlatPt1To20_GENSIM_Run2018_correctEta%2Frchudasa-crab_DoublePi0FlatPt1To20_RecoAOD_Run2018_correctEta-648c701074ba72c4e16eb15dae8f7a8f%2FUSER&instance=prod%2Fphys03)

- ### QCD sample used for fake rate estimation
   We use officially produced AOD samples from pT 15-170 GeV for fake rate estimation. 
    ### EmEnriched samples
  - pT 15-20: /QCD_Pt-15to20_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v1/AODSIM
  - pT 20-30: /QCD_Pt-20to30_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v1/AODSIM
  - pT 30-50: /QCD_Pt-30to50_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 50-80: /QCD_Pt-50to80_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 80-120: /QCD_Pt-80to120_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 120-170: /QCD_Pt-120to170_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 170-300: /QCD_Pt-170to300_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM

    ### Non EmEnriched samples
  - pT 15-20: /QCD_Pt-15to20_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v1/AODSIM
  - pT 20-30: /QCD_Pt-20to30_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v1/AODSIM
  - pT 30-50: /QCD_Pt-30to50_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 50-80: /QCD_Pt-50to80_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 80-120: /QCD_Pt-80to120_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 120-170: /QCD_Pt-120to170_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM
  - pT 170-300: /QCD_Pt-170to300_EMEnriched_TuneCP5_13TeV_pythia8/RunIISummer19UL18RECO-106X_upgrade2018_realistic_v11_L1v1-v2/AODSIM

