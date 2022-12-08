A Driver contains a list of tasks that are to be performed each (sub-)step. This means that if there is an operation that is to be executed every step, it has to be called from the driver in some way or another; for example, it could be an explicit task added to the `TaskCollection` in the driver, or it can be a function call in the `PostFillDerived` task of a particular package. The `driver` class contains a public function `Execute` that is called from `main`. In KHARMA, we currently have two instances of the `driver` class - `HARMDriver` and `ImexDriver` - only one of which is executed based on the driver type provided at runtime. Both of these are derived from Parthenon's `MultiStageDriver` class and the `TaskCollection` defined in these drivers are the set of tasks that are performed each **sub-step** (this follows the predictor-corrector scheme of the HARM algorithm). We now discuss the drivers available in KHARMA:

# HARMDriver

# ImexDriver

Much like the `HARMDriver`, the `ImexDriver` starts off with counting the packages that are loaded and allocates the required number of fluid states each sub-step. There are however two key differences,

* The `ImexDriver` needs the implicit package to be loaded. This is because there are certain flags that the driver needs to know during execution in order to update variables appropriately (implicitly vs explicitly).
* It also needs two additional fluid states - one for the implicit solver, and one for the linesearch operation performed in the solver.