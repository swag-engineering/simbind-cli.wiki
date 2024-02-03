To run Simbind in Docker container you can use the standard [Matlab dockerfile](https://github.com/mathworks-ref-arch/matlab-dockerfile), the only challenge is with license. There are mainly two ways to handle it:
- The easiest solution is to use a license server if your organization owns one, as described [here](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/Dockerfile#L71).
- Place the license under _/usr/local/MATLAB/R2023a/licenses/_ during Docker build or use custom entry point to place this file during container launch. It is shortly described [here](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/Dockerfile#L78).


Note that both cases require you to use _network license_! Using _standard license_ file is possible, but it makes setup much more difficult since you will need to manipulate username and MAC address inside the container.