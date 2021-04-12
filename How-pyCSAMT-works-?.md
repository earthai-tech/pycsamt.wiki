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

This section shows some main scripts of pyCSAMT to generate different output files and plots visualization. Example data sets and command-line scripts are a part of the pyCSAMT package in [Git repository](https://github.com/WEgeophysics/pyCSAMT) and can be found in the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data). For the remainder of this exercise, we refer to the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data) and we thus refer to the locations accordingly. At the time, this wiki page is written, pyCSAMT has not deployed to [PyPi](https://pypi.org/) server yet waiting for scientific paper publication. However, some internal console scripts are still running, but the full functionalities are found by browsing the whole modules or using _***_.py**_ files in [scripts](https://github.com/WEgeophysics/pyCSAMT/tree/master/scripts) directory.  For this exercise,  the full shell command, as well as the console scripts, will be used for code implementation.

**Exercise statement**

We assume CSAMT raw data were collected from Zonge International Engineering with GDP32-II multifunctional and raw data are in **_.avg_** (e.g. _K1.AVG _plainly file) without any private proper software for data processing. The survey took place in _some-where_ area and our save path is: ``` savepath = data/some-where-outputs ```. The following example will be focused on the representative _line K1_ of _some-where_ survey. To see the expected result after code implementation, click on [***--> ref-out***](#wiki-image)

#  [_**How to convert zonge _*.avg_ format to SEG _*.edi_ format?**_](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

##  [_**Quick analysis of E-H magnitudes with errors propagation**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_curves) 

Before converting raw data in ****.avg*** format, let do a **quick analysis of E-H-magnitudes with errors propagation** to see see how raw data, as well as error propagations, are arranged. For this example, we intend to visualize information of line K1 at sites number 1, number 10, and number 20 which mean station id S00, S09, and S19 respectively. Running the following script gives an expected result: 

![k1.qac](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_qac.PNG)


[***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/line01-qa.png)

* If the raw file (**_*.avg_**) file is **F2** (type2) which means the file is partially preprocessed on the field with Zonge ASTATIC software, rebuilding the plainly **_*.avg_** file (K1.AVG-type 1) including different error propagations before converting to SEG _*edi_ format, is useful. This is possible through the process below:

![k1a2to1](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_a2to1.PNG)

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/data/avg/K2_2_to_1.avg)

[Note](#Note) : Mostly **_*.avg_** file comes with the station profile file in **_*.stn_** format  which contains the station location easting/northing coordinates values or latitude/longitude values in degree decimals. For the remainder, available CSAMT filters are  [_flma_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_FLMA)= _fixed length-dipole moving average_ , **[_tma_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_TMA)=_trimming moving-average_ , [_ama_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_AMA)=_adaptative moving average_. [ss](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi) =_static shift removal_ and [_dist_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)= _distorsion removal_ are also useful filters when MT data are provided.

##  [**_Convert raw _*.avg_ file to SEG _*.edi_ file_**](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

 To convert raw _*.avg_ file to SEG _*.edi_ file, it’s possible to apply filters by adding the name of the available filter (e.g. _‘tma’_ , _‘ama_’ or _‘flma’_ filter) through the argument `apply filter`. In addition, the program could detect which kind of data is provided either **MT** or **EMAP** data. The example below is to write plainly _K1.AVG_ file with its station profile _ K1.stn_ to **EMAP** _*.edi_ format without apply any filter. 
 
![avg2edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/ki2edi.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputAVG2EDI_)

**[Note](#note)**: For the following demonstration , **_*.edi_** files generated from _K1.avg_ of _some-where area line K1_ will be used as reference input file, However _K1.avg_ file with station location file(_K1.stn_) can straightforwardly be used by setting `profile_stn` param to the full path to station profile file (_*.stn_).

# [_**Plot Penetration depths 1D & 2D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot)

Visualize a penetration depth (1D or 2D) is one of the useful parts of imaging and gives a better understanding of frequency variations in deep when the magnetic field passes through a conductive or resistive geological structure.

## [_**Penetration 1D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.penetration1D)

From the penetration 1D plot, different frequencies can be visualized on the same graphical. If the input frequency is not in the survey frequency range, it will be interpolated. We randomly selected three frequencies ( 1024Hz, 4096 Hz, and 8000 Hz) for this exercise to visualize penetration 1D at approximating _**1km**_ depth.

![k1.p1d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p1d.PNG)
![k1.p1d_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p1d_resp.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1_p1d.png)

## [_**Penetration 2D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.penetration2D)

It’s also easier to plot penetration 2D by specifying the value of imaging depth using `doi` parameter (depth of investigation). For instance, to expect to get more representative frequencies at **1km** depth for imaging, it is better to set the `doi` param to **2km** around 2 times the image depth. 

![k2.pdepth](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_p2d.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1_p2d.PNG)

# [_**Pseudo-cross-section of resistivity and phase**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.pseudocrossResPhase)
 
Another important part of CSAMT data analysis is the pseudo-cross-section of resistivities which reveals information about the structure of the different depths (_Caldwell et al., 2004; Krieger and Peacock, 2014_). The visualization of pseudo-section plot is possible through the following line of code: 
`delineate_phase` param in degree and `delineate_resistivity` in ohm-meters are optional parameters. 

![pseudo](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-psedo.PNG)
 
  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/K1_pseudo_raw.png)

## [_**Plot static correction and correct  _*.edi_ file by applying filters**_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)
 
The reference frequency one main parameter and is the frequency at clean data. However, if the value is given and does not exist in the frequency range, the value will be interpolated otherwise it will be computed automatically. 

##  [**_Plot static correction_**](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_static_correction)

It is easy to plot static correction using the _**reference frequency**_ by setting the `number_of_points` param for `tma|flma` filters and the `number_of_skin_depth` param for `ama` filter.  To have control of expected results, it’s better to provide dipole length value by setting `dipole_length` param in _meter_. If not provided, dipole length will compute automatically. To also plot the three filters on the same graphical, use the joker `*`. For instance: 
 
![plot_static_corr](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_pstatcor.PNG)

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/stacor_amatmaflma.png)

As you can see below the **_reference frequency_** is automatically computed.

![k1_pstatcor_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_pstatcor_resp.PNG)

##  [**_Output corrected edi-files_**](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)

To apply filters to correct  _***.edi**_ files, and to have control of output files, use module `pycsamt.ff.processing.corr.shifting.write_corrected_edi` member of processing `.processing.corr` module  to have full of functionality. For example, let write corrected **_*.edi_** files by applying the `ama` filter at 7 skin depths with a reference frequency equal to 8192. Hz. 

![corrected_edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1_corrected_edi.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputEDIFiltered_TMA)

It's possible to use a console script command via: 

![c2_corrected edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console%20script%203.PNG)
 or 
![corredi_command](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console%20script%202.PNG) 

then enter the input parameters as response of console queries: 

![input argument](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/write%20coorcted%20edi%20with%20console.PNG)


![ouputreport_corrected edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/write%20coorcted%20edi%20with%20console_resp.PNG)

It's also possible to correct **_*.edi _** data by applying differents filters and to compare differents expected results by using `pycsamt.viewer.plot.Plot2d.pseudocrossResPhase` member of `.plot.Plot2d` module. The following results are yielded : 

* [**_-->ref-out-ama_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-ama.png), 
* [**_--> ref-out-tma_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-tma.png)
* [**_-->ref-out-flma_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-flma.png) 

and you could possibly compare the results above with a 2D unclean map here [_**-->ref-out**_](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/K1_pseudo_raw.png). 

# [_**Modeling with occam2D**_](https://pycsamt.readthedocs.io/en/latest/modeling.html#package-modeling)

## [**_Build Occam2D inputfiles_**](https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.occam2d_write.buildingInputfiles)

For the remainder, pyCSAMT can straightforwardly call [MTpy](https://github.com/MTgeophysics/mtpy) toolbox to build _occam2d inputfiles_ from SEG _*.edi_ files for inversion. If [MTpy](https://github.com/MTgeophysics/mtpy) is not installed yet,  it's feasible to forthright  run `pycsamt.modeling.occam2d.occam2d_write.buildingInputfiles` to get  `mtpy`  automatically installed. However to avoid conflict of packages, it's better to set a new virtual environment when using a modeling package ([see installation guide](https://github.com/WEgeophysics/pyCSAMT/wiki/pyCSAMT-installation-guide-for-Windows--and-Linux_). Furthermore, occam2d input files (_Occam2DMesh_, _Occam2DModel_, _Startup'_,_'OccamDataFile.dat'_)  can build by entering input parameters in a console script.

![ocminpu](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/create%20occam%20input%20from%20console.PNG)

For demonstration, we specified all parameter values to have control of what we expect to get. However, for the CSAMT survey, some parameters are defaults and optional.
 
![build occam](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/build_occam.PNG)


![occaminpu_output](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/following%20output%20ocam%20inputfiles.PNG)


##  [**_Plot occam2D model_**](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.plot_occam2dModel)

With few steps of the Python shell, we can visualize a 2D resistivity model at `doi` = 1km depth.
 
![plot_occ2d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-poc2model_show_report.PNG)

if the `show_report` param is set to  `True`, the following report will be generated and may use in groundwater exploration.

![show report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/k1-poc2model_3_report.PNG)

The console script below also gives the same result.

![console scripts](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20plot%20model.PNG)

[***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/model_with%20occam2D.png)

## [**_Output models x,y,z files_**](#https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.Iter2Dat)
 
x, y, z model outputs can be used to plot a 2D resistivity model with _golden software _. The following line of codes describes the creation of the output model file:

![it2d](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/iter_2d_code.PNG)

![i2d report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/iter_2d_code_resp.PNG)


##  [_**Build pseudo-stratigraphy log**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geodrill.geo_build_strata_logs)

It's possible to generate a new resistivity model from specific values of geological, geophysical, and borehole information obtained on survey area such  **_true resistivity of some layers and rocks_**, _**their electrical properties**_ as well as some _**layer names**_. 
True resistivity values (in Ω.m) and the layer names got from the hydrogeological firm and geological company respectively can be included in 2D inversion results. If layer names are not provided, the software will give a corresponding layer name according to standard electrical rock properties from its inner database. For instance,  data **'river water'(66,70 Ω.m)**, **'fracture zone'(70-180 Ω.m)**, **'Augen gneiss'(180-1235.Ω.m)**, **'altered rock'(1235.-2202 Ω.m)** and  **'granite'(2202.-7000 Ω.m)**  are additional data collected in _some-where_ area. 

To build or to output a new resistivity model file,  a `step_descent` parameter is needed. Indeed, `step_descent` is one of the main parameters to build a _**pseudo-stratigraphy log**_. If not given, `step_descent` will be _**20%**_ of imaging depth.  The `step_descent` value in meter is the depth used to divide the input OCCAM2D resistivity model into different resistivities block models.  At this level, the program breaks and forces the model value to be close to input true resistivity values. The `step_descent` set for _some-where_ area is **200.m** and the image depth intended to visualize is _1km_ depth at station _43_. The following line of code gives the reference output below. 

![pseudolog](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/plot_pseudo-log_2.PNG)

Have a look at the following outputs report and see [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/pseudo_seq.PNG)

![pseudlogoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/plot_pseudo-log_3_ouput.PNG)

The console script below can be used to get the same result. 

![plot pseudoconsole](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20plot%20psedosequence.PNG)

## [_**Export stratigraphy model files**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geodrill)

To build a stratigraphy map or to compare the OCCAM2D inversion model with the new 2D resistivity model including true resistivities values, you can export the new resistivity model to [GoldenSoftware](https://www.goldensoftware.com/products/surfer) and/or [OasisMontaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf). If elevation exists, elevation can be added to the `elevation` parameter.

The script below is used to export the stratigraphy model to [Goldern software(surfer)](https://www.goldensoftware.com/products/surfer).

![export2gf](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2gf.PNG)
![](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2gf_output.PNG)

* To export to [Oasis monaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf), it is necessary to add station profile UTM coordinates (Easting and Northing) or set the station profile file (_*.stn_) of the survey line. New model resistivity in Ω.m values, including the values of true resistivities collected, is outputted in log10 values by setting `to_log10` param to _True_:

![export2oas](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2oas.PNG)
![export2oasoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/export2oas_outp.PNG)

![consolescripts2gf](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20export%20to%20golden%20sof.PNG)
![consolescripts write to occam](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/console_script%20write%20occam2d%20oas.PNG)

# **_[Build Borehole or well data and/or geochemistry sample](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geosurface)_**
 
To build borehole data from geological information and/or geochemistry sample from the survey area. It’s possible to build a manual stratigraphy log step by step by inputting the value of top and bottom values of each stratum. The software could build automatically _borehole_ or _well_ data by setting the `build_manually_welldata` parameter to _False_ and provided a log parser in **_*.csv_** format. An example of parser **_*.csv file_** (_nbleDH.csv_ for illustration) is located in ` data/drill_example_files`  directory. In addition, the jocker `*` is used to build all data i.e. _drill collar_, _drill geology_, _drill geochemistry sample_, _drill elevation,_, and _azimuth_. The following lines of codes give the expected results: 

![build_drill](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/build_drill_code2%2Bouput.PNG)


# **_[Update and upgrade the geodatabase](#https://pycsamt.readthedocs.io/en/latest/geodb.html#package-geodatabase)_**

Adding more geological information is an important way to accurate the “pseudo-stratigraphy log construction as well as the model generation. _**Update**_ and **_upgrade_** the geodatabase is sensitive. For this reason, the main script ` update-and-upgrade-geodatabase.py`  is not part of `scripts/` directory and is located  in ` /pycsamt/geodrill/geoDB/ ` folder. This is an example to update and upgrade _**'massive sulphide'**_ as a new geological formation into the database. We presume that _**massive sulfide**_ does not exist in the software database. Follow the steps below to succeed in updating or upgrading the database.

*  We firstly set _massive sulphide_ informations into an ‘updrade_geo_dict’ dictionary:
 
![massice dict](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/masive%20dict.PNG)

**[Note](#Note)**: Some columns are database properties like `rgb`, `FGDC` (Digital cartographic Standard for Geological Map Symbolization), `code`, `label`.  Values are systematically rejected if given, the properties are automatically set if the name of the new structure is provided. 

![upgrademass](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/upgrade_mas.PNG)

The warning below is shown when the new input structure already exists in the geodatabase, therefore the best practice is to check whether the structure and its properties are already set in the database before any updating or upgrading.  

![massive report](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/warning%20if%20massive%20sufide%20exist.PNG)

The method to ascertain the existence of new structure is `_reminder_geo_recorder_`  from `.sql_recorder.GeoDataBase` module. For instance `.reminder_gfeo_recorder('massive sulphide) ` yields the following information: 

![remaider](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/request%20successuffulu%20executed.PNG)

*  Because the structure exists then let try to change for the same structure the old  **electrical property**  by new resistivity range **[1e0, 1e-2]**. 
through the following script and  to see what's happened : 

![update](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/udate%20successed.PNG)

It's clearly visible above that the old  `electrical_props = 0.` of _massive sulfide_ is well replaced by tuple value ` electrical_props=(0.01, 1.0)`.
  
# _**Conclusions**_

We just give an overview of how pyCSAMT works, however many other functionalities can be found by scrolling the whole package such as **_straighten out coordinates, write edi-log, write avg2j (A.G Jones) files, plot RMS, plot topography azimuth, plot resistivity, and phases, plot forward response and residual, etc.._**. 
Have fun!


