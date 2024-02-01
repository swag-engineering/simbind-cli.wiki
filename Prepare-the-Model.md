
To illustrate the process and show possible issues I will pick 'Climate Control System', part of 'Electrical Vehicle And
Climate Control Systems Example' from Matlab library. You can open it with

```matlab
openExample('simulink_automotive/VehicleElectricalAndClimateControlSystemsExample')
```

![Electrical Vehicle And Climate Control Systems Example. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/VehicleElectricalAndClimateControlSystemsExample.png)

Open 'ClimateControlSystem' block:

![Climate Control System Example. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/ClimateControlSystem.png)

In the first step we need to define _In_ and _Out_ ports of our model, for these lets:

- Substitute all _Scope_ and _Display_ components with _Out_ ports.
- Turn some _Constants_ into _In_ ports.

Here is how model looks like after the changes are applied:

![Climate Control System Example with defined In and Out ports. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/ClimateControlSystemUpdate1.png)

Next let's make a subsystem from the resulting model, select everything, right-click, and choose 'Create Subsystem from
Selection':

![Climate Control System Example Subsystem. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/ClimateControlSystemUpdate2.png)

Now we need to make the model atomic to make sure that all relevant functionality is encapsulated within the model itself and
does not depend on external components. Right-click on your subsystem, select 'Block Parameters (Subsystem)' and
select 'Treat as atomic unit':

![Subsystem Block parameters. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/SubsystemBlockParameters.png)

Save your model and let's try to build the resulting model with:

```bash
$ python -m simbind \
  --slx-path=/path/to/Controller.slx \
  --pkg-name=climate_control \
  --solver=ode5 \
  --step=0.001
```

There is certain chance that you will encounter some issue. Let's iterate over most common ones:

- If version of local Matlab/Simulink lower than the version Model was created with you will gain following error:
  ```
  Model version was created with newer Matlab Release. It should be compatible with 'R2023a'.
  ```
  To address this issue you will need to <a href="https://www.mathworks.com/help/simulink/ug/save-models.html">Export
  Model to Previous Version of Simulink</a>.
- After we saved model with proper version we are going to face another problem:
  ```
  Error in 'SimulinkModel/Controller/System Trigger': The computed sample time (0.000333333) is not an integer multiple of the fixed step size (0.001). The period, pulse width and phase delay parameters of this block need to be integer multiples of the fixed step size.
  ```
  Error caused by _System Trigger_ component, while working perfectly fine in simulation with continues time, it will
  fail
  to be discretized. There are multiple ways on how to solve this problem. If your model is part of much larger system,
  you might want to have dedicated clock signal to synchronise all components. To keep example simple I have just
  changed _Pulse type_ from _Time based_ to _Sample based_ and adjusted other parameters accordingly:

![System Trigger Block parameters. Copyright 2017-2023 The MathWorks, Inc. All rights reserved.](https://github.com/swag-engineering/simbind-cli/blob/master/doc/SystemTriggerBlockParameters.png)

- If at any of above-mentioned steps you have transformed your model
  into <a href="https://www.mathworks.com/help/rtw/referenced-models-1.html">Referenced Model</a> to avoid deleting
  _Scopes_, _Displays_ or similar components, you might encounter following problem:
  ```
  Data type mismatch. 'Input Port 1' of 'SimulinkModel/Heater Control/ExitTempHeater' expects a signal of data type 'int16'. However, it is driven by a signal of data type 'double'.
  ```
  That error happens due to wrong types attached to inner/outer ports by Simulink during encapsulation. You will need
  manually iterate over all mismatched ports and assign proper types or specifying _auto_ types.

If you encounter an unexpected error or feel that some problem requires better error handling, please let us know, by
opening the issue or contacting directly using _contact@swag-engineering.io_, and we would be glad to help!