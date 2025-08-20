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

2. Sample Inputs:
20k dicom images & 3D view while using Pydicom with Mesh:
Input 1:


<img width="1463" height="863" alt="Screenshot from 2019-05-28 18-51-14" src="https://github.com/user-attachments/assets/743bd8d8-e2da-4a5a-a87b-d22414bf9140" />
<img width="1455" height="866" alt="Screenshot from 2019-05-28 18-50-29" src="https://github.com/user-attachments/assets/7aa53b64-6636-4ec4-a750-d0ee05a575b0" />

Fused Voxels:

<img width="1397" height="900" alt="Screenshot from 2019-05-28 18-49-03" src="https://github.com/user-attachments/assets/d7c328f3-0fba-47b9-9098-1aa89b60b2c1" />


Samples Images:
[LEFT to RIGHT_CENTER_Y_.tif](https://github.com/user-attachments/files/21904157/LEFT.to.RIGHT_CENTER_Y_.tif)


Segmented Voxel with noise :

<img width="1384" height="886" alt="Screenshot from 2019-05-28 18-48-47" src="https://github.com/user-attachments/assets/f9697907-4cab-45ad-b079-7a0ad8d349b9" />
<img width="1400" height="888" alt="Screenshot from 2019-05-28 18-48-52" src="https://github.com/user-attachments/assets/d8b9f181-1e7a-4695-aaa8-66618e913cf0" />
