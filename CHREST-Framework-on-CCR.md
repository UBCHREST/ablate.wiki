## Building the Framework on CCR

1. Clone and checkout the desired branch
```bash
git clone —recursive url/to/repo/or/fork
```
2. Load required modules
```bash
module load cmake/3.13.4
module load petsc/v3.14.0
```
3. Create build directory
```bash
mkdir build; cd build;
```
4. Configure and build
```bash
export PKG_CONFIG_PATH=${PETSC_DIR}/lib/pkgconfig
cmake  -B . -S ../framework
make
```