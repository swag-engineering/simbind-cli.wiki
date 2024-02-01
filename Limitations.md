
Like any tool, Simbind comes with its own set of limitations, some are due to the prioritization of features and may
be addressed in future updates, others are inherent to the external tools we integrate with.

- The output Python package is currently compatible with Linux x86-64 only. However, we're open to extending support to
  Linux ARM and Windows x86-64 if there's sufficient interest!

- Due to the nature of binding technology you can instantiate _Model_ class only once within a single process, all consequent
  instances will have the same state(time, input, and output props) as the first instance. If you need to instantiate
  multiple objects we recommend doing it in separate processes.

- If your model is part of a larger simulation, ensure the _.slx_ file is self-sufficient. In Matlab/Simulink
  terms,
  this means the model should be an 'atomic subsystem', functioning independently without relying on external
  components. You can refer to <a href="https://www.mathworks.com/help/simulink/ug/creating-subsystems.html">this article</a>.

- Simulink model must have data type consistency, ensuring no mismatch between the ports and signals.

- Incorporating real-time clock or time-dependent components demands precise alignment with the selected time step size,
  and therefore, we recommend caution in their use.
