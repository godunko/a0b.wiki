# Project Architecture and Conventions

## Base MPU Support Crates 

Base MPU support crates are named after MPU chip name with necessary granularity for given chip series. An example is `a0b_stm32h723`.

Base MPU support crate provides register descriptions (for example, generated from the SVD files) and low level utilities only. Dependency other than from CPU support crate is prohibited.

Packages generated from the SVD files should be placed as children packages of the `A0B.SVD` package. It is recommended to include SVD file into the repository.

Crate should provide `A0B.<chip>` package as root package for other packages.