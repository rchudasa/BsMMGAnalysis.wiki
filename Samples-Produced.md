## Signal/Background Samples 
### Run II
- BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen (_Private MC_ GT : 106X_upgrade2018_realistic_v16_L1v1 )
  - [GEN-SIM](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bmmg_RunIISummer20UL18GENSIM-3bc1c59c73d03ee69576bd9aa822da9b%2FUSER&instance=prod/phys03)
  - [DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_DigiRawRun2UL18-9adadcc17762fca403271264a38b5935%2FUSER&instance=prod/phys03)  ,  [HLT](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_HLTRun2UL18-b403a189a2d057e62e59ed092120c7f4%2FUSER&instance=prod/phys03)
  - [RECO](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_PatRun2UL18-1fc3ecee7c51c31cd349cc9364673796%2FUSER&instance=prod/phys03) 
  - [MiniAOD](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_RecoRun2UL18-30c2008a2fc4ea0206d76ce8a5759bfe%2FUSER&instance=prod/phys03)
### Run III
- BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen (_Private MC_ GT : 112X_mcRun3_2021_realistic_v16 )
  - [GEN-SIM](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_gensim-1938d46c4962eb011d9697d6940c0213%2FUSER&instance=prod/phys03)
  - [DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_DigiRaw-e883a391f51bce07095a9ce0ff860c5b%2FUSER&instance=prod/phys03) 
  - [RECO](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_Run3RecoV2withEI-c14183ae4b9a18afa903d5b3117c46f0%2FUSER&instance=prod/phys03) 
  - [MiniAOD](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_Run3PAT-49e3c8b4e695ea253daa0a9ca234161e%2FUSER&instance=prod/phys03)


- BsToMuMuGamma  ( _for HLT Debug Studies_ )
  - DaughterIDs = cms.untracked.vint32(13, -13, 22), MaxEta = cms.untracked.vdouble(2.5, 2.5, 4.0), MinEta = cms.untracked.vdouble(-2.5, -2.5, -4.0), MinPt = cms.untracked.vdouble(3.5, 3.5, 1.0),
  - GEN-SIM , FEVTDBUGHLT 
  - has `generator` saved 
  - location : _[T3_TIFR]_ `/home/athachay/t3store3/data/store/mc/CMSSW_11_2_0_pre10/BsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8/`

### Particle Gun Samples
- Double Muon Flat pT 
  - CMSSW_11_2_0_pre10
  - eta [-2.6,2.7] , pt [1.0 , 30.0]
  - 60*2000 evt 
  - GEN-SIM , FEVTDBUGHLT , AODSIM  
  - has `generator` saved 
  - location : _[T3_TIFR]_ `/home/athachay/t3store3/data/store/mc/CMSSW_11_2_0_pre10/DoubleMuon` 

## Ntuples


### Run III

- For [BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen](https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_TSG-Run3Winter21GS-00096)
  - _**BsToMuMuGammaNTuplizer**_ : `http://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/`
  - _**BMM5 NTuplizer**_ : `/home/athachay/t3store3/data/store/mc/CMSSW_11_2_2_patch1/BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/Ntuples/Bmm5`
  - _**MergedBMMXntuples**_ : `https://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run3Studies/BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/Run3Winter21DRMiniAOD-FlatPU30to80FEVT_112X_mcRun3_2021_realistic_v16-v1/MergedBMMXNtuples/`

# Run II
## 
- For [BsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8%2FRunIIAutumn18DRPremix-102X_upgrade2018_realistic_v15-v1%2FAODSIM&instance=prod/global)   
  - _**BsToMuMuGammaNTuplizer**_ `/eos/cms/store/group/phys_heavyions/rchudasa/lowPT_photonReco/BsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8/ntuples_mmg_PVInfo`

- For [BsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2FRunIIAutumn18DRPremix-102X_upgrade2018_realistic_v15-v1%2FAODSIM&instance=prod/global)
  - _**BsToMuMuGammaNTuplizer**_ `/eos/cms/store/group/phys_heavyions/rchudasa/lowPT_photonReco/BsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen/ntuples_mm_PVInfo`

- For [/Charmonium/Run2018A-12Nov2019_UL2018_rsb-v1/AOD](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FCharmonium%2FRun2018A-12Nov2019_UL2018_rsb-v1%2FAOD&instance=prod/global)
  - _**BsToMuMuGammaNTuplizer**_ `http://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run2Studies/BsToMuMuGammaNtuples/Charmonium/crab_charmonium2018A_ntuplizer` 
  - _**BMM5 NTuplizer**_ `/eos/cms/store/group/phys_bphys/bmm/bmm5/NanoAOD/516/Charmonium+Run2018A-12Nov2019_UL2018_rsb-v1+MINIAOD`
  - _**MergedBMMXntuples**_ `/eos/home-a/athachay/workarea/data/BsToMuMuGamma/Run2Studies/MergedNtuples/BsToMuMuGammaNtuples/Charmonium/crab_charmonium2018A_ntuplizer/0000`  ,  `https://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run2Studies/MergedBMMXntuples/Charmonium/crab_charmonium2018A_ntuplizer/0000/`

### Merged Ntuples
 - Charmonium
   - 2018A : 
   - 2018B : /eos/cms/store/group/phys_bphys/athachay/bs2mmg/MergedNtuples/Data/Charmoniun/2018B
   - 2018C : /eos/cms/store/group/phys_bphys/athachay/bs2mmg/MergedNtuples/Data/Charmoniun/2018C
   - 2018D : /eos/cms/store/group/phys_bphys/athachay/bs2mmg/MergedNtuples/Data/Charmoniun/2018D

### Analysis Ntuples
- For Charmonium2018A 
  - [https://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run2Studies/AnalysisNtuples/](https://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run2Studies/AnalysisNtuples/)
