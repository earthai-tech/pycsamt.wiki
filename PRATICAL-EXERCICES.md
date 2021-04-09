# HOW pyCSAMT WORKS?

This section shows some main scripts of pyCSAMT to generate different out-files and plots visualization. Example data sets and command-line scripts are a part of the pyCSAMT package in [Git repository](https://github.com/WEgeophysics/pyCSAMT) and can be found in the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data). For the remainder of this exercise, we refer to the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data), our current working directory is pyCSAMT, and we thus refer to the locations. At the time, this wiki page is written, pyCSAMT has not deployed to [PyPi](https://pypi.org/) server yet, but the process is in progress waiting for scientific paper publication, However, some internal console scripts are still running, but the full functionalities are found by scrolling the whole modules or using ***_.py*** files in [scripts](https://github.com/WEgeophysics/pyCSAMT/tree/master/scripts) directory.  For this exercise, both (console scripts or power full shell command) will be used to get expected results.

**Exercise statement**

We assume CSAMT raw data were collected from Zonge International Engineering with GDP II multifunctional and raw data are in ***.avg** format (K1.AVG plainly file) without any private proper software for data processing. The location name is *somewhere* and our save path is: ```>>> savepath = data/some-where-outputs ```. The following example will be focused on the representative line 01 of *some-where survey*. To see the reference output after code implementation, click on [***--> ref-out***](#wiki-image)

## 1. _[**How to convert zonge ****.avg*** format   to SEG ****.edi*** format?**](#convert-avg-toedi)_

*  **1.1. _Quick analysis E-H-magnitudes with errors propagation_**

Before converting raw data in ****avg*** format, let do a **quick analysis of E-H-magnitudes with errors propagation**. Indeed, visualize resistivity and phase values, **E-H**-magnitudes with errors propagation allow seeing how raw data, as well as its error propagations, are arranged. For this example, we intend to visualize information of line K1 at sites number 1, number 10, and number 20 which mean station id S00, S09, and S19 respectively. Running the following script gives an expected result: 
```
>>>  from pycsamt.viewer. plot import plot_curves 
>>>  plot_1d_obj = Plot1d ()
>>>  plot_1d_obj. plot_curves (fn = data/ avg/ ‘K1.AVG'), 
                                      selected_stations= [1, 10, 20])
```
  [***--> ref-out***](#wiki-image)

If the raw file (****avg***) file is **F2** (type2) which means the file is partially preprocessed on the field with Zonge ASTATIC software, rebuild the plainly *avg file (K1.AVG- type 1) including different error propagations before converting to SEG _*edi_ format, is useful. This is possible by following the process below:

>>> from pycsamt.ff.core.avg import Avg

>>> path_to_avg_astatic_file = data/ avg/ K2.AVG

>>> Avg ().avg_write_2_to_1(data_fn= path_to_avg_astatic_file,
                            savepath =savepath)

  [***--> ref-out***](#wiki-example-ouput)

[Note](#Note) : Mostly **_*.avg_** file comes with the station profile file in **_*.stn_** file which contains the station location easting/northing coordinates values or latitude/longitude values in degree decimals. For the remainder, available CSAMT filters are  **[flma](#flma)**= _fixed length-dipole moving average_ , **[tma](#tma)**=_trimming moving-average_ , **[ama](#ama)**=_adaptative moving average_. **[ss](#ss)** =_static shift removal_ and **[dist](#dist)** = _distorsion removal_ are also useful filters when MT data are provided.

* **1.2. _Convert raw avg file to ‘SEG edi file_**

 To convert raw _*.avg_ file to ‘SEG _*.edi_ file, it’s possible to apply filter by adding the name of the available filter (eg. _‘tma’_ , _‘ama_’ or _‘flma’_ filter) through the argument `apply filter`. In addition, the program could detect which kind of data is provided either **MT** data or **EMAP ** data. The example below is to write plainly _K1.AVG_ file with its station profile file K1.stn to **EMAP** _*.edi _format without apply any filter. 
 
> > from pycsamt.ff.core.import avg

> > avg(). avg_to_edifile (data_fn= data/data/K1.AVG, 
> >                        profile_fn = data/ avg/K1.stn, 
> >                        savepath =savepath)

 [***--> ref-out***](#wiki-example-ouput)

**[Note](#note)**: For the following demonstration , **_*.edi_** files generated from _K1.avg_ of line K1 will be used as reference input file, However _K1.avg_ file with station location file(_K1.stn_) can straigtforwardly be used by seeting `profile_stn` param to full path to station profile file (*.stn).

## 2. **_[Plot Penetration depths 1D & 2D ](#Penetration-depths)_**

Visualize a penetration depth (1D or 2D) is a one of useful part of imaging. It gives a better understanding of frequency variations deeper when the magnetic field passes through a conductive or resistive geological structure.

* _**2.1. Penetration 1D**_ 

From penetration 1D plot, different frequencies can be visualized on the same graphical. If input frequency is not in survey frequency range, it will be interpolated. In this exercice, we randomly selected three frequencies ( 1024Hz, 4096 Hz and 8000 Hz) to visualize penetration 1D at approximating _**1km**_ depth.

>>> from viewer.plot import (Plot1d, Plot2d)
>>> selected frequencies = [1024, 8000] 
>>> Plot1d().penetration_1D(fn = data/edi   ,
  				selected_frequency =[1024,4096,  8000] )

 [***--> ref-out***](#wiki-example-ouput)

* _**2.2. Penetration 1D**_

It’s also easier to plot penetration 2D by specifying  the value imaging depth using `doi` parameter (depth of investigation to visualize). For instance, to expect to get more representative frequencies at **1km** imaging, it is better to set the `doi` param to **2km** around 2 times the image depth. For this example, `doi`  is set to 2km.

>>> Plot2d().penetration_2D(fn = data/edi ,  doi = 2000)

 [***--> ref-out***](#wiki-example-ouput)

## 3. **_[Pseudo-cross-section of resistivity and phases](#pseudo-cross-resistivities-and-phases)_**
 
Another important part of CSAMT data analysis is pseudo-section of resistivities which reveals information about the structure of the different depths (_Caldwell et al., 2004; Krieger and Peacock, 2014_). The visualization of pseudo-section plot is possible thought the following line of code: 
`delineate_phase` param in degree and `delineate_resistivity` in ohm-meters are optional parameters. 

> from pycsamt.viewer.plot import Plot2d
> Plot2d().pseudocrossResPhase(fn = 'data/edi',
>                              delineate_phase=[45], 
>                              delineate_resistivity = [1000]) 
 
  [***--> ref-out***](#wiki-example-ouput)

## 4. **_[Plot static correction and Correct  _*.edi_ file by applying filters](#plot-static-correction)_**
 
Filters are enumerated above. The reference frequency mentioned in the whole script is the frequency at clean data. It is one main parameter, however, if not given, it will be computed automatically and interpolated if not in the frequency range. 

* **4.1. _Plot static correction_**

It is easy to plot static correction using the _**reference frequency**_ by setting the `number_of_points` param for `tma` and  `flma` filters and the `number_of_skin_depth` param for ‘ama’ filter.  To have control of expected results, it’s better to provide dipole length value (in meter) but setting `dipole_length` param. If not provided, dipole length will compute automatically. To plot the three filters at the same time, use the joker ‘*’. For istance: 
 
> from pycsamt.viewer.plot import Plot1d 
> Plot1d().plot_static_correction(data_fn = 'data/edi', 
>                                     frequency_id= None,
>  			         number_of_points=7.,
>                                     number_of_skin_depth = 7.,
>                                     ADD_FILTER ='*')

  [***--> ref-out***](#wiki-example-ouput)

As you can see on  [***--> ref-out***](#wiki-example-ouput) and coverage report , the **_reference frequency_** is automattically computed.

> coverage report image 

* **4.2. _Output corrected edi-files_**

To apply filters to corrected unclean _***.edi**_ files, and to have control of output files, use module _corr_ of processing sub-package to master all functionalities. For this example, let write corrected **_*.edi_** files by applying the ‘ama’ filter at 7 skin depths with a reference frequency equal to 8192 Hz. 

from pycsamt.ff.processing.corr import shifting
corr_obj= shifting().write_corrected_edi(data_fn = 'data/edi', 
                             reference_frequency=8192,
                             number_of_skin_depth=7., 
                             dipole_length =50., 
                             FILTER='ama', 
                             savepath =savepath )
  [***--> ref-out***](#wiki-example-ouput)

[using console scripts](#using-console-scripts) is possible by writting simple command : > put the console image 
then answer the following questions as input parameters: 
> image console 

> coverage report we show 

It's possible to correct **_*.edi _**data by applying differents filters so to compare expected results by using `Plot2d().pseudocrossResPhase() function`.See the expected results of  [***--> ref-out-ama-***](#wiki-example-ouput), [***--> ref-out-tma-***](#wiki-example-ouput) and  [***--> ref-out-flma-***](#wiki-example-ouput) and compare  it with 2D unclean map --> [***--> ref-out-***](#wiki-example-ouput). 


 
A.4. Visualize models and write x, y, z iteration files for software modeling.  
Occam input files are created using MTpy software and were located in the `occam2D` directory and will refer accordingly. 
from pycsamt.gui import corrected_edi
corrected_edi.main()

## 5. **_[Modeling with occam2D](#modeling-with-occam2d)_**

* **5.1. _Build Occam2D inputfiles_**

pyCSAMT  straightforwardly  calls **[MTpy](https://github.com/MTgeophysics/mtpy)** toolbox to build _occam2d inputfiles_ from SEG _*.edi_ files for inversion. If **[MTpy](https://github.com/MTgeophysics/mtpy)** is not installed yet,  call the `buildingInputfiles` from `occam2d_write` module automatically install _MTpy_ with its dependencies. To avoid conflict, it's better to set a new virtual environment when using a modeling package. It's possible to build  occam2d input files(_'Occam2DMesh'_, _'Occam2DModel_', _' Startup'_,_'OccamDataFile.dat'_) by using a console script entering the parameters.

> [console script]


For demonstration, we specified all parameter values to have control of what we expect to get. However, for the CSAMT survey, some parameters are defaults and optional. 
 
> from  pycsamt.modeling.occam2d import occam2d_write
> occam2d_write.buildingInputfiles(edi_fn =data/edi,
>                            geoelectric_strike= 34.,
>                            interpolate_freq= True , 
>                            intp_freq_logspace =(-1,4,17), 
>                             iteration_to_run= 100., 
>                             resistivity_start = 1., 
>                             res_tm_err= 10., 
>                             phase_tm_err= 20. , 
>                             occam_mode= '6', 
>                             n_layers = 31 , 
>                             cell_width = 5 , 
>                             x_pad_multiplier = 1.7, 
>                             trigger =1.12, 
>                             z_bottom =5000. , 
>                             z1_layer =5. 
>                             z_target = 1100., 
>                         )
[following output image]


* **5.2. _Plot occam2D model_**

The following a few steps of Python shell allow to visualize a 2D resistivity model at doi = 1km depth. 
> from pcsamt.viewer.plot  import Plot2d 
> plot2d().plot_occam2dModel(
> mesh_fn= 'data/occam2D/Occam2DMesh', 
>                     	iter_fn = 'data/occam2D/ITER17.iter', 
>                     	model_fn = 'data/occam2D/Occam2DModel', 
>                    	data_fn = 'data/occam2D/OccamDataFile.dat', doi ='1km', 

if  `show_report` param is set to  `True`, the following report will  be generated and may usefull in groundwater exploration.
>> show the report 

A console script [> image of console scripts] gives the same result .


* **5.3. _Output models x,y,z files_**
 
x, y, z model outputs can be used to  “golden software” to plot 2D resitivity model. The following line of codes describes the creation of output model file:

> from pycsamt.modeling.occam2d import Iter2Dat as i2d
> i2d(mesh_fn= 'data/occam2D/Occam2DMesh', 
> iter_fn = 'data/occam2D/ITER17.iter',
>  model_fn = 'data/occam2D/Occam2DModel',
>  data_fn = 'data/occam2D/OccamDataFile.dat').write_iter2dat_file(doi='1km', savepath =savepath )

[***--> ref-out***](#code reports)


 * _**5.4. Build ‘pseudo-stratigraphy log’ **_

It's possible to get new resistivity model from  specific values of geological , geophysical and borehole information got on survey area such  **_true resistivity of some layers and rocks_**, _**their electrical properties**_ as well as some _**layer names**_. 
True resistivity values (in Ω.m) and the layer names got from hydrogeological firms and geological company respectively can be included in 2D inversion results. If layer names are not provided, the software will give a corresponding layer name  according to standard electrical rock properties located in geodatabase . For instance,  data **'river water'(66,70 Ω.m)**, **'fracture zone'(70-180 Ω.m)**, **'augen gneiss'(180-1235.Ω.m)**, **'altered rock'(1235.-2202 Ω.m)** and  **'granite'(2202.-7000 Ω.m)**  are additional data got in _some-where_ area. 

To build or to output new resistivity model file, we need a `step_descent` parameter which is one of the main parameters to build ‘pseudo-stratigraphy log’. If not given, `step_descent` will be _**20%**_ of imaging depth.  The `step_descent` value in meter is the depth used to divide the input OCCAM2D resistivity model into different resistivities block models.  At this level, the program breaks and forces model value to be close to input true resistivity values. The `step_descent` set  for _some-where_ area is **200.m** and the image depth  intend to visualize is **1km** depth at station **43**. The following code gives the expected results. 

> from pycsamt.viewer.plot import Plot2d 
> INPUT_RESISTIVITIES = [66,70, 180, 1235., 2202., 7000.] 
> INPUT_LAYERS = ['river water', 'fracture zone', 'augen gneiss', 'altered rock', 'granite']
> STEP_DESCENT = 200 
> Plot2d().plot_Pseudolog( mesh_fn= data/occam2D/Occam2DMesh,
> iter_fn = data/occam2D/ITER17.iter,
> model_fn = data/occam2D/Occam2DModel,
> data_fn = data/occam2D/OccamDataFile.dat, station_id= 'S43', 
>                             input_resistivities=INPUT_RESISTIVITIES, 
>                             input_layers =INPUT_LAYERS,
>                             step_descent =STEP_DESCENT,
>                             doi ='1km')

Have a look of  following outputs report and see [***--> ref-out***](#wiki-example-ouput)


* _**5.5. Export stratigraphy model files.**_

To build a stratigraphy map or to compare the OCCAM2D inversion model with the new 2D resistivity model including true resistivities values, you can export the new resistivity model to [GoldenSoftware](https://www.goldensoftware.com/products/surfer) and/or [OasisMontaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf). If elevation exists, we can add elevation into the `elevation` parameter.

The script below is used to export stratigraphy model to [Goldern software(surfer)](https://www.goldensoftware.com/products/surfer).

from geodrill.geoCore.geodrill import Geodrill
geo_obj = Geodrill(  input_resistivities=INPUT_RESISTIVITIES, 
input_layers =INPUT_LAYERS ,
step_descent =STEP_DESCENT,
doi =DOI,
 mesh_fn= 'data/occam2D/Occam2DMesh',
 iter_fn = 'data/occam2D/ITER17.iter',
model_fn = 'data/occam2D/Occam2DModel',
data_fn = 'data/occam2D/OccamDataFile.dat') 
geo_obj.to_golden_software(filename ='some-where' , 
to_negative_depth= True, savepath =savepath )

To export to (http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf), it is necessary to add station profile coordinates. For this example, we output new model resistivity in Ω.m values to log10 values by setting `to_log10` param  to _True_. 

> >>> geo_obj.to_oasis_montaj (profile_fn = data/ avg/K1.stn,
>  to_negative_depth = True,
> to_log10 =True, savepath =savepath)

[***--> ref-out***](#code reports)

## **5.6. _[Build Borehole or well data and/or geochemistry sample](#rebuild-borehole-and-well)_**
 
To build borehole data from geological information and/or geochemistry sample from the survey area. It’s possible to build a manually stratigraphy log step by step by inputting the value of top and bottom at each stratum. The software could build automatically _borehole_ or _well_ data by setting the `build_manually_welldata` parameter to _False_ and adding a log parser **_*.csv file_**. An example of parser**_ *.csv file_** (_nbleDH.csv_ for illustration) is located in _data/drill_example_files_ directory. it's possible to use the jocker “*” to build all data i.e. _drill collar_, _drill geology_, _drill geochemistry sample_, _drill elevation,_ and _azimuth_. The following lines of codes give the expected results: 

from pycsamt.geodrill.geoCore.geodrill import Drill
borehole_obj = Drill (well_filename= 'data/drill_example_files/nbleDH.csv', 
                   		build_manually_welldata= False).writeDHData(data2write='*') 
                                                                            savepath = savepath)


## 6. **_[Update and upgrade the geodatabase](#uupdate-upgrade)_**

Adding more geological information is an important way to get accuracy about the “pseudo-stratigraphy log  construction as well as the model generation. Update and upgrade the geodatabase is sensitive , for this reason the main script  _update-and-upgrade-geodatabase.py_  is not part from  _scripts/ _directory and is located in _/pycsamt/geodrill/geoDB_. This is an example to update and upgrade _**'massive sulphide'**_ as a new geological formation into the database. We presume that _**'massive sulfide'**_ does not exist in pyCSAMT database. 

1. We firstly set _massive sulphide_ informations into an ‘updrade_geo_dict’ dictionary:
 
> upgrade_geo_dict = {'name': 'massive sulphide',
> 'pattern': 258.',
> pat_size': 1.5, 
> 'pat_density': .23,
> 'pat_thickness': 2., 
> 'electrical_props': [1e5 ,  1e3],
>  'hatch': '+.//.Oo',
> 'colorMPL': (1.0, 0.25, 0.) 
> }

**[Note](#Note):**Some columns are property of database like _rgb _, _FGDC(Digital cartographic Standard for Geological Map Symbolization)_ , _code_, _label_ etc. Values are systematically rejected if given. Use the following line of code to upgrade geodatabase. 

> from pycsamt geodrill.geoDB.sql_recorder import GeoDataBase  
> geodatabase_obj= GeoDataBase._add_geo_structure( **upgrade_geo_dict )

You can find a following warning if the structure exists. In our case , the structure exists ! 

User can use __reminder_geo_recorder_  method to verify if the structure already exists before updating or upgrading, if exist. For instance : 
>>> GeoDataBase()._reminder_geo_recorder(‘massive sulphide’)


2. The structure exists then let try to change the old **electrical property** of _massive sufphide_ by new resistivity range **[1e0, 1e-2]**. 
Update is possible through the following script: 

> update_geo_dict = {'name': 'massive sulphide', 
> 'electrical_props': [1e0  ,  1e-2].
>  }
> >>> GeoDataBase()._update_geo_structure(**update_geo_dict)

## _**Conclusions**_

We just give an overview of how pyCSAMT work. However many other functionalities can be find by scrolling the whole package such as _straighten out coordinates , write edilog, write avg2j (A.G Jones) files, plot RMS, plot topography azimuth , plot resistivity and phases , plot forward response and residual, etc.._   . 
Have a fun !


