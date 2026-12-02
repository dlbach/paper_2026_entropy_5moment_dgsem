
The results were obtained using Julia v1.11.7 and [this version of Trixi.jl](https://github.com/dlbach/Trixi.jl/tree/061ff462c8f21a1f223787c4a4b451f6bb6d01a3). When this reproducibility repository was last updated, the implementation was not merged into the main [Trixi.jl](https://github.com/trixi-framework/Trixi.jl/) repository.

## Instructions

To run the examples, follow the instructions:

* Clone the reproducibility repository and move to the cloned directory:
   ```bash
  git clone git@github.com:dlbach/paper_2026_entropy_5moment_dgsem.git
  cd paper_2026_entropy_5moment_dgsem
  ```
* Clone our fork of Trixi.jl, move to the Trixi.jl folder, and change to the branch with which the examples were computed:
  ```bash
  git clone git@github.com:dlbach/Trixi.jl.git
  cd Trixi.jl
  git checkout 061ff462c8f21a1f223787c4a4b451f6bb6d01a3
  ```
* Move to the run directory and install all the dependencies of Trixi.jl:
  ```bash
  cd ../run
  julia +1.11.7 --project=. -e 'using Pkg; Pkg.develop(PackageSpec(path="../Trixi.jl"))'
  julia +1.11.7 --project=. -e "using Pkg; Pkg.instantiate()"
  ```
* To run the convergence test, use:
  ```bash
  julia +1.11.7 --project=. --threads=auto -e 'using Trixi; convergence_test(joinpath("..", "tests", "elixir_glm_multifluid_5moment_entropy_pseudo3d_convergence.jl"), 7)'
  ```

* To run the energy conservation test once, use:
  ```bash
  julia +1.11.7 --project=. --threads=auto -e 'using Trixi; trixi_include(joinpath("..", "tests", "elixir_glm_multifluid_5moment_entropy_pseudo3d_ec.jl"))'
  ```
  The semi-discrete energy time derivatives will be found in out/analysis.dat.
  Since the initial data is random every time, it is not possible to reproduce the exact data in the paper, but it should all be zero within machine precision rounding errors.

* To run the Orszag-Tang example, run:
  ```bash
  julia +1.11.7 --project=. --threads=auto -e 'using Trixi; trixi_include(joinpath("..", "tests", "elixir_glm_multifluid_5moment_entropy_pseudo3d_orszag_tang.jl"))'
  ```

* To convert the data into vtu files to view in ParaView, run:
  ```bash
  julia +1.11.7 --project=. --threads=auto -e 'using Trixi2Vtk; trixi2vtk("out/solution_0*.h5", output_directory = "out")'
  ```
