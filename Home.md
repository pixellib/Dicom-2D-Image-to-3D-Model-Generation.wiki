📊 Example Outputs

The following images illustrate the end-to-end flow from raw DICOM slices to a printable 3D model:

🖼️ 1. DICOM Slice (Input)

A single slice from the original 2D DICOM series (~30,000 images).
This is the raw scan data that forms the basis of the 3D reconstruction.

Break Booster Sample dicom slice:

<img width="1936" height="1936" alt="sk" src="https://github.com/user-attachments/assets/f8a5c34b-9bdd-4099-95c3-d8628d826feb" />


[sk.tiff](https://github.com/user-attachments/files/21903947/sk.tiff)

🎯 2. Segmentation (Region of Interest)

Using thresholding / Otsu method, the region of interest (e.g., car body structure, engine part, or anatomical region in medical scans) is isolated.

🧩 3. 3D Mesh Reconstruction

The segmented volume is converted into a watertight surface mesh using the Marching Cubes algorithm.
This mesh is the basis for STL, STEP, and IGES export.

📐 4. Geometry Metrics

From the generated 3D model, the system computes:

Surface Area (mm²)

Volume (mm³)

Principal Length / Width / Height (mm)

Equivalent Diameter (mm)

Bounding Box

📄 Example metrics.json output:

{
  "surface_area_mm2": 15234.6,
  "volume_mm3": 820345.9,
  "principal_length_mm": 120.5,
  "principal_width_mm": 78.3,
  "principal_height_mm": 45.7,
  "equivalent_sphere_diameter_mm": 112.6,
  "faces": 42000,
  "vertices": 21000
}

🖨️ 5. STL for 3D Printing

The mesh is exported as STL and loaded into a slicer (e.g., Cura/PrusaSlicer) for 3D printing.
Optional exports to STEP / IGES provide CAD interoperability.![alt](url)

Sample Output STL Screenshot:

<img width="1920" height="1080" alt="Screenshot from 2019-05-30 17-01-31" src="https://github.com/user-attachments/assets/9b3d8fb7-3e42-4424-9562-e26fffabf27b" />
<img width="1920" height="1080" alt="Screenshot from 2019-05-30 17-01-13" src="https://github.com/user-attachments/assets/ad638ae7-1590-4fbf-9e8a-210896a80f81" />
<img width="1920" height="1080" alt="Screenshot from 2019-05-30 17-01-47" src="https://github.com/user-attachments/assets/1055e824-571a-4b5c-b0b3-d2159301d89c" />
<img width="1920" height="1080" alt="Screenshot from 2019-05-30 17-01-39" src="https://github.com/user-attachments/assets/12a80619-1a8b-4404-bc8b-ccf5ca72c0fe" />
<img width="1920" height="1080" alt="Screenshot from 2019-05-30 17-01-43" src="https://github.com/user-attachments/assets/c17b9cf6-7355-4e58-87b0-d20d001e5a72" />



Samples Images:
[LEFT to RIGHT_CENTER_Y_.tif](https://github.com/user-attachments/files/21904157/LEFT.to.RIGHT_CENTER_Y_.tif)
