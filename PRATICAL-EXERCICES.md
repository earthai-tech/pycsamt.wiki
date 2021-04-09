# HOW THE TOOLBOX WORK?

This section shows some main scripts of pyCSAMT to generate different out-files and plots visualization. Example data sets and command-line scripts are a part of the pyCSAMT package in [Git repository](https://github.com/WEgeophysics/pyCSAMT) and can be found in the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data). For the remainder of this exercise, we refer to the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data), our current working directory is pyCSAMT, and we thus refer to the locations. At the time, this wiki page is written, pyCSAMT has not deployed to [PyPi](https://pypi.org/) server yet, but the process is in progress waiting for scientific paper publication, However, some internal console scripts are still running, but the full functionalities are found by scrolling the whole modules or using ***_.py*** files in [scripts](https://github.com/WEgeophysics/pyCSAMT/tree/master/scripts) directory.  For this exercise, both (console scripts or power full shell command) will be used to get expected results.

**Exercise statement**

We assume CSAMT raw data were collected from Zonge International Engineering with GDP II multifunctional and raw data are in ***.avg** format (K1.AVG plainly file) without any private proper software for data processing. The location name is *somewhere* and our save path is: ```>>> savepath = data/some-where-outputs ```. The following example will be focused on the representative line 01 of *some-where survey*. To see the reference output after code implementation, click on [***--> ref-out***](#wiki-image)

## [**How to convert zonge ****.avg*** format   to SEG ****.edi*** format?**](#convert-avg-toedi)

* **_Quick analysis E-H-magnitudes with errors propagation_**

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

* **_Convert raw avg file to ‘SEG edi file_**

 To convert raw _*.avg_ file to ‘SEG _*.edi_ file, it’s possible to apply filter by adding the name of the available filter (eg. _‘tma’_ , _‘ama_’ or _‘flma’_ filter) through the argument `apply filter`. In addition, the program could detect which kind of data is provided either **MT** data or **EMAP ** data. The example below is to write plainly _K1.AVG_ file with its station profile file K1.stn to **EMAP** _*.edi _format without apply any filter. 
 
> > from pycsamt.ff.core.import avg

> > avg(). avg_to_edifile (data_fn= data/data/K1.AVG, 
> >                        profile_fn = data/ avg/K1.stn, 
> >                        savepath =savepath)

 [***--> ref-out***](#wiki-example-ouput)

**[Note](#note)**: For the following demonstration , **_*.edi_** files generated from _K1.avg_ of line K1 will be used as reference input file, However _K1.avg_ file with station location file(_K1.stn_) can straigtforwardly be used by seeting `profile_stn` param to full path to station profile file (*.stn).

##  **_[Plot Penetration depths 1D & 2D ](#Penetration-depths)_**

Visualize a penetration depth (1D or 2D) is a one of useful part of imaging. It gives a better understanding of frequency variations deeper when the magnetic field passes through a conductive or resistive geological structure.

* _**Penetration 1D**_ 

From penetration 1D plot, different frequencies can be visualized on the same graphical. If input frequency is not in survey frequency range, it will be interpolated. In this exercice, we randomly selected three frequencies ( 1024Hz, 4096 Hz and 8000 Hz) to visualize penetration 1D at approximating _**1km**_ depth.

>>> from viewer.plot import (Plot1d, Plot2d)
>>> selected frequencies = [1024, 8000] 
>>> Plot1d().penetration_1D(fn = data/edi   ,
  				selected_frequency =[1024,4096,  8000] )

 [***--> ref-out***](#wiki-example-ouput)

* _**Penetration 1D**_

It’s also easier to plot penetration 2D by specifying  the value imaging depth using `doi` parameter (depth of investigation to visualize). For instance, to expect to get more representative frequencies at **1km** imaging, it is better to set the `doi` param to **2km** around 2 times the image depth. For this example, `doi`  is set to 2km.

>>> Plot2d().penetration_2D(fn = data/edi ,  doi = 2000)

 [***--> ref-out***](#wiki-example-ouput)

##  **_[Pseudo-cross-section of resistivity and phases](#pseudo-cross-resistivities-and-phases)_**
 
Another important part of CSAMT data analysis is pseudo-section of resistivities which reveals information about the structure of the different depths (_Caldwell et al., 2004; Krieger and Peacock, 2014_). The visualization of pseudo-section plot is possible thought the following line of code: 
`delineate_phase` param in degree and `delineate_resistivity` in ohm-meters are optional parameters. 

> from pycsamt.viewer.plot import Plot2d
> Plot2d().pseudocrossResPhase(fn = 'data/edi',
>                              delineate_phase=[45], 
>                              delineate_resistivity = [1000]) 
 
  [***--> ref-out***](#wiki-example-ouput)

## **_[Plot static correction and write corrected _*.edi_ file by applying filters](#plot-static-correction)_**
 
Filters are enumerated above. The reference frequency  entioned in the whole script is the frequency at clean data. It is one main parameter, however, if not given, it will be computed automatically and interpolated if not  in the frequency range. 

* **_Plot static correction_**

It is easy to plot static correction using the _**reference frequency**_ and adding the number of points for `tma` filter, number of dipoles for `flma` filter and number of skin depth for ‘ama’ filter.  For better accuracy, it’s better to provide dipole length, if not, it will compute automatically. To plot the three filters at the same time, we use the joker ‘*’. 
>>> FILTER =’* 
>>> FILERpoints =7
>>> number_of_skinDepth =7.
>>> Plot1d().plot_static_correction(data_fn = data/edi, 
                                    frequency_id= reference_frequency,
 			         number_of_points=FILERpoints,
                                    number_of_skin_depth = number_of_skinDepth,
                                    ADD_FILTER =FILTER)

A.3.1. Output corrected edi-files
To apply filters for uncorrected edi, we use module corr of processing sub-package. The following script allow to write corrected edi files by applying ‘ama’ filter  at 7 skin depths with reference frequency equal to 8192 Hz. 
>>> from csamtpy.ff.processing.corr import shifting
>>> number_of_skin_depth =7.
>>> corr_obj= shifting().write_corrected_edi(data_fn = data/edi, 
                             reference_frequency=8192,
                             number_of_skin_depth=7., 
                             dipole_length =dipoleLength, 
                             FILTER=’ama’, 
                             savepath =savepath )

A.4. Visualize models and write x, y, z iteration files for software modeling’s.  
Occam input files are created using MTpy softwares and were located in `occam2D` directory and will refer accordingly. 

A.4.1. Plot occam2D model indel 
Visualize a 2D resistivity model at 1km depth   requires a few steps of Python shell: 
>>> plot2d().plot_occam2dModel(
mesh_fn= data/occam2D/Occam2DMesh, 
                    	iter_fn = data/occam2D/'ITER17.iter, 
                    	model_fn = data/occam2D/Occam2DModel, 
                   	 data_fn = data/occam2D/OccamDataFile.dat, doi =’1km’)

A.4.1. Output models x,y,z files or Bo Yang file.
To output model from “golden software” it is possible to add elevation if elevation exists. The following line of codes describes the creation of output model file:
>>> from csamtpy.modeling.occam2d import Iter2Dat as i2d
>>>occam_iter2dat_obj=i2d(mesh_fn= data/occam2D/Occam2DMesh, 
iter_fn = data/occam2D/ITER17.iter,
 model_fn = data/occam2D/Occam2DModel,
 data_fn = data/occam2D/OccamDataFile.dat)
>>> occam_iter2dat_obj.write_iter2dat_file(doi=’1km’, savepath =savepath )

A.5. Build ‘pseudo-stratigraphy log’ 
True resistivity values (in Ω.m) and the layer names got from hydrogeological firms and geological company respectively are included into 2D inversion results. If layer names are not provided, software will give a corresponding layer name from its inner database according to standard electrical rocks properties. For this example, inputs are: 
>>> INPUT_RESISTIVITIES = [66,70, 180, 1000, 3000, 10000, 20000]
>>> INPUT_LAYERS = ['river water', 'fracture zone’, 'granite ', 'Most Weathered', 'Less Weathered']

To build or to output model file, we need a step descent parameter as one of the main parameters to build ‘pseudo-stratigraphy log’. If not given, step descent will be 20% of imaging depth.  The step descent value in meter is the depth is used to divide the input OCCAM2D resistivity model into different resistivities block models.  At this level, the program breaks and forces model value to be close by averaging and replaced rho) with input true resistivity values. The step descent for this study is:
>>> STEP_DESCENT = 200 

The image depth is selected at 1km and we visualized the pseudo sequence at station 43. The following code expect to get the results.  
>>> DOI = 1km 
>>> station_to_visualize =”S43” 
>>>  plot2d().plot_Pseudolog( station_id= station_to_visualize, 
                            input_resistivities=INPUT_RESISTIVITIES, 
                            input_layers =INPUT_LAYERS,
                            step_descent =STEP_DESCENT,
                            doi =DOI)

A.6. Export stratigraphy model files.  
To build stratigraphy map or to compare OCCAM2D inversion model with the new 2D resistivity model including true resistivities values, we can decide to export new resistivity model to “Goldern software” and/or “oasis Montaj”. If elevation exists, we can add elevation into elevation parameter.

A.6.1. Export to “Goldern software”. 
The script below is used to export stratigraphy model to Goldern software(surfer).
>>> from geodrill.geoCore.geodrill import Geodrill
>>> geo_obj = Geodrill(  input_resistivities=INPUT_RESISTIVITIES, 
input_layers =INPUT_LAYERS ,
step_descent =STEP_DESCENT,
doi =DOI,
 mesh_fn= data/occam2D/Occam2DMesh,
 iter_fn = data/occam2D/ITER17.iter,
model_fn = data/occam2D/Occam2DModel,
data_fn = data/occam2D/OccamDataFile.dat) 

>>> geo_obj.to_golden_software(filename =filename , 
to_negative_depth= True, savepath =savepath )

A.6.1. Export to “Oasis montaj software”. 
To export to ‘oasis’, it is necessary to add station profile coordinates such as easting and northing coordinates values. For this example, we decide to output new model resistivity in Ω.m values to log10 values by setting to_log10 parameter to True. 
>>> geo_obj.to_oasis_montaj (profile_fn = data/ avg/K1.stn,
 to_negative_depth = True,
to_log10 =True, savepath =savepath)

A.7. Rebuild ‘Borehole or well data and/or geochemistry sample’ 
To build borehole data from geological information and/or geochemistry sample from survey area. It’s possible build manually stratigraphy log step by step by inputting the value of top and bottom at each stratum. The software could build automatically borehole or well data by setting ‘build_manually_welldata’ parameter to False by adding a log parser *.csv file. An example of parser *.csv file (nbleDH.csv for illustration) is located in data/drill_example_files directory. In this example we use the jocker “*” to let the program build all data i.e. drill collar, drill geology, drill geochemistry sample, drill elevation and azimuth. The following lines of codes gives the expected results: 
>>> from geodrill.geoCore.geodrill import Drill
>>> borehole_obj = Drill (well_filename= data/drill_example_files/ nbleDH.csv, 
                   		build_manually_welldata= buid_borehole_manually)
>>> borehole_obj.writeDHData(data2write=’*’) 
                         savepath = savepath)

A.7. Update and upgrade geodatabase 
Adding more geological information is an important way to get accuracy about the “pseudo-stratigraphy log “construction as well as the model generation.  ‘update -and-upgrade-geodatabase’ script is located in geoDB directory and not part of the script’s directory. For this example, we give an example to update and upgrade “massive sulphide” as new geological formation into the database. We presume that “massive sulphide” doesn’t not exist in our database. 
We firstly set ‘massive sulphide’ informations “into an ‘updrade_geo_dict’ dictionary: 
  >>> upgrade_geo_dict = {'name': ’massive sulphide’,
'pattern': 258.',
pat_size': 1.5, 
'pat_density': .23,
'pat_thickness': 2., 
'electrical_props': [1e5 ,  1e3],
 'hatch': '+.//.Oo',
'colorMPL': (1.0, 0.25, 0.) 
}
Some columns of Database are property of database like ‘rgb’ FGDC , code, label etc. If values are provided, values are systematically rejected.  Then we could upgrade the database following this command line: 
>>> from geodrill.geoDB.sql_recorder import GeoDataBase  
>>> geodatabase_obj= GeoDataBase._add_geo_structure( **upgrade_geo_dict )

We can now try to change the old electrical property of massive sufphide by new resistivity range [1e0, 1e-2]. Before update information, user can decide to check whether the geological formation already exists or not. If geological information exists, program will show content information’s through this command line: 
>>> GeoDataBase()._reminder_geo_recorder(‘massive sulphide’)
Update is possible through the following script: 
>>> update_geo_dict = {'name': ‘massive sulphide’, 
'electrical_props': [1e0  ,  1e-2].
 }
>>> GeoDataBase()._update_geo_structure(**update_geo_dict)
