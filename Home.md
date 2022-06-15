The Instructed Glacier Model (IGM) simulates the ice dynamics, surface mass balance, and its coupling through mass conservation to predict the evolution of glaciers, icefields, or ice sheets.

The specificity of IGM is that it models the ice flow by a Convolutional Neural Network (CNN), which is trained with state-of-the-art ice flow models. By doing so, the most computationally demanding model component is substituted by a cheap emulator, permitting speed-up of several orders of magnitude at the cost of a minor loss in accuracy. In addition, this permits facilitating the preliminary step of inverse modeling to assimilate data.

IGM consists of an open-source Python code, which runs across both CPU and GPU and deals with two-dimensional gridded input and output data. Together with a companion library of ice flow emulators, IGM permits user-friendly, highly efficient, and mechanically state-of-the-art glacier simulations.

To run IGM, you are required to provide at least topographical data (the bedrock, and initial ice thickness if any) in a NetCDF file usually called geology.nc. For modeling present-day glacier, IGM includes an inverse modeling/data assimilation module that permits to find optimal conditions (e.g. ice thickness but not only) that fit observational data (provided in a file called observation.nc by default). The workflow that includes optional inverse modelling and core forward modelling is depicted in the following flowchart.

![](https://github.com/jouvetg/igm/blob/main/fig/invert-forward.png)