In this page I'll explain the main analysis for the mutau channel of the high mass LFV search for new physics. With this, you will obtain distributions for mass/eta/phi/etc. in 5 data regions: 

* Signal (high Mt)

* Low Mt - OS

* Low Mt - SS

* Low Mt with 2 b jets (TT control)

* High Mt with 2 b jets (TT control)

Note that the TT regions overlap with the others.

Disclaimer: the code is badly structured as it was written on the fly with many changes added as required by the needs of the analysis. Things may not work as expected. Please write me if you have any questions.


# Overview of the workflow

The structure of the workflow is as follows:

* Run "data+background" jobs. This will produce data and background histograms for the 5 data regions, and the only background missing is the jet->tau fakes. The histograms in the Low Mt OS and Low Mt SS regions will allow to calculate the fake rates.

* Calculate the fake rate from the histograms in the Low Mt OS and Low Mt SS regions you just produced.

* Run "fake tau" jobs, which produce data and background histograms where each event is weighted by its corresponding fake rate. This will later allow you to get the fake tau distributions.

* Run "signal" jobs, which produce signal histograms in the same way as the "data+background" jobs.

* Merge the job outputs into the same file, ready to draw plots or ready to be sent to Sebastian for limit setting.


# Compilation of *.cc code

Compile your `code.cc` by running either

`./Make.sh code.cc` (generic code)

or

`./Make_withPDF.sh code.cc` (code with `#include "SF_and_systematics.cc"` or `#include "IIHEAnalysis_2018.h"` in the beginning)

This will produce an executable called `code.exe`.



# The analysis code `HighMassLFVMuTau.cc`

`HighMassLFVMuTau.cc` is the main analysis code. It loops over all events of the input root file you give it and creates histograms for the signal region (+ 4 other regions). It can be run in two modes: one where the tau doesn't pass the DeepTau Tight WP and event-by-event fake rates are applied, and one where the tau passes DeepTau Tight and no fake rate is appled. The code takes either 4 or 5 arguments to be run. 4 arguments in 2016, 5 in 2017-18, with the extra argument allowing for sample-by-sample PU reweighting.

2016 template:

`./HighMassLFVMuTau.exe tag-ProcessName.root /path/to/input/file/inputfile.root ControlRegion DataType`

2017-18 template:

`./HighMassLFVMuTau.exe tag-ProcessName.root /path/to/input/file/inputfile.root ProcessName ControlRegion DataType`

where

* `tag-ProcessName.root` is the name of the output file. The "tag" part is arbitrary and chosen by you but please write the process name just before the ".root" part. This is important for assigning the correct PDF names for the ZPrime signal.

* `/path/to/input/file/inputfile.root` is the name of your input file.

* `ProcessName` is the name of your process. It should match the name of a ROOT file in the mc_pu folder. This argument is only used for the 2017-18 codes, not the 2016 code. This argument is only used for the sample-by-sample PU reweighting.

* `ControlRegion` determines whether the tau fails or passes the DeepTau Tight WP and whether you apply event-by-event fake rate weights or not. There are two non-obsolete options: `CR100` (passes DeepTau Tight, no fake rate) and `CR101` (fails DeepTau Tight, fake rate applied). The `CR100` mode also includes events which fail DeepTau Tight, but only for the 2D histograms used to calculate the fake rate.

* `DataType` is a kind of less precise version of `ProcessName`. It's used to determine which scale factors should be applied, and to cut high mass events from inclusive MC files. If you're running over data, use "data". For inclusive DY, use "DYinc". Otherwise I refer you to `scripts_jobs/MainScripts/datasets.py` and `scripts_jobs/MainScripts/datasets_signal.py` for up-to-date data types for each kind of input file.

An example running over a 2018 signal file:

`./HighMassLFVMuTau.exe out17ZPrime_1000.root /user/dbeghin/Work/MuTauHighMass_2018/HighMassLFVMuTau/SignalSplit/Out_ZPrime_1000/split3ZPrime_1000D.root ZPrime_1000 CR100 ZPrime`


## Adding more histograms

If you wish to add new histograms to the code, first jump to the part where histograms are created and give your histogram name as well as its x-axis range:

`vector<TString> histo_names;               vector<int> nBins;     vector<float> x_min,   x_max;`

`histo_names.push_back("ev_Mvis");          nBins.push_back(8000); x_min.push_back(0);    x_max.push_back(8000);`

Then at the end of the file you need to fill your histogram:

`h[l_value][k_syst][jTauN][0]->Fill(vis_p4.M(), final_weight);`

Replace `vis_p4.M()` with the variable you want to fill the histogram with. Replace the `[0]` with the integer corresponding to the position of your histogram in the `histo_names` vector. Make sure that all histograms are assigned the correct integers (yes, I know it's annoying to do this manually, I didn't know how to use maps when I wrote this).

That's all you need to do, the histogram writing at the end of the file doesn't need to be changed since it's all handled by vectors.



# Run "data+background" jobs

These jobs will run the analysis code `HighMassLFVMuTau.cc` in the control region `CR100`. Make sure you compiled `HighMassLFVMuTau.cc` after your latest changes. Also make sure that the folder `HighMassLFVMuTau/SignalRegion_CR100/` exists and that it's empty apart from a few python scripts.

Then

`cd scripts_jobs`

`source purge_jobs.sh` (remove scripts and information about previous jobs)

`cd MainScripts`

Open `make_submit_script_HighMassLFVMuTau_signalregion.py` if running in 2017-18 (`make_submit_script_HighMassLFVMuTau_signalregion2.py` for 2016). Cross check the code folder, the name of the code, the control region, the output folder, the CMSSW release location, the proxy and walltime. In 2016 this information isn't so well organized, so you'll need to go through all of the file to change things (sorry).

Open `datasets.py` (or `datasets2017.py` or `datasets2018.py` depending on your year) and uncomment all the samples you want to run on and comment all the samples you don't want to use. Don't try to run over signal samples here, this will cause errors.

Run the job creation code: `python make_submit_script_HighMassLFVMuTau_signalregion.py` in 2017-18 (`python make_submit_script_HighMassLFVMuTau_signalregion2.py` in 2016).

Submit: `source bigsub.sh`

Check for errors as the jobs are running:

`cd ..`

`python look_for_errors.py`

Then look at the output *.txt files.


## When the jobs are done

When the jobs are done, go to the `HighMassLFVMuTau/SignalRegion_CR100/` folder.

Open `make_hadd_jobs.py` and assign the variable `folder` with the output of the command `pwd` (your current working directory) if you haven't done so already.

Open `datasets201X.py` and make sure the samples you ran over are uncommented.

Then create the jobs: `python make_hadd_jobs.py`

Submit them: `big-submission Submit_hadd.sh`

Look for hadd errors: `python look_for_errors.py`

When all hadd jobs are done, you need to merge the data histos manually: `hadd -f Arranged_data/data.root Arranged_data/data_*.root`


# Calculate the fake rate

In the base folder, run `merge_histos_into_single_file_fakerate_MtLow.cc` (compile it if you haven't already):

`./merge_histos_into_single_file_fakerate_MtLow.exe`

This will create a root file `Figures/histos_fakerate_MtLow.root` with the 2D histos used as inputs for the fake rate calculation. The MC processes are rescaled.

Then run the fake rate calculator:

`./GetFakeRate_unfactorised_MtLow.exe`

This will create a root file `HighMassLFVMuTau/fakerate_unfactorised_MtLow.root` with 2D fake rates (x-axis: tau pt, y-axis: ratio) for barrel/endcap and for each of the systematic errors (+nominal).

Copy the output root file to the `Reweighting` directory so that it can be used by the `HighMassLFVMuTau.cc` code: `cp HighMassLFVMuTau/fakerate_unfactorised_MtLow.root Reweighting/`

If you want to draw the fake rates:

`cd Figures`

`python Draw_pretty_fakerate_2d.py`


# Run "fake tau" jobs

The procedure is very similar to [running "data+background" jobs](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#run-databackground-jobs).

Differences:

Make sure the `HighMassLFVMuTau/Faketaus_CR101/` folder exists and is empty apart from a few python scripts.

Use the script `scripts_jobs/MainScripts/make_submit_script_HighMassLFVMuTau_faketaus.py` in 2016 (`scripts_jobs/MainScripts/make_submit_script_HighMassLFVMuTau_taufakes.py` in 2017-18).

## When the jobs are done

Same as as for ["data+background"](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#when-the-jobs-are-done).



# Run "signal" jobs

The procedure is very similar to [running "data+background" jobs](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#run-databackground-jobs).

Make sure the `HighMassLFVMuTau/SignalRegion_CR100/` folder exists and doesn't contain signal outputs. The folder won't be empty since it will already have data and background outputs.

Use the script `scripts_jobs/MainScripts/make_submit_script_HighMassLFVMuTau_puresignal.py`.

Careful, for signal jobs the datasets file is different: `datasets_signal.py` (or `datasets2017_signal.py` or `datasets2018_signal.py` depending on the year). Open it and check all the signals you want to run over are uncommented.

## When the jobs are done

Same as as for ["data+background"](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#when-the-jobs-are-done). Make sure you only keep signals uncommented in `datasets201X.py`

## Ranking ZPrime PDFs

The PDF uncertainty on ZPrime signal samples is determined by using the median PDF replica and the +/- 1 sigma variations. This information is stored in the file `median_file.cc`. The values only depend on the samples themselves, so there is no reason to change them, unless you were to change the ZPrime samples used. However if you change the samples there'll be other problems...

In any case, to reproduce `median_file.cc` first submit jobs for `HighMassLFVMuTau_rankPDF.cc`. Compile the code, then go to `script_jobs/MainScripts` and run `python make_submit_script_HighMassLFVMuTau_ranksignalPDF.py`. As usual open the file first to cross-check the folder, CMSSW release location and proxy info. Also open `datasets_signal.py` to check that only ZPrime samples are uncommented (and that all of them are present.

When the rankPDF jobs are done, do the usual thing to merge the outputs:
* the job outputs go in the folder `HighMassLFVMuTau/RankPDF/`
* the name of the merge code is `merge_histos_into_single_file_rankPDF.cc` (see the [merge section](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#merge-job-outputs)). This will create a new `median_file.cc` so maybe make a backup of the old one.

Note: you only need to do this in one year, 2016, since the mutau ZPrime samples are the same for all years (in fact the samples are from 2017, but the code to rank the PDFs is in the 2016 area).

Note2: these jobs also produce acceptance histos, and I think for QBH and RPV too. Could be an interesting feature.


# Merge job outputs

Make sure that `merge_histos_into_single_file_highmassmutau.cc` and `FakeTaus_combined_estimation.cc` have the **same** variable list, and also that they have the full variable list you want to study. The variables must correspond to histos you produced, e.g.

`vector<TString> vars;`

`vars.push_back("tau_pt");`

`vars.push_back("ev_Mvis");`

`vars.push_back("ev_Mtot");`

`vars.push_back("tau_eta");`

`vars.push_back("tau_phi");`

Then, after compiling, run in sequence:

`./merge_histos_into_single_file_highmassmutau.exe CR101` (normalizes histos from the CR101 control region and merges them into a single file)

`./FakeTaus_combined_estimation.exe signal` (extracts the jet->fake distributions for the signal region, the MtLow regions and the TT regions)

`./merge_histos_into_single_file_highmassmutau.exe CR100` (produces final data and background histograms, saved in `Figures/histos_highmassmutau_CR100.root`)


## Draw control variables

You can run `./adjust_binning.exe` to rebin the histograms in a way that looks nicer for plotting, they are all saved in `Figures/histos_highmassmutau.root`. And then

`cd Figures`

`python Draw_highmass_withfaketaus.py`

to get the data+background plots. You also need to check the variable lists manually in `adjust_binning.cc` and `Draw_highmass_withfaketaus.py`. I recommend downloading the python script and the ROOT file and draw the plots directly in your computer since doing it in the cluster is incredibly slow.


## Signal histos

To normalize the signal histos, run `./merge_histos_into_single_file_signal.exe`. This will produce a file called `Figures/histos_signal.root`. For now the code is set up to produce only collinear mass histograms, which is fine.


## Preparing files for Sebastian (limit setting) and Xuyang (mass plots)

The `prepare_histos_for_fit.cc` code produces ROOT files with collinear mass distributions (data, backgrounds and signals, for all systematics + nominal).

Run `./prepare_histos_for_fit.exe 10pc` to get the ROOT file with variable binning, where the bin width is ~10% of the mass. This produces a file called `mutauHistos_forLimitSetting_201X.root`, used for the Z', RPV and QBH limit setting as well as the mass plots shown in the paper.

Run `./prepare_histos_for_fit.exe 10GeV` for the fixed bin width of 10 GeV. This produces a file called `mutauHistos_forLimitSetting_201X_MI.root`, used for the model-independent limit.