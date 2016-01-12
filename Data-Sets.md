Teaser can benchmark mappers for simulated and real data. The main difference is that for simulated data, Teaser uses the source position of each read as given by the simulator, as gold standard for evaluating if a read was mapped correctly. For simulated data, users can either choose to use the built-in simulation pipeline (Mason or DWGSIM) or to import a custom simulation.

##A. Simulated Data
###Simulated by Teaser
In this case, you set the simulation parameters and Teaser takes care of the rest.

###Custom Simulation

##B. Real Data

##Configuring Data Sets
Simulated, custom simulated and real data sets can be created and imported using the [[web interface||Web Browser Interface]]. Alternatively, you can define them in YAML [[configuration files|Configuring Data Sets]].