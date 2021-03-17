The relative systematics plots show the size of each systematic error divided by the total yield of either the background or the signal.

For **background systematics**, plotters like [this one](https://github.com/dbeghin/HighMassLFV/blob/master/Figures/Draw_highmass_relative_systematics.py) for each of the 3 years 2016-18. The plotter takes as input the `histos_highmassmutau.root` file created by the `adjust_binning.cc` code. The root file has variable binning and shows events per GeV.

For **signal systematics**, only a [2018 plotter](https://github.com/dbeghin/HighMassLFV-2018/blob/master/Figures/Draw_highmass_signal_relative_systematics.py) is available but it can easily be adapted to other years if need be. The plotter takes as input the file `mutauHistos_forLimitSetting_2018.root` created by the code `prepare_histos_for_fit.cc`. These are the ROOT files used by Sebastian for the limit setting, with variable bin width but showing the total number of events in each bin rather than dividing by bin width. You can set the specific signal considered at [the top of the plotter](https://github.com/dbeghin/HighMassLFV-2018/blob/master/Figures/Draw_highmass_signal_relative_systematics.py#L8).

In both the background and signal plotters, it's important to give the full list of systematics under consideration in `systs_aux`. 

* The `systs_cons` dictionary allows you to consolidate similar systematics into the same category, e.g. all tau related systematics are together.

* The `systs_mask` list allows you to mask some of the systematics, i.e. not show them in the plot. You should mask all systematics which you consolidated in `systs_cons` otherwise you would be showing them twice. But you can mask other systematics too if e.g. you consider them too small or irrelevant. Masked systematics will still be counted in the total error.

* The `systs_map` dictionary allows you to give a prettier name for each of the systematics. You can give nice names to consolidated systematics too, e.g. `"Tau": "all #tau systematics",`.

In the end, the plot you obtain should show all consolidated systematics AND all unmasked "raw" systematics (the non-consolidated ones). It will also show the sum of all systematics, including the masked systematics in this sum.

