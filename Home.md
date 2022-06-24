The Instructed Glacier Model (IGM) simulates the ice dynamics, surface mass balance, and its coupling through mass conservation to predict the evolution of glaciers, icefields, or ice sheets.

The specificity of IGM is that it models the ice flow by a neural network, which is trained with state-of-the-art ice flow models. By doing so, the most computationally demanding model component is substituted by a cheap emulator, permitting speed-up of several orders of magnitude compared to traditional physical models at the cost of a minor loss in accuracy. Furthermore, using a neural network instead of a physical ice flow model strongly facilitates the inverse modeling required to assimilate data.

IGM consists of an open-source Python package, which runs across both CPU and GPU and deals with two-dimensional gridded input and output data. Together with a companion library of ice flow emulators, IGM permits highly efficient and mechanically state-of-the-art. The structure of IGM facilitates the customization of model components to application and the coupling to other models. The computational efficiency of IGM is the result of fully-vectorialized mathematical operations thanks to the TensorFlow library.

To run IGM, you are required to provide at least topographical data (the bedrock, and initial ice thickness if any) in a NetCDF file usually called geology.nc. IGM includes an inverse modeling/data assimilation module (of interest only for modern glaciers) that seeks for optimal conditions (e.g. ice thickness but not only) that fit at best observational data (provided in a file called observation.nc by default). The workflow that includes optional inverse modeling and forward modeling is depicted in the following flowchart.

![](https://github.com/jouvetg/igm/blob/main/fig/invert-forward.png)

*How to start:* If you are unfamiliar with python, I recommend starting with [colab notebook](https://github.com/jouvetg/igm/wiki/1.-Quick-start-with-Colab-notebooks). Otherwise, I recommend first [installing](https://github.com/jouvetg/igm/wiki/2.-Installation) an igm python environment on your system and starting with [examples](https://github.com/jouvetg/igm/wiki/3.-Examples). Then, you may explore further the documentation.

*Operating System:* IGM was developed in a Linux environment but should on any system. At time of writing, IGM worked well on linux and windows OS, but issues were reported for the installation of TensorFlow on mac OS.

