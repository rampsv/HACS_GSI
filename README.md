# HACS

HACS computes free-molecular aerodynamic loads and surface heating on spacecraft in very low Earth orbit (VLEO) and low Earth orbit (LEO). This repository distributes two precompiled executables and their run instructions. **Prepro** converts a triangulated spacecraft fluent mesh (*.msh) to HACS (3d_hacs.surf) and SPARTA (3d_sparta.surf) format. **GSI** runs the gas–surface interaction calculation for the specified geometry, freestream, attitude, and wall conditions.

HACS supports an analytical gas-kinetic (GK) solver and a test-particle Monte Carlo (MC) solver. The GK solver can use conventional bulk-flow visibility or thermally averaged molecular visibility (TAMV). The MC solver traces the first surface impact of sampled molecules. Both formulations use Maxwell or Cercignani–Lampis–Lord (CLL) scattering. Use HACS where the free-molecular assumption is appropriate for the local mean free path and the spacecraft length scale.

## Get the executables

Download the archive for your platform from the repository’s **Releases** page and extract it. Check the release notes for the supported operating system, CPU architecture, and any runtime libraries. The Linux commands below use the names `prepro` and `GSI` in a local `bin/` directory. Use the exact names and capitalization in your archive.

## Run a case

### 1. Create a working directory

From the directory containing `bin/`, run the following in Bash. Each case has its own input and output directories.

```bash
HACS_BIN_DIR="$(cd bin && pwd)"
chmod +x "$HACS_BIN_DIR/prepro" "$HACS_BIN_DIR/GSI"
mkdir -p first_case/input first_case/output/raw first_case/output/tec
cd first_case
```

### 2. Prepare the surface mesh with Prepro

Export a triangulated surface mesh in a format supported by the release. Check the mesh scale, outward triangle normals, and surface-zone assignments before conversion. Run Prepro from the case working directory using the mesh filename and invocation specified in the release notes. For a build that reads its input from the working directory, the launch command is:

```bash
"$HACS_BIN_DIR/prepro"
```

Place the converted HACS surface file at `input/3d_hacs.surf` and its matching boundary file at `input/bnd.dat`. Verify that the surface-zone IDs and count match the boundary entries. If you already have a prepared HACS case, use its existing pair of files and proceed to the case settings.

### 3. Set the GSI inputs

Place the required files under `input/` and use the headers, column order, and units for the selected executable. Start with one altitude and one attitude to check the geometry and settings before running a sweep.

| Input | What to provide or check |
| --- | --- |
| `3d_hacs.surf` | HACS-format triangular surface mesh and zone connectivity. |
| `bnd.dat` | Boundary entries matching the mesh zones. Check any zone-specific wall temperature and accommodation settings. |
| `input.dat` | Case settings such as solver selection, scattering model, wall defaults, and aerodynamic reference quantities. |
| `species.dat` | Species definitions in the order expected by the freestream inputs. |
| Freestream and attitude files | For an altitude/attitude sweep, provide the atmosphere in `altitude.dat` and the body-frame velocity components and pitch, yaw, and roll in the attitude file. Use the attitude filename specified for the release. |

Set the freestream temperature, species number densities, and the velocity components for the selected condition. Check that the velocity vector and angles describe the same attitude under the HACS body-axis convention. For moments and coefficients, record the moment reference point, reference area, and reference length.

### 4. Run GSI

From the case directory containing `input/`, run:

```bash
set -o pipefail
"$HACS_BIN_DIR/GSI" 2>&1 | tee gsi.log
```

Check `gsi.log` for the surface count, solver settings, and any input errors. If the executable reports a missing file, check that you launched it from the case directory and that the names under `input/` match the release.

### 5. Read the results

Look first for the integrated force/load file under `output/`. HACS sweep runs commonly write a force file matching `*force*.plt`. Read the header to identify the columns and the row for your altitude and attitude. Surface and raw files, when enabled, are written under `output/tec/` and `output/raw/`.

| Output | What it tells you |
| --- | --- |
| Integrated forces and moments | Body-axis force and moment components, drag, lift, side force, and the corresponding coefficients where reported. Check the axis and moment-reference conventions before comparing cases. |
| Heating | Integrated heat-transfer rate in W and surface heat flux in W/m². Use the header or release notes to identify the convention for any reported area-averaged value. |
| Surface fields | Elementwise pressure, shear, and heat flux for checking how loads and heating vary over the geometry. |
| Incident, reflected, and net terms | Use the net or total columns for the overall load. The separate contributions show how incoming and scattered molecules contribute. |

For a first run, check that the output contains the requested altitude and attitude and that the load and heating values are finite. When comparing GK and MC, keep the geometry, freestream, wall model, and reference quantities identical. Record the MC sample count and seed when the release exposes those controls.

## Report an issue or cite HACS

When opening a GitHub issue, include the release tag, operating system and CPU architecture, executable name, command, relevant log lines, and a shareable case that reproduces the issue if available.

When reporting results obtained with HACS, cite the release tag you used and the associated HACS paper or DOI listed in the release notes when available.

1. Vignesh Ram Petha Sethuraman, Yosheph Yang, Hojun You, Jae Gang Kim, "An improved analytical method for rarefied aerothermodynamics on a complex geometry in free-molecular flows", Aerospace Science and Technology, Volume 155, Part 2, 2024, 109644, ISSN 1270-9638, https://doi.org/10.1016/j.ast.2024.109644.
2. Vignesh Ram Petha Sethuraman and Kexin Wu and Ajith Kumar S, "Rarefied Aerodynamics of Complex Satellites: A Unified Gas-Kinetic and Monte Carlo Framework", arXiv, physics.flu-dyn, 2611.41043, https://arxiv.org/abs/2611.41043. 
