# Telescope Focuser Assembly

A motorized telescope focuser assembly with a main focuser body, retaining clip, alignment part, and linked `Focuser_Motor_Assembly` sub-assembly.

**Repository description:** Print-ready motorized telescope focuser assembly.

## File layout

Each model folder has two subfolders: `CAD/` for model files and `Preview/` for images and view placeholders. Keep every OBJ beside its matching MTL file inside `CAD/` so material definitions remain available. Use the STL files for slicing and 3D printing.

- `assembly/CAD/` is for the assembled OBJ, MTL, STL, STEP, and Fusion archive (`.f3z` / `.f3d`) files.
- `assembly/Preview/` is for views of the complete assembly.
- Each `parts/<part-name>/CAD/` is for that part's OBJ, MTL, STL, and STEP exports.
- Each `parts/<part-name>/Preview/` is for that part's views.

Suggested preview views are Front, Back, Left, Right, Top, Bottom, and Isometric. The Preview README files reserve the folders until images are added.

## Parts

- `parts/Alignment/`
- `parts/Focuser_Main_Body/`
- `parts/Focuser_Clip/`
- `parts/Focuser_Motor_Assembly/`
  - `assembly/` (`CAD/`, `Preview/`)
  - `parts/Focuser_Motor_Shaft/`
  - `parts/Focuser_Motor_Pinion/`
  - `parts/Focuser_Motor_Cap/`
  - `parts/Focuser_Motor_Case/`
  - `parts/Focuser_Motor_DC_Motor/`
  - `parts/Focuser_Motor_Grub_Screw/`

## Assembly guide

The assembly guide will be added in [`docs/assembly-guide.md`](docs/assembly-guide.md).

## Usage

See [`LICENSE`](LICENSE) for the permission to view, use, and print the unmodified design files.
