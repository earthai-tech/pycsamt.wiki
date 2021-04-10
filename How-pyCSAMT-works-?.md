# **TABLE OF CONTENTS**

### 1. [Introduction](#introduction)
### 2. [How to convert zonge _*.avg_ format to SEG _*.edi_ format?](#how-to-convert-zonge-avg-format-to-SEG-edi-format)

  * 2.1. [Quick analysis of E-H-magnitudes with errors propagation](#quick-analysis-of-e-h-magnitudes-with-errors-propagation)

  * 2.2. [Convert raw _*.avg_ file to SEG _*.edi_ file](#convert-raw-avg-file-to-seg-edi-file)

### 3. [Plot Penetration depths 1D & 2D ](#plot-penetration-depths-1d--2d)

* 3.1.[Penetration 1D](#penetration-1d)

* 3.2.[Penetration 2D](#penetration-2d)

### 4. [Pseudo-cross-section of resistivity and phase](#pseudo-cross-section-of-resistivity-and-phase)

### 5. [Plot static correction and Correct  _*.edi_ file by applying filters](#plot-static-correction-and-correct--edi-file-by-applying-filters)

* 5.1. [Plot static correction](#plot-static-correction)

* 5.2. [Output corrected edi-files](#output-corrected-edi-files)

### 6. [Modeling with occam2D](#modeling-with-occam2d)

* 6.1. [Build OccamD inputfiles](#build-occamd-inputfiles)

* 6.2. [Plot occam2D model](#plot-occamd-model)

* 6.3. [Output models x,y,z files](#output-models-xyz-files)

* 6.4. [Build pseudo-stratigraphy log](#build-pseudo-stratigraphy-log)

* 6.5. [Export stratigraphy model files](#export-stratigraphy-model-files)

* 6.6. [Build Borehole or well data and/or geochemistry sample](#build-borehole-or-well-data-andor-geochemistry-sample)

### 7. [Update and upgrade GeoDataBase](#update-and-upgrade-the-geodatabase)

### 8. [Conclusions](#conclusions)


# _**Introduction**_

This section shows some main scripts of pyCSAMT to generate different out-files and plots visualization. Example data sets and command-line scripts are a part of the pyCSAMT package in [Git repository](https://github.com/WEgeophysics/pyCSAMT) and can be found in the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data). For the remainder of this exercise, we refer to the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data), our current working directory is pyCSAMT, and we thus refer to the locations. At the time, this wiki page is written, pyCSAMT has not deployed to [PyPi](https://pypi.org/) server yet, but the process is in progress waiting for scientific paper publication, However, some internal console scripts are still running, but the full functionalities are found by scrolling the whole modules or using ***_.py*** files in [scripts](https://github.com/WEgeophysics/pyCSAMT/tree/master/scripts) directory.  For this exercise, both (console scripts or power full shell command) will be used to get expected results.

**Exercise statement**

We assume CSAMT raw data were collected from Zonge International Engineering with GDP II multifunctional and raw data are in ***.avg** format (K1.AVG plainly file) without any private proper software for data processing. The location name is *somewhere* and our save path is: ```>>> savepath = data/some-where-outputs ```. The following example will be focused on the representative line 01 of *some-where survey*. To see the reference output after code implementation, click on [***--> ref-out***](#wiki-image)

#  [_**How to convert zonge _*.avg_ format to SEG _*.edi_ format?**_](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

##  [_**Quick analysis of E-H magnitudes with errors propagation**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_curves) 

Before converting raw data in ****avg*** format, let do a **quick analysis of E-H-magnitudes with errors propagation**. Indeed, visualize resistivity and phase values, **E-H**-magnitudes with errors propagation allow seeing how raw data, as well as its error propagations, are arranged. For this example, we intend to visualize information of line K1 at sites number 1, number 10, and number 20 which mean station id S00, S09, and S19 respectively. Running the following script gives an expected result: 

![k1.qac](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_qac.PNG)


[***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/line01-qa.png)

If the raw file (****avg***) file is **F2** (type2) which means the file is partially preprocessed on the field with Zonge ASTATIC software, rebuild the plainly *avg file (K1.AVG- type 1) including different error propagations before converting to SEG _*edi_ format, is useful. This is possible by following the process below:

![k1a2to1](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_a2to1.PNG)

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/data/avg/K2_2_to_1.avg)

[Note](#Note) : Mostly **_*.avg_** file comes with the station profile file in **_*.stn_** file which contains the station location easting/northing coordinates values or latitude/longitude values in degree decimals. For the remainder, available CSAMT filters are  [_flma_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_FLMA)= _fixed length-dipole moving average_ , **[_tma_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_TMA)=_trimming moving-average_ , [_ama_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_AMA)=_adaptative moving average_. [ss](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi) =_static shift removal_ and [_dist_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)= _distorsion removal_ are also useful filters when MT data are provided.

##  [**_Convert raw _*.avg_ file to SEG _*.edi_ file_**](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

 To convert raw _*.avg_ file to ‘SEG _*.edi_ file, it’s possible to apply filter by adding the name of the available filter (eg. _‘tma’_ , _‘ama_’ or _‘flma’_ filter) through the argument `apply filter`. In addition, the program could detect which kind of data is provided either **MT** data or **EMAP ** data. The example below is to write plainly _K1.AVG_ file with its station profile file K1.stn to **EMAP** _*.edi _format without apply any filter. 
 
![avg2edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/ki2edi.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputAVG2EDI_)

**[Note](#note)**: For the following demonstration , **_*.edi_** files generated from _K1.avg_ of line K1 will be used as reference input file, However _K1.avg_ file with station location file(_K1.stn_) can straightforwardly be used by setting `profile_stn` param to the full path to station profile file (*.stn).

# [_**Plot Penetration depths 1D & 2D**_](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot)

Visualize a penetration depth (1D or 2D) is one of the useful parts of imaging. It gives a better understanding of frequency variations deeper when the magnetic field passes through a conductive or resistive geological structure.

## [_**Penetration 1D**_](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.penetration1D)

From the penetration 1D plot, different frequencies can be visualized on the same graphical. If the input frequency is not in the survey frequency range, it will be interpolated. In this exercise, we randomly selected three frequencies ( 1024Hz, 4096 Hz, and 8000 Hz) to visualize penetration 1D at approximating _**1km**_ depth.

![k1.p1d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p1d.PNG)
![k1.p1d_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p1d_resp.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1_p1d.png)

## [_**Penetration 2D**_](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.penetration2D)

It’s also easier to plot penetration 2D by specifying the value imaging depth using `doi` parameter (depth of investigation to visualize). For instance, to expect to get more representative frequencies at **1km** imaging, it is better to set the `doi` param to **2km** around 2 times the image depth. For this example, `doi`  is set to 2km.

![k2.pdepth](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p2d.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1_p2d.PNG)

# [_**Pseudo-cross-section of resistivity and phase**_](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.pseudocrossResPhase)
 
Another important part of CSAMT data analysis is the pseudo-section of resistivities which reveals information about the structure of the different depths (_Caldwell et al., 2004; Krieger and Peacock, 2014_). The visualization of pseudo-section plot is possible through the following line of code: 
`delineate_phase` param in degree and `delineate_resistivity` in ohm-meters are optional parameters. 

![pseudo](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-psedo.PNG)
 
  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/K1_pseudo_raw.png)

## [_**Plot static correction and correct  _*.edi_ file by applying filters**_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)
 
Filters are enumerated above. The reference frequency mentioned in the whole script is the frequency at clean data. It is one main parameter, however, if not given, it will be computed automatically and interpolated if not in the frequency range. 

##  [**_Plot static correction_**](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_static_correction)

It is easy to plot static correction using the _**reference frequency**_ by setting the `number_of_points` param for `tma` and  `flma` filters and the `number_of_skin_depth` param for ‘ama’ filter.  To have control of expected results, it’s better to provide dipole length value (in meter) but setting `dipole_length` param. If not provided, dipole length will compute automatically. To plot the three filters at the same time, use the joker ‘*’. For instance: 
 
![plot_static_corr](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_pstatcor.PNG)

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/stacor_amatmaflma.png)

As you can see below the **_reference frequency_** is automatically computed.

![k1_pstatcor_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_pstatcor_resp.PNG)

##  [**_Output corrected edi-files_**](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)

To apply filters to corrected unclean _***.edi**_ files, and to have control of output files, use module _corr_ of processing sub-package to master all functionalities. For this example, let write corrected **_*.edi_** files by applying the ‘ama’ filter at 7 skin depths with a reference frequency equal to 8192 Hz. 

![corrected_edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_corrected_edi.PNG)

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputEDIFiltered_TMA)

It's possible to use a simple console scripts command : 

![c2_corrected edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console%20script%203.PNG) or 
![corredi_command](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console%20script%202.PNG) 

then answer the following questions as input parameters: 

![input argument](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/write%20coorcted%20edi%20with%20console.PNG)


![ouputreport_corrected edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/write%20coorcted%20edi%20with%20console_resp.PNG)

It's possible to correct **_*.edi _** data by applying differents filters so to compare expected results by using `Plot2d().pseudocrossResPhase() function`.See the expected results of:

* [**_-->ref-out-ama_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-ama.png), 
* [**_--> ref-out-tma_**](#https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-tma.png)
* [**_-->ref-out-flma_**](#https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-flma.png) 

and compare  it with 2D unclean map   [_**-->ref-out**_](#https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/K1_pseudo_raw.png). 

# [_**Modeling with occam2D**_](#https://pycsamt.readthedocs.io/en/latest/modeling.html#package-modeling)

## [**_Build Occam2D inputfiles_**](#https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.occam2d_write.buildingInputfiles)

pyCSAMT  straightforwardly  calls **[MTpy](https://github.com/MTgeophysics/mtpy)** toolbox to build _occam2d inputfiles_ from SEG _*.edi_ files for inversion. If **[MTpy](https://github.com/MTgeophysics/mtpy)** is not installed yet,  call the `buildingInputfiles` from `occam2d_write` module automatically install _MTpy_ with its dependencies. To avoid conflict, it's better to set a new virtual environment when using a modeling package. It's possible to build  occam2d input files(_'Occam2DMesh'_, _'Occam2DModel_', _' Startup'_,_'OccamDataFile.dat'_) by using a console script entering the parameters.

![ocminpu](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/create%20occam%20input%20from%20console.PNG)

For demonstration, we specified all parameter values to have control of what we expect to get. However, for the CSAMT survey, some parameters are defaults and optional. 
 
![build occam](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/build_occam.PNG)


![occaminpu_output](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/following%20output%20ocam%20inputfiles.PNG)


##  [**_Plot occam2D model_**](#https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.plot_occam2dModel)

The following a few steps of Python shell allow visualizing a 2D resistivity model at `doi` = 1km depth.
 
![plot_occ2d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-poc2model_show_report.PNG)

if the `show_report` param is set to  `True`, the following report will be generated and may use in groundwater exploration.

![show report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-poc2model_3_report.PNG)

The console script gives the same result.

![console scripts](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20plot%20model.PNG)

[***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/model_with%20occam2D.png)

## [**_Output models x,y,z files_**](#https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.Iter2Dat)
 
x, y, z model outputs can be used to plot 2D resitivity model with _golden software _. The following line of codes describes the creation of output model file:

![it2d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/iter_2d_code.PNG)

![i2d report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/iter_2d_code_resp.PNG)


##  [_**Build pseudo-stratigraphy log**_](#https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geodrill.geo_build_strata_logs)

It's possible to get a new resistivity model from specific values of geological, geophysical and borehole information got on survey area such  **_true resistivity of some layers and rocks_**, _**their electrical properties**_ as well as some _**layer names**_. 
True resistivity values (in Ω.m) and the layer names got from hydrogeological firms and geological company respectively can be included in 2D inversion results. If layer names are not provided, the software will give a corresponding layer name according to standard electrical rock properties located in the geodatabase. For instance,  data **'river water'(66,70 Ω.m)**, **'fracture zone'(70-180 Ω.m)**, **'Augen gneiss'(180-1235.Ω.m)**, **'altered rock'(1235.-2202 Ω.m)** and  **'granite'(2202.-7000 Ω.m)**  are additional data got in _some-where_ area. 

To build or to output a new resistivity model file, we need a `step_descent` parameter which is one of the main parameters to build a _**pseudo-stratigraphy log**_. If not given, `step_descent` will be _**20%**_ of imaging depth.  The `step_descent` value in meter is the depth used to divide the input OCCAM2D resistivity model into different resistivities block models.  At this level, the program breaks and forces model value to be close to input true resistivity values. The `step_descent` set  for _some-where_ area is **200.m** and the image depth  intend to visualize is **1km** depth at station **43**. The following code gives the expected results. 

![pseudolog](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/plot_pseudo-log_2.PNG)

Have a look at the following outputs report and see [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/pseudo_seq.PNG)

![pseudlogoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/plot_pseudo-log_2_ouput.PNG)

The console script below does the same task. 

![plot pseudoconsole](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20plot%20psedosequence.PNG)

## [_**Export stratigraphy model files**_](#https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geodrill)

To build a stratigraphy map or to compare the OCCAM2D inversion model with the new 2D resistivity model including true resistivities values, you can export the new resistivity model to [GoldenSoftware](https://www.goldensoftware.com/products/surfer) and/or [OasisMontaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf). If elevation exists, we can add elevation into the `elevation` parameter.

The script below is used to export the stratigraphy model to [Goldern software(surfer)](https://www.goldensoftware.com/products/surfer).

![export2gf](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2gf.PNG)
![](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2gf_output.PNG)

To export to [Oasis monaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf), it is necessary to add station profile coordinates. For this example, we output new model resistivity in Ω.m values to log10 values by setting `to_log10` param to _True_. 

![export2oas](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2oas.PNG)
![export2oasoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2oas_outp.PNG)

![consolescripts2gf](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20export%20to%20golden%20sof.PNG)
![consolescripts write to occam](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20write%20occam2d%20oas.PNG)

# **_[Build Borehole or well data and/or geochemistry sample](#https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geosurface)_**
 
To build borehole data from geological information and/or geochemistry sample from the survey area. It’s possible to build a manually stratigraphy log step by step by inputting the value of top and bottom at each stratum. The software could build automatically _borehole_ or _well_ data by setting the `build_manually_welldata` parameter to _False_ and adding a log parser **_*.csv file_**. An example of parser**_ *.csv file_** (_nbleDH.csv_ for illustration) is located in _data/drill_example_files_ directory. it's possible to use the jocker “*” to build all data i.e. _drill collar_, _drill geology_, _drill geochemistry sample_, _drill elevation,_ and _azimuth_. The following lines of codes give the expected results: 

![build_drill](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/build_drill_code2%2Bouput.PNG)


# **_[Update and upgrade the geodatabase](#https://pycsamt.readthedocs.io/en/latest/geodb.html#package-geodatabase)_**

Adding more geological information is an important way to get accuracy about the “pseudo-stratigraphy log construction as well as the model generation. Update and upgrade the geodatabase is sensitive, for this reason, the main script  _update-and-upgrade-geodatabase.py_  is not part of _scripts/ _directory and is located in _/pycsamt/geodrill/geoDB_. This is an example to update and upgrade _**'massive sulphide'**_ as a new geological formation into the database. We presume that _**'massive sulfide'**_ does not exist in pyCSAMT database. 

1. We firstly set _massive sulphide_ informations into an ‘updrade_geo_dict’ dictionary:
 
![massice dict](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/masive%20dict.PNG)

**[Note](#Note):**Some columns are property of database like _rgb _, _FGDC(Digital cartographic Standard for Geological Map Symbolization)_ , _code_, _label_, etc. Values are systematically rejected if given. Use the following line of code to upgrade geodatabase. 

![upgrademass](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/upgrade_mas.PNG)

You can find the following warning if the structure exists. In our case, the structure exists! 

![massive report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/warning%20if%20massive%20sufide%20exist.PNG)

User can use __reminder_geo_recorder_  method to verify if the structure already exists before updating or upgrading. For instance : 

![remaider](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/request%20successuffulu%20executed.PNG)

2. The structure exists then let try to change the old **electrical property** of _massive sufphide_ by new resistivity range **[1e0, 1e-2]**. 
Update is possible through the following script: 

![update](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/udate%20successed.PNG)

_**Conclusions**_

We just give an overview of how pyCSAMT works. However many other functionalities can be found by scrolling the whole package such as **_straighten out coordinates, write edilog, write avg2j (A.G Jones) files, plot RMS, plot topography azimuth, plot resistivity, and phases, plot forward response and residual, etc.._**. 
Have fun!


