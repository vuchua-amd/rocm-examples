# HIP-Basic Hipify Example

## Description

The hipify example demonstrates the use of HIP utility `hipify-perl` and `hipify-clang` to port CUDA code to HIP. It converts a CUDA `.cu` source code into a portable HIP `.hip` source code that can be compiled using `amdclang++` and executed on any supported GPU (AMD or NVIDIA).

### Application flow

1. The build system (either `cmake` or `Makefile`) first converts the `main.cu` source code into a HIP portable `main.hip` source code. It uses `hipify-perl main.cu > main.hip` command to achieve the conversion.
2. `main.hip` is then compiled using `amdclang++ -x hip --offload-arch=<arch> --hip-link main.hip -o hip_hipify` to generate the executable file. `-x hip` tells the compiler to treat the input as HIP source, `--offload-arch=<arch>` selects the target GPU architecture (`--offload-arch=native` targets the GPUs present on the build machine), and `--hip-link` links against the HIP runtime.
3. The execuatable program launches a simple kernel that computes the square of each element of a vector.

## Key APIs and Concepts

`hipify-perl` is a utility that converts CUDA `.cu` source code into HIP portable code. It parses CUDA files and produces the equivalent HIP portable `.hip` source file.

## Used API surface

### HIP runtime

- `hipGetErrorString`
- `hipGetDeviceProperties`
- `hipMalloc`

## Makefile targets

Both translators provide separate conversion, build, and test targets.
With ROCm installed, use the Perl workflow:

```sh
make hipify-perl  # Convert main.cu to main.hip
make build-perl   # Convert and compile hip_hipify
make test-perl    # Convert, compile, and run the vector-square check
```

The default `make` and `make test` targets are aliases for `make build-perl`
and `make test-perl`. To use the Clang-based translator, install a CUDA
toolkit as well as ROCm and run:

```sh
make hipify-clang  # Convert main.cu to main-clang.hip
make build-clang   # Convert and compile hip_hipify_clang
make test-clang    # Convert, compile, and run the vector-square check
```

Set `CUDA_INSTALL_DIR=/path/to/cuda` if the CUDA toolkit is not installed at
`/usr/local/cuda`. `ROCM_PATH` selects the ROCm installation;
`HIPIFY_CLANG` can override the translator executable, and
`HIPIFY_CLANG_FLAGS` can supply extra translator options (for example,
`--print-stats`). The Clang targets use the same compiler and build flags as
the default targets. Both workflows can be built together, and `make clean`
removes their generated sources and executables.
