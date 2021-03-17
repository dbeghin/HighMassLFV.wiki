To get fake rates in the Z-> mumu region, use the `FakeRate_mumu.cc` [code](https://github.com/dbeghin/HighMassLFV/blob/master/FakeRate_mumu.cc), which is compiled and runs in much the same way as the `HighMassLFVMuTau.cc` code. Many aspects of the procedure are similar to the [main workflow](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow).

There's a [script](https://github.com/dbeghin/HighMassLFV/blob/master/scripts_jobs/MainScripts/make_submit_script_fakerate.py) to create remote jobs which you can then submit. Before submitting the jobs, make sure the folder `HighMassLFVMuTau/FakeRate_mumu` exists, this is where your output files will go. You only need to submit data jobs, there's no need to run over any MC (edit `datasets.py` accordingly).

When the jobs are done, consolidate the data histograms in [the usual way](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#when-the-jobs-are-done). Then you can use the `merge_histos_into_single_file_fakerate_mumu.cc` [code](https://github.com/dbeghin/HighMassLFV/blob/master/merge_histos_into_single_file_fakerate_mumu.cc). Then get the fake rates with the `GetFakeRate_factorised_flavorDY.cc` [code](https://github.com/dbeghin/HighMassLFV/blob/master/GetFakeRate_factorised_flavorDY.cc).


# Comparison between mumu, OS, and SS regions

If you want to create the comparison plots shown in the AN between the 3 regions (Z->mumu, Mt<120 SS and Mt<120 OS) then you also need to run jobs for the Mt<120 OS/SS regions.

Now the remote jobs will use the [code](https://github.com/dbeghin/HighMassLFV/blob/master/HighMassLFVMuTau_fakerates.cc) `HighMassLFVMuTau_fakerates.cc`. Unlike in the main workflow, this allows binning of the fake rate by tau decay mode. The remote jobs are created with [this script](https://github.com/dbeghin/HighMassLFV/blob/master/scripts_jobs/MainScripts/make_submit_script_fakerate_MtLow.py). Again, make sure the output dir `HighMassLFVMuTau/FakeRate_MtLow` exists. This time you need to run over data and MC, so edit `datasets.py` accordingly.

When the jobs are done, consolidate the data histograms in [the usual way](https://github.com/dbeghin/HighMassLFV/wiki/User-guide-on-the-main-workflow#when-the-jobs-are-done). Then you can use the `merge_histos_into_single_file_fakerate_testMtLow.cc` [code](https://github.com/dbeghin/HighMassLFV/blob/master/merge_histos_into_single_file_fakerate_testMtLow.cc).

To get the fake rates, you'll need to run the `GetFakeRate_factorised_MtLow.cc` [code](https://github.com/dbeghin/HighMassLFV/blob/master/GetFakeRate_factorised_MtLow.cc) twice, once for OS and once for SS. You need to edit the output name in [these two lines](https://github.com/dbeghin/HighMassLFV/blob/master/GetFakeRate_factorised_MtLow.cc#L35-L36) and whether you consider OS or SS histos in [these two other lines](https://github.com/dbeghin/HighMassLFV/blob/master/GetFakeRate_factorised_MtLow.cc#L73-L74). In each of those two cases, you just need to comment one line and uncomment the other, just make sure you're consistent.

(**Important note: do NOT use the `GetFakeRate_factorised_flavorMtLow.cc`code, despite the similarity in name with `GetFakeRate_factorised_flavorDY.cc`**)

## Comparison plot

Once you've run `GetFakeRate_factorised_flavorDY.cc` once and `GetFakeRate_factorised_MtLow.cc` twice, you can do the comparison plots by going to the `Figures` dir and running [this plotter](https://github.com/dbeghin/HighMassLFV/blob/master/Figures/Draw_pretty_fakerate_comparison2.py). This will give comparison plots as function of pt. The plots can be binned in just endcap/barrel or endcap/barrel and also tau decay mode.

