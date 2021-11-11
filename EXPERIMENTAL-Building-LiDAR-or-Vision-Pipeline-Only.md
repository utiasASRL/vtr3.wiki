## Disable the Vision Pipeline

The following disables the vision pipeline and avoids building any of its dependencies.

- Skip `Install OpenCV` section in the [Installation Guide](Installation-Guide)
- Remove the `VTR_ENABLE_CAMERA` flag by commenting out the line in [vtr_include.cmake](https://github.com/utiasASRL/vtr3/blob/bdcad784ffe26fabfa737d0e195bcb3bacb930c3/main/src/vtr_common/vtr_include.cmake#L48)
- Remove the `VTR_ENABLE_GPUSURF` flag by commenting out lines in [vtr_include.cmake](https://github.com/utiasASRL/vtr3/blob/bdcad784ffe26fabfa737d0e195bcb3bacb930c3/main/src/vtr_common/vtr_include.cmake#L54-L56)
- Remove the `vtr_vision` dependency from `vtr_navigation` [CMakeLists.txt](https://github.com/utiasASRL/vtr3/blob/bdcad784ffe26fabfa737d0e195bcb3bacb930c3/main/src/vtr_navigation/CMakeLists.txt#L26) and [package.xml](https://github.com/utiasASRL/vtr3/blob/bdcad784ffe26fabfa737d0e195bcb3bacb930c3/main/src/vtr_navigation/package.xml#L27)
