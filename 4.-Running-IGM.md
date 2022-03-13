
# The most simple usage

Assuming the necessary input files to be available, the easiest way to run IGM is to run the following command in a Unix terminal:

	export PYTHONPATH=/your/path/to/IGM/src # or cp /your/path/to/IGM/src/igm.py .
	python -c "from igm import igm ; igm = igm() ; igm.run()" --tstart 0 --usegpu False

which imports the igm class, creates an element of the igm class, and runs it with desired options like `--tstart 0`. The list of options can be checked just adding `--help`. Here are the most important ones:

	  --working_dir         Working directory
	  --model_lib_path      Path of the trained ice flow emulator
	  --geology_file        Geology file name
	  --tstart              Starting time
	  --tend                End time
	  --tsave               Saving frequency
	  --plot_result         Plot results in png when saved (alternative to NetCDF)
	  --plot_live           Plot live the results during computation
	  --usegpu              Use the GPU (recommended if you have one)
	  --cfl                 CFL number for the transport scheme stability (must be below 1)
	  --mb_simple_file      Time-varying parameters of the "simple" SMB model (like ELA)
	  --init_strflowctrl    Initial value of the Strength Flow Control 

# A simple usage with higher control

Alertantively, you may run *python igm-run.py*, where the file *igm-run.py* contains:
```python
from igm import igm 
igm = igm() 
igm.run()
```
or equivalently (this long version provides explicitly all steps of the glacier evolution model, Fig.1):
```python
import tensorflow as tf
from igm import igm
igm = igm()

igm.initialize()  
with tf.device(igm.device_name):
    igm.load_ncdf_data(igm.config.geology_file)
    igm.initialize_fields()               
    igm.initialize_iceflow()
    igm.update_climate()
    igm.update_smb()
    igm.update_iceflow()                    
    igm.update_ncdf_ex()
    igm.update_ncdf_ts()
    igm.print_info()
    while igm.t < igm.config.tend:                       
	igm.update_climate()
	igm.update_smb()
	igm.update_iceflow()
	igm.update_t_dt() 
	igm.update_thk()       
	igm.update_ncdf_ex()
	igm.update_ncdf_ts()
	igm.update_plot()
	igm.print_info()
```

By doing so, one can easily access any igm variables (see the list of variables below) on the fly, e.g., one can plot the ice thickness with the following command:
```python
import matplotlib.pyplot as plt
plt.imshow(igm.thk,origin='lower') ; plt.colorbar()
```

You can also bring own modifications in the loop, e.g., the following line imposes zero mass balance above 4000 m asl. 
```python
igm.smb.assign( tf.where(igm.usurf > 4000, 0, igm.smb) )
```

# Advanced usage

For more advanced usage with custumized model components, you may add your own routine by building a new class igm that inherits from igm to keep cores functions as follows:
```python
from igm import igm 
class igm(igm):
    def update_my_field(self):
	  self.myfield.assign( ... )
```

and then include 'igm.update_my_field()' in the time loop above (e.g. between 'igm.update_smb()' and 'igm.update_iceflow()'). In that case you can no longer use the shortcut 'igm.run()'. For custumized mass balance or climate update function, you may do that without modifying the main loop (i.e. keeping 'igm.run()') by defining you own routine named update_smb_mysmb and making sure to activate it by setting the parameter igm.config.type_mass_balance = 'mysmb'. For instance, an implementation of the mass balance function 'sinus' with an oscillating ELA looks like
```python
import tensorflow as tf
import math
from igm import igm 

class igm(igm):

    def update_smb_sinus(self):
	ela = 2800 + 500*math.sin((self.t/50)*math.pi)  # define ELA
	smb = self.usurf - ela
	smb *= tf.where( smb < 0, 0.005, 0.009)  # multiply with ablat. and accum. gradients
	smb = tf.clip_by_value(smb, -100, 2.0)   # clip accumulation to 2 m/y
	self.smb.assign( smb )

igm = igm()
igm.config.type_mass_balance = 'sinus' # do not forget to select the mass balance routine in use
igm.run()
```