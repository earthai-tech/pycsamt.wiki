# **Contents**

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

* 5.3. [Plot fitting curves](#plot-fitting-curves)

### 6. [Modeling with occam2D](#modeling-with-occam2d)

* 6.1. [Build OccamD inputfiles](#build-occamd-inputfiles)

* 6.2. [Plot occam2D model](#plot-occamd-model)

* 6.3.  [Misfit2D](#misfit2d)

* 6.3. [Output models x,y,z files](#output-models-xyz-files)

* 6.4. [Build pseudo-stratigraphy log](#build-pseudo-stratigraphy-log)

  * 6.4.1. [Build Pseudo-sequence](#build-pseudo-sequence) 

  * 6.4.2. [Build Geostratigraphic and MisfitG maps](#build-geostratigraphic-and-misfitg-maps) 

  * 6.4.3. [Plot the pseudostratigraphic log](#plot-the-pseudostratigraphic-log) 

* 6.5. [Export stratigraphy model files](#export-stratigraphy-model-files)

* 6.6. [Build Borehole or well data and/or geochemistry sample](#build-borehole-or-well-data-andor-geochemistry-sample)

### 7. [Update and upgrade GeoDataBase](#update-and-upgrade-the-geodatabase)

### 8. [Conclusions](#conclusions)

# _Units used_    

* Frequency : [F] in Hz 
* Skin depth (sigma):  sigma  = 503 *sqrt([Rho]/[F]) in meters(m). 
* Apparent resistivy(Rho) : in Ω.m 
* E-field magnitude : [E]=  microvolt/meter (muv/m)
* H-field magnitude : [H] =  gamma /amp 
* Impedance Tensor [Z] in 2*2 matrices : [Z] = [E]/[H]:  km/s
* Angle : Theta in degrees clockwise 
* Location coordinates ( X =N-S , Y = E-W) in m. 
* Coordinates in (UTM- Easting, Northing ) m. 
* Geomagnetic North : 0 degree azimuth 
* Step descent in m.
* Input true resistivities in Ω.m 

# _**Introduction**_

This section shows some main scripts of pyCSAMT to generate different output files and plots visualization. Example data sets and command-line scripts are a part of the pyCSAMT package in [Git repository](https://github.com/WEgeophysics/pyCSAMT) and can be found in the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data). For the remainder of this exercise, we refer to the [data directory](https://github.com/WEgeophysics/pyCSAMT/tree/master/data) and we thus refer to the locations accordingly. At the time, this wiki page is written, pyCSAMT has not deployed to [PyPi](https://pypi.org/) server yet waiting for scientific paper publication. However, some internal console scripts are still running, but the full functionalities are found by browsing the whole modules or using _***_.py**_ files in [scripts](https://github.com/WEgeophysics/pyCSAMT/tree/master/scripts) directory.  For this exercise,  the full shell command, as well as the console scripts, will be used for code implementation.

**Exercise statement**

We assume CSAMT raw data were collected from Zonge International Engineering with GDP32-II multifunctional and raw data are in **_.avg_** (e.g. _K1.AVG _plainly file) without any private proper software for data processing. The survey took place in _some-where_ area and our save path is: ``` savepath = data/some-where-outputs ```. The following example will be focused on the representative _line K1_ of _some-where_ survey. To see the expected result after code implementation, click on [***--> ref-out***](#wiki-image)

#  [_**How to convert zonge _*.avg_ format to SEG _*.edi_ format?**_](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

##  [_**Quick analysis of E-H magnitudes with errors propagation**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_curves) 

Before converting raw data in ****.avg*** format, let do a **quick analysis of E-H-magnitudes with errors propagation** to see see how raw data, as well as error propagations, are arranged. For this example, we intend to visualize information of line K1 at sites number 1, number 10, and number 20 which mean station id S00, S09, and S19 respectively. Running the following script gives an expected result: 
```
from pycsamt.viewer.plot import Plot1d 
plot1d().plot_curves(fn = 'data/avg/K1.avg' , selected_stations=[1, 10, 20])
```
   [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/line01-qa.png)

* If the raw file (**_*.avg_**) file is **F2** (type2) which means the file is partially preprocessed on the field with Zonge ASTATIC software, rebuilding the plainly **_*.avg_** file (K1.AVG-type 1) including different error propagations before converting to SEG _*edi_ format, is useful. This is possible through the process below:
```
from pycsamt.ff.core.avg import Avg 
Avg().avg_write_2_to_1(data_fn= 'data/avg/K2.avg', savepath =savepath)
```
  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/data/avg/K2_2_to_1.avg)

[Note](#Note) : Mostly **_*.avg_** file comes with the station profile file in **_*.stn_** format  which contains the station location easting/northing coordinates values or latitude/longitude values in degree decimals. For the remainder, available CSAMT filters are  [_flma_](#https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_FLMA)= _fixed length-dipole moving average_ , **[_tma_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_TMA)=_trimming moving-average_ , [_ama_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.zcalculator.compute_AMA)=_adaptative moving average_. [ss](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi) =_static shift removal_ and [_dist_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)= _distorsion removal_ are also useful filters when MT data are provided.

##  [**_Convert raw _*.avg_ file to SEG _*.edi_ file_**](https://pycsamt.readthedocs.io/en/latest/csamt.html#pycsamt.ff.core.avg.Avg.avg_to_edifile)

 To convert raw _*.avg_ file to SEG _*.edi_ file, it’s possible to apply filters by adding the name of the available filter (e.g. _‘tma’_ , _‘ama_’ or _‘flma’_ filter) through the argument `apply filter`. In addition, the program could detect which kind of data is provided either **MT** or **EMAP** data. The example below is to write plainly _K1.AVG_ file with its station profile _ K1.stn_ to **EMAP** _*.edi_ format without apply any filter. 
 
```
from pycsamt.ff.core import CSAMT
avg_obj= CSAMT().avg2edi(data_fn= 'data/avg/K1.avg', profile_fn = 'data/avg/K1.stn', savepath =savepath)
```
 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputAVG2EDI_)

**[Note](#note)**: For the following demonstration , **_*.edi_** files generated from _K1.avg_ of _some-where area line K1_ will be used as reference input file, However _K1.avg_ file with station location file(_K1.stn_) can straightforwardly be used by setting `profile_stn` param to the full path to station profile file (_*.stn_).

# [_**Plot Penetration depths 1D & 2D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot)

Visualize a penetration depth (1D or 2D) is one of the useful parts of imaging and gives a better understanding of frequency variations in deep when the magnetic field passes through a conductive or resistive geological structure.

## [_**Penetration 1D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.penetration1D)

From the penetration 1D plot, different frequencies can be visualized on the same graphical. If the input frequency is not in the survey frequency range, it will be interpolated. We randomly selected three frequencies ( 1024Hz, 4096 Hz, and 8000 Hz) for this exercise to visualize penetration 1D at approximating _**1km**_ depth.

```
from pycsamt.viewer.plot import Plot1d 
Plot1d().penetration1D(fn ='data/edi', selected_frequency=[1024, 4096, 8000]) 
```
![k1.p1d_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/k1_p1d_resp.PNG)

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/k1_p1d.png)

## [_**Penetration 2D**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.penetration2D)

It’s also easier to plot penetration 2D by specifying the value of imaging depth using `doi` parameter (depth of investigation). For instance, to expect to get more representative frequencies at **1km** depth for imaging, it is better to set the `doi` param to **2km** around 2 times the image depth. 

```
from pycsamt.viewer.plot import Plot2d
Plot2d().penetration2D(fn= 'data/edi', doi=2000)
```

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/k1_p2d.PNG)

# [_**Pseudo-cross-section of resistivity and phase**_](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.pseudocrossResPhase)
 
Another important part of CSAMT data analysis is the pseudo-cross-section of resistivities which reveals information about the structure of the different depths (_Caldwell et al., 2004; Krieger and Peacock, 2014_). The visualization of pseudo-section plot is possible through the following line of code: 
`delineate_phase` param in degree and `delineate_resistivity` in ohm-meters are optional parameters. 

```
from pycsamt.viewer.plot import Plot2d
plot2d_obj.pseudocrossResPhase(fn='data/edi', delineate_resistivity=1000, delineate_phase=45)
```
 
  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/K1_pseudo_raw.png)

## [_**Plot static correction and correct  _*.edi_ file by applying filters**_](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)
 
The reference frequency one main parameter and is the frequency at clean data. However, if the value is given and does not exist in the frequency range, the value will be interpolated otherwise it will be computed automatically. 

##  [**_Plot static correction_**](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot1d.plot_static_correction)

It is easy to plot static correction using the _**reference frequency**_ by setting the `number_of_points` param for `tma|flma` filters and the `number_of_skin_depth` param for `ama` filter.  To have control of expected results, it’s better to provide dipole length value by setting `dipole_length` param in _meter_. If not provided, dipole length will compute automatically. To also plot the three filters on the same graphical, use the joker `*`. For instance: 
```
from pycsamt.viewer.plot import Plot1d 
Plot1d().plot_static_correction(data_fn ='data/edi' , 
                                    frequency_id= None,
                                    number_of_points=7, 
                                    ADD_FILTER ='*', 
                                    number_of_skin_depth = 7, 
                                   )
```

  [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/stacor_amatmaflma.png)

As you can see below the **_reference frequency_** is automatically computed.

![k1_pstatcor_resp](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/k1_pstatcor_resp.PNG)

##  [**_Output corrected edi-files_**](https://pycsamt.readthedocs.io/en/latest/processing.html#pycsamt.ff.processing.corr.shifting.write_corrected_edi)

To apply filters to correct  _***.edi**_ files, and to have control of output files, use module `pycsamt.ff.processing.corr.shifting.write_corrected_edi` member of processing `.processing.corr` module  to have full of functionality. For example, let write corrected **_*.edi_** files by applying the `ama` filter at 7 skin depths with a reference frequency equal to 8192. Hz. 

``` 
from pycsamt.ff.processing import Processing
Processing().correct_edi(data_fn = 'data/edi', 
                             reference_frequency=8192,
                             number_of_skin_depth=7, 
                             dipole_length =50, 
                             FILTER='ama', 
                             savepath =savepath )
```

 [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/tree/master/data/_outputEDIFiltered_TMA)

It's possible to use a console script command via 
```
$ correctedi data/edi -ft ama -f 8192 -dl 50 --nskin 7 -dl 50 --savepath=savepath
``` 

![ouputreport_corrected edi](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/write%20coorcted%20edi%20with%20console_resp.PNG)

It's also possible to correct **_*.edi _** data by applying differents filters and to compare differents expected results by using `pycsamt.viewer.plot.Plot2d.pseudocrossResPhase` member of `.plot.Plot2d` module. The following results are yielded : 

* [**_-->ref-out-ama_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-ama.png), 
* [**_--> ref-out-tma_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-tma.png)
* [**_-->ref-out-flma_**](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/k1-flma.png) 

and you could possibly compare the results above with a 2D unclean map here [_**-->ref-out**_](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/K1_pseudo_raw.png). 

# [_**Modeling with occam2D**_](https://pycsamt.readthedocs.io/en/latest/modeling.html#package-modeling)

## [**_Build Occam2D inputfiles_**](https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.occam2d_write.buildingInputfiles)

For the remainder, pyCSAMT can straightforwardly call [MTpy](https://github.com/MTgeophysics/mtpy) toolbox to build _occam2d inputfiles_ from SEG _*.edi_ files for inversion. If [MTpy](https://github.com/MTgeophysics/mtpy) is not installed yet,  it's feasible to forthright  run `pycsamt.modeling.occam2d.occam2d_write.buildingInputfiles` to get  `mtpy`  automatically installed. However to avoid conflict of packages, it's better to set a new virtual environment when using a modeling package ([see installation guide](https://github.com/WEgeophysics/pyCSAMT/wiki/pyCSAMT-installation-guide-for-Windows--and-Linux_). Furthermore, occam2d input files (_Occam2DMesh_, _Occam2DModel_, _Startup'_,_'OccamDataFile.dat'_)  can build by entering input parameters in a console script ``` $ occambuildinputs --help ```

For demonstration, we specified all parameter values to have control of what we are expected to get. 
 
``` 
from  pycsamt.modeling.occam2d import occam2d_write
occam2d_write.buildingInputfiles(edi_fn ='data/edi',
                            n_layers = 31 , 
                            iteration_to_run= 100., 
                            resistivity_start = 1., 
                            res_tm_err= 10., 
                            phase_tm_err= 20., 
                            occam_mode= '6,
                            cell_width = 5 , 
                            z1_layer =5., 
                            z_target = 1100., 
                            x_pad_multiplier = 1.7, 
                            trigger =1.12,
                            z1_layer =5., 
                            z_target = 1100.,  
                            z_bottom =5000., 
                            trigger =1.12,
                            geoelectric_strike= 34 z_bottom =5000.,
                            intp_freq_logspace =(-1, 4, 17), 
                            interpolate_freq= True,  
                        )
```
To turn it into a command line, it should be 
```
$ occambuildinputs data/edi -nl 31 -niter 100 -rho0 1. -ertm 10. -eptm 20. -mode 6 -cw 5 -xpad 1.7 -z1 5 -z 1100 --z-bottom=5000 --brick-trigger=1.12 --strike=34 --ifreqrange -1 4 17 --ifreq  
``` 
However, for the CSAMT survey, the parameters aforementioned are default so just merely run ``` $ occambuildinputs data/edi ``` to build the default files. To have full control of the model input files, it is recommended to provide specific parameters. 

![occaminpu_output](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/codes/following%20output%20ocam%20inputfiles.PNG)

##  [**_Plot fitting curves_**](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.modeling.occam2d.Plot2d.plotResponse )

 An illustration of some fitting curves of resistivity and phase inversion after applying to observed data the static shift correction. 
```
from pycsamt.modeling.occam2d import plotResponse 
resPath =r'data/inversionFiles'                  # path to (data and response) inversion files (data and response) for each line
_=plotResponse(data_fn =resPath,
                stations = ['S00', 'S04', 's08', 'S12'],  # sites to visualize 
                  rms =['1.013', '1.451', '1.00', '1.069'], # rms of each line
                 error_type ='resi' )
``` 
Click [here](https://github.com/WEgeophysics/pyCSAMT/blob/develop/examples/examplefitcurves.png) to see the reference output. 

##  [**_Plot occam2D model_**](https://pycsamt.readthedocs.io/en/latest/viewer.html#pycsamt.viewer.plot.Plot2d.plot_occam2dModel)

With a few steps of the Python shell, we can visualize a 2D resistivity model at `doi` = 1km depth. However, the best approach is to keep all the occam2d model files in a dictionary named `crm_files` located in the directory ` data/occam2d` directory' like:
```
crmfiles= dict(data = 'occamDataFile.data', mesh_fn='Occam2DMesh', iter_fn = 'ITER17.iter', model_fn ='Occam2DModel' )
crmfiles= {key: os.path.join('data/occam2d', file) for f in crm.values()} # join the path to each individual file.
```
The model can be visualized  at `1km` depth via  the following script
``` 
from pycsamt.viewer.plot import Plot2d 
Plot2d().plot_occam2dModel(  doi='1km', show_report=True, **crmfiles) 
```

if the `show_report` param is set to  `True`, the following report will be generated and may use in groundwater exploration.

![show report](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/k1-poc2model_3_report.PNG)

[***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/model_with%20occam2D.png)

## [**_Misfit2D_**](#https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.getMisfit)

To plot the  `misfit` from measured data and the calculated inversion data, bring the _occam response file_ (_*.rep_) and  _Occamlogfile_ (optional _*.logfile_).

```
from pycsamt.modeling.occam2d import getMisfit 
 _=getMisfit(logfile=os.path.join('data/occam2d', 'LogFile.logfile'), 
                                  **crmfiles) # use the response file located in dict `crmfiles`

```
To see the output, click [here](https://github.com/WEgeophysics/pyCSAMT/blob/develop/examples/misfit.png).

## [**_Output models x,y,z files_**](#https://pycsamt.readthedocs.io/en/latest/modeling.html#pycsamt.modeling.occam2d.Iter2Dat)
 
x, y, z model outputs can be used to plot a 2D resistivity model with _golden software _. The following line of codes describes the creation of the output model file:

``` 
from pycsamt.modeling.occam2d import Iter2Dat as i2d 
i2d(**crmfiles).write_iter2dat_file(doi ='1km', savepath =savepath) 
```

![i2d report](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/iter_2d_code_resp.PNG)


##  [_**Build pseudo-stratigraphic log**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geocore.geo_build_strata_logs)

It's possible to generate a new resistivity model from specific values of geological, geophysical, and borehole information obtained on survey areas such  **_the true resistivity of some layers and rocks_**, _**their electrical properties**_ as well as some _**layer names**_. 
True resistivity values (in Ω.m) and the layer names got from the hydrogeological firm and geological company respectively can be included in 2D inversion results. If layer names are not provided, the software will give a corresponding layer name according to standard electrical rock properties from its inner database. For instance,  data **'river water'(66,70 Ω.m)**, **'fracture zone'(70-180 Ω.m)**, **'Augen gneiss'(180-1235.Ω.m)**, **'altered rock'(1235.-2202 Ω.m)** and  **'granite'(2202.-7000 Ω.m)**  are additional data collected in _some-where_ area. 

###  [_**Build pseudo-sequence**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geocore.geo_build_strata_logs)
 
A pseudo-sequence is the sequence logs known as the intermediate process (under the hood) to build the stratigraphic model (NM) from the collected boreholes/wells in addition to the geological data. Indeed, to build or output a new resistivity model file,  a `step_descent` parameter is needed. Indeed, `step_descent` is one of the main parameters to build a _**pseudo-sequence log**_. If not given, `step_descent` will be _**20%**_ of imaging depth.  The `step_descent` value in the meter is the depth used to divide the input OCCAM2D resistivity model into different resistivities block models.  At this level, the program breaks and forces the model value to be close to input true resistivity values. The `step_descent` set for _some-where_ area is **200.m** and the image depth intended to visualize is _1km_ depth at station _43_. The following line of code gives the reference output below. 
``` 
from pycsamt.viewer.plot import Plot2d 
INPUT_RESISTIVITIES = [66,70, 180, 1235, 2202, 7000] 
INPUT_LAYERS = ['river water', 'fracture zone' , 'augen gneiss','altered rock', 'granite', 'igneous rocks']
STEP_DESCENT = 200.

Plot2d().plot_Pseudolog( station_id= 'S43', input_resistivities=INPUT_RESISTIVITIES, input_layers =INPUT_LAYERS , step_descent =STEP_DESCENT,
                            doi ='1km', **crm_files
                            )
```
Have a look at the following outputs report and see [***--> ref-out***](https://github.com/WEgeophysics/pyCSAMT/blob/master/quick_examples/wiki-images_quick_works/pseudo_seq.PNG)

![pseudlogoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/plot_pseudo-log_3_ouput.PNG)

###  [_**Build Geostratigraphy and MisfitG maps**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geocore.GeoStratigraphy)

To evaluate the model errors `misfit G` between the new resistivity model or stratigraphy models(NMs) from inversion models/forward model (CRMs), 
 `misfit_G` argument should be to `True`. Indeed, the `Misfit G` computation is the best way to see whether different layers with their corresponding resistivity values are misclassified or not. With a few steps of codes we can check the process:
```
from pycsamt.geodrill.geocore import GeoStratigraphy
>>> geosObj = GeoStratigraphy(**crmfiles,
...                      input_resistivities=INPUT_RESISTIVITIES, 
...                      input_layers=INPUT_LAYERS )
>>> geosObj.stratigraphyModel(kind='nm', misfit_G =False)           # 'nm':New Model
```
click [here](https://github.com/WEgeophysics/pyCSAMT/blob/develop/examples/geofit.PNG) for reference output. 

Another practical way to build the stratigraphic map is to gather all the input informations into a single `*.json` or `*.yml` file like : 
```
# somewhere_info.json
{
  "input_layers": [
    "river water",
    "fracture zone",
    "augen gneiss",
    "altered rock",
    "granite",
    "igneous rocks",
  ],
  "input_resistivities": [
    66,
    70,
    180,
    1235,
    2202,
    7000,
  ],
  "data_fn": "data/occam2D\\OccamDataFile.dat",
  "iter_fn": "data/occam2D\\ITER17.iter",
  "mesh_fn": "data/occam2D\\Occam2DMesh",
  "model_fn": "data/occam2D\\Occam2DModel",
  "ptol": 0.1,
  "beta": 5,
  "n_epochs": 100,
  "build": true
```
Then, use the command line to build the model like :
 ```
$ nm -c somewhere_infos.json --show
 ```
 or to visualize the `Misfit G` map 
```
$ nm -c somewhere_infos.yml --show --misfit 
```

###  [_**Plot the pseudostratigraphic log**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geocore.GeoStratigraphy)

 Once the geostratigraphic model is built, we just need to call the model and extract at each station its corresponding  pseudostratigraphic log using the script below: 
```
from pycsamt.geodrill.geocore import GeoStratigraphy
station ='S00'      # station to visualize 
zoom =None          
GeoStratigraphy.plotPseudostratigraphic(station =station, zoom = zoom )
``` 
The execution of the script above generates the output above: 
``` 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~[ PseudoStratigraphic Details: Station = S00 ]~~~~~~~~~~~~~~~~~~~~~~~~~~~~
------------------------------------------------------------------------------------------------------
|      Rank |            Stratum             |         Thick-range(m)         |     Thickness(m)     |
------------------------------------------------------------------------------------------------------
|        1. |         altered rock           |         0.0 ----- 6.0          |         6.0          |
|        2. |          augen gneiss          |         6.0 ----- 13.0         |         7.0          |
|        3. |            granite             |        13.0 ----- 29.0         |         16.0         |
|        4. |         fracture zone          |        29.0 ----- 49.0         |         20.0         |
|        5. |         igneous rocks          |        49.0 ----- 249.0        |        200.0         |
|        6. |         altered rock           |       249.0 ----- 289.0        |         40.0         |
|        7. |            granite             |       289.0 ----- 529.0        |        240.0         |
|        8. |         igneous rocks          |       529.0 ----- 699.0        |        170.0         |
|        9. |         basement rocks         |       699.0 ----- 999.0        |        300.0         |
------------------------------------------------------------------------------------------------------
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ Survey Line: Occam2D files properties ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
|model = Occam2DModel     |iter  = ITER17.iter      |mesh  = Occam2DMesh      |data  = OccamDataFile.dat|
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
``` 
click [here](https://github.com/WEgeophysics/pyCSAMT/blob/develop/examples/pseudostratigraphic_log.PNG) for reference output. 

It's possible to zoom the most interesting part of the log by setting the argument `zoom`, the running 
script above with `zoom ='25%'` gives the following [ouput](https://github.com/WEgeophysics/pyCSAMT/blob/develop/quick_examples/zoom25.PNG). 
The following command line does the same task
``` 
$ pseudostratigraphic --station=S10 --zoom=25% 
```

## [_**Export stratigraphy model files**_](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geoCore.geodrill.Geodrill)

To visualize the new resistivity model (geostratigraphic map) to external software, one can export the geostratigraphic map to [GoldenSoftware](https://www.goldensoftware.com/products/surfer) and/or [OasisMontaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf) for instance. If elevation exists, elevation can be added to the `elevation` parameter.

The script below is used to export the stratigraphy model to [Goldern software(surfer)](https://www.goldensoftware.com/products/surfer).
```
from pycsamt.geodrill.geocore import Geodrill 
geo_obj = Geodrill(  input_resistivities=INPUT_RESISTIVITIES, 
                 input_layers =INPUT_LAYERS ,
                 step_descent =STEP_DESCENT,
                 doi =DOI, 
                 **crmfiles,
geob_obj.to_golden_software(filename ='some-where', 
                            elevation =elevation,  
                            to_negative_depth=True) 
```
![](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/export2gf_output.PNG)

* To export to [Oasis monaj](http://updates.geosoft.com/downloads/files/how-to-guides/Oasis_montaj_Gridding.pdf), it is necessary to add station profile UTM coordinates (Easting and Northing) or set the station profile file (_*.stn_) of the survey line. New model resistivity in Ω.m values, including the values of true resistivities collected, is outputted in log10 values by setting `to_log10` param to _True_:

```
geo_obj.to_oasis_montaj(profile_fn ='data/avg/K1.stn',  # useful to add station location coordinates
                        to_negative_depth=True, to_log10=True, savepath =savepath)
```
![export2oasoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/export2oas_outp.PNG)


# **_[Build Borehole or well data and/or geochemistry sample](https://pycsamt.readthedocs.io/en/latest/geocore.html#pycsamt.geodrill.geocore.Geosurface)_**
 
To build borehole data from geological information and/or geochemistry sample from the survey area. It’s possible to build a manual stratigraphy log step by step by inputting the value of the top and bottom values of each stratum. The software could build automatically _borehole_ or _well_ data by setting the `build_manually_welldata` parameter to _False_ and providing a log parser in **_*.csv_** format. An example of parser **_*.csv file_** (_nbleDH.csv_ for illustration) is located in ` data/drill_example_files`  directory. In addition, the jocker `*` is used to build all data i.e. _drill collar_, _drill geology_, _drill geochemistry sample_, _drill elevation,_, and _azimuth_. The following lines of codes give the expected results: 

```
from pycsamt.geodrill.geocore import Drill
Drill (well_filename= 'data/drill_example-files/nbleH.csv', 
                   auto= True). writeDHData(data2write='*', savepath  = savepath )
```
![export2oasoutput](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/build_drill_code2+ouput.PNG)

# **_[Update and upgrade the geodatabase](#https://pycsamt.readthedocs.io/en/latest/geodb.html#package-geodatabase)_**

Adding more geological information is an important way to accurate the “pseudo-stratigraphy log construction as well as the model generation. _**Update**_ and **_upgrade_** the geodatabase is sensitive. For this reason, the main script ` update-and-upgrade-geodatabase.py`  is not part of `scripts/` directory and is located  in ` /pycsamt/geodrill/ ` folder. This is an example to update and upgrade _**'massive sulphide'**_ as a new geological formation into the database. We presume that _**massive sulfide**_ does not exist in the software database. Follow the steps below to succeed in updating or upgrading the database.

*  We firstly set _massive sulphide_ informations into an ‘updrade_geo_dict’ dictionary:
```
upgrade_geo_dict = {
                    'name': 'massive sulphide', 
                    'pattern': 258., 
                    'pat_size':1.5, 
                    'pat_density':.23, 
                    'pat_thickness': 2.,
                    'electrical_props':[1e5 , 1e3] , 
                    'hatch': '+.//.O.o', 
                    'colorMPL': (1., .25, 0.), 
                    }
```
**[Note](#Note)**: Some columns are database properties like `rgb`, `FGDC` (Digital cartographic Standard for Geological Map Symbolization), `code`, `label`.  Values are systematically rejected if given, the properties are automatically set if the name of the new structure is provided. 

```
from pycsamt.geodrill.geodatabase import GeoDataBase 
geodatabase_obj= GeoDataBase._add_geo_structure( **upgrade_geo_dict )
```

The warning below is shown when the new input structure already exists in the geodatabase, therefore the best practice is to check whether the structure and its properties are already set in the database before any updating or upgrading.  
![massive report](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/warning%20if%20massive%20sufide%20exist.PNG)

The method to ascertain the existence of new structure is `_reminder_geo_recorder_`  from `.geodatabase.GeoDataBase` module. For instance `.reminder_gfeo_recorder('massive sulphide) ` yields the following information: 
```
GeoDataBase()._reminder_geo_recorder('massive sulphide')
```
![remaider](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/request%20successufully%20executed.PNG)

*  Because the structure exists then let's try to change for the same structure the old  **electrical property**  by new resistivity range **[1e0, 1e-2]**. 
through the following script and  to see what's happened : 

```
update_geo_dict = {'name': name_geo,'electrical_props':electrical_props}
GeoDataBase()._update_geo_structure(**update_geo_dict)
```
![update](https://github.com/WEgeophysics/pyCSAMT/blob/master/examples/wiki-images_quick_works/codes/update%20successed.PNG)

It's clearly visible above that the old  `electrical_props = 0.` of _massive sulfide_ is well replaced by tuple value ` electrical_props=(0.01, 1.0)`.
  
# _**Conclusions**_

We just give an overview of how pyCSAMT works, however many other functionalities can be found by scrolling the whole package such as **_straighten out coordinates, write edit-log, write avg2j (A.G Jones) files, plot RMS, plot topography azimuth, plot resistivity, and phases, plot forward response and residual, etc.._**. 


