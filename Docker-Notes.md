To run Simbind in a Docker container, use the standard [Matlab dockerfile](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/Dockerfile). Note, that setup will work only with the latest _mathworks/matlab-deps:r2023b_ image, since it is based on Ubuntu 22.04 with Python 3.10, suitable for Simbind, _mathworks/matlab-deps:r2023a_ uses Ubuntu 20.04 with Python 3.8, which is incompatible with Simbind.

Additional steps to set up the Docker container:
- install _python3_, _python3-pip_ _build-essential_ _cmake_ _swig_ packages with [apt](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/Dockerfile#L37)
- include _MATLAB_ _Simulink_ _MATLAB_Coder_ _Simulink_Coder_ into [MATLAB_PRODUCT_LIST](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/Dockerfile#L18C5-L18C24)
- install Simbind:
  ```dockerfile
  RUN python -m pip install --upgrade pip
  RUN python -m pip install simbind
  ```
Ensure Simbind is installed after Matlab to prevent installation issues with [matlabengine](https://pypi.org/project/matlabengine/).