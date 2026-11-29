# G+1 + Roof Deck RCC Residential Villa: BIM, Seismic Analysis & BOQ

End-to-end architectural drafting, 3D BIM modeling, dual-software seismic structural analysis, and quantity surveying for an **11.00 m × 12.00 m (263.8 m² / 2,840 sq.ft BUA) 16-column Special Moment Resisting Frame (SMRF)** residential villa.

---

## Key Specifications & Design Standards

* **Structural System:** G+1 + Roof Deck 16-column SMRF (`M25` Concrete, `Fe 500` HYSD TMT Steel)
* **Reference Codes:**
  * **IS 456:2000** — Plain and Reinforced Concrete Design
  * **IS 1893:2016 (Part 1)** — Earthquake Resistant Design (**Seismic Zone III**, $Z = 0.16$, $I = 1.2$, $R = 5.0$, Type II Medium Soil)
  * **IS 875:2015 (Parts 1–3)** — Dead & Imposed Loads
  * **IS 13920:2016** — Ductile Detailing of Reinforced Concrete Structures
  * **IS 1200 / CPWD DSR** — Detailed Bar Bending Schedule (BBS) & Bill of Quantities (BOQ)

---

## Repository Structure & Deliverables

| Folder | Software / Scope | Contents |
| :--- | :--- | :--- |
| [`calculations/`](calculations/) | Structural Design & Quantity Surveying | [`RCC_STRUCTURAL_CALCULATIONS_REPORT.pdf`](calculations/RCC_STRUCTURAL_CALCULATIONS_REPORT.pdf), [`RCC_STRUCTURAL_ECONOMICS_AND_BOQ.pdf`](calculations/RCC_STRUCTURAL_ECONOMICS_AND_BOQ.pdf) (**96.0 m³** M25 concrete, **11.25 t** Fe 500 steel, **117.19 kg/m³** index), [`Calculations.pdf`](calculations/Calculations.pdf) |
| [`cad/`](cad/) | AutoCAD 2D Plans & 3D Geometry | [`RCC_BUILDING_PLANS_2D.dxf`](cad/RCC_BUILDING_PLANS_2D.dxf), [`RCC_BUILDING_3D_MODEL.dxf`](cad/RCC_BUILDING_3D_MODEL.dxf), [`RCC_BUILDING_3D_SOLID_EXTERIOR.dxf`](cad/RCC_BUILDING_3D_SOLID_EXTERIOR.dxf) |
| [`staad_pro/`](staad_pro/) | STAAD.Pro Seismic Frame Model | [`RCC_VILLA_G1_STAAD_MODEL.std`](staad_pro/RCC_VILLA_G1_STAAD_MODEL.std) (`EQX`/`EQZ` + 7 IS 1893:2016 load combinations) |
| [`etabs/`](etabs/) | ETABS v22.5.0 Analysis & Report | [`RCC_Project_ETABS_Report.pdf`](etabs/RCC_Project_ETABS_Report.pdf), [`RCC_Project_ETABS.EDB`](etabs/RCC_Project_ETABS.EDB) |
| [`renders/`](renders/) | Autodesk Revit 3D BIM Views | [`Front_View.jpg`](renders/Front_View.jpg), [`isometric_view.jpg`](renders/isometric_view.jpg), [`section_view.jpg`](renders/section_view.jpg) |
| [`presentation/`](presentation/) | Project Summary Deck | [`RCC_Villa_Project_Presentation.pptx`](presentation/RCC_Villa_Project_Presentation.pptx) |

---

## 3D BIM Render Previews (Autodesk Revit)

| Front Elevation | Isometric View | Section View |
| :---: | :---: | :---: |
| ![Front View](renders/Front_View.jpg) | ![Isometric View](renders/isometric_view.jpg) | ![Section View](renders/section_view.jpg) |
