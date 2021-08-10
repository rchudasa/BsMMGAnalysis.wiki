## Signal/Background Samples 
### Run II
### Run III
- BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen (_Private MC_ GT : XX)
  - [GEN-SIM](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_gensim-1938d46c4962eb011d9697d6940c0213%2FUSER&instance=prod/phys03)
  - [DIGI-RAW](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2Fathachay-crab_bs2mmg_DigiRaw-e883a391f51bce07095a9ce0ff860c5b%2FUSER&instance=prod/phys03) 
  - [RECO]() [MiniAOD]()


- BsToMuMuGamma
  - DaughterIDs = cms.untracked.vint32(13, -13, 22),
  - MaxEta = cms.untracked.vdouble(2.5, 2.5, 4.0),
  - MinEta = cms.untracked.vdouble(-2.5, -2.5, -4.0),
  - MinPt = cms.untracked.vdouble(3.5, 3.5, 1.0), 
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
- Single Muon with a Single Photon in the cone of deltaR 1.4
  - pT of Muon [40,70] , eta  of Muon [-2.5,2.5]
  - pT of Gamma [0.45*,60] , eta  of Gamma [-3.0,3.0]
  - deltaR(Mu,Gamma) [0.0,1.2]

## Ntuples
### Run II
- For [BsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8%2FRunIIAutumn18DRPremix-102X_upgrade2018_realistic_v15-v1%2FAODSIM&instance=prod/global)   
  - _**BsToMuMuGammaNTuplizer**_ `/eos/cms/store/group/phys_heavyions/rchudasa/lowPT_photonReco/BsToMuMuGamma_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-evtgen-pythia8/ntuples_mmg_PVInfo`

- For [BsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FBsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen%2FRunIIAutumn18DRPremix-102X_upgrade2018_realistic_v15-v1%2FAODSIM&instance=prod/global)
  - _**BsToMuMuGammaNTuplizer**_ `/eos/cms/store/group/phys_heavyions/rchudasa/lowPT_photonReco/BsToMuMu_BMuonFilter_SoftQCDnonD_TuneCP5_13TeV-pythia8-evtgen/ntuples_mm_PVInfo`

- For [/Charmonium/Run2018A-12Nov2019_UL2018_rsb-v1/AOD](https://cmsweb.cern.ch/das/request?input=dataset%3D%2FCharmonium%2FRun2018A-12Nov2019_UL2018_rsb-v1%2FAOD&instance=prod/global)
  - _**BsToMuMuGammaNTuplizer**_ `http://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuGamma/Run2Studies/BsToMuMuGammaNtuples/Charmonium/crab_charmonium2018A_ntuplizer` 
  - _**BMM5 NTuplizer**_ `/eos/cms/store/group/phys_bphys/bmm/bmm5/NanoAOD/516/Charmonium+Run2018A-12Nov2019_UL2018_rsb-v1+MINIAOD`

### Run III

- For [BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen](https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_TSG-Run3Winter21GS-00096)
  - _**BsToMuMuGammaNTuplizer**_ : `http://se01.indiacms.res.in/dpm/indiacms.res.in/home/cms/store/user/athachay/BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/`
  - _**BMM5 NTuplizer**_ : `/home/athachay/t3store3/data/store/mc/CMSSW_11_2_2_patch1/BsToMuMuG_MuGFilter_SoftQCDnonD_TuneCP5_14TeV-pythia8-evtgen/Ntuples/Bmm5`

