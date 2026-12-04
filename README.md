# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
## PROCEDURE:

1. Start Autodesk Fusion 360, create a new hybrid design and set the document units to mm.

2. Click **Create Sketch** and choose the **Top View (X-Y Plane)** to begin with the base.

3. Choose **Create → Rectangle → 2-Point Rectangle** and draw a 30 mm × 30 mm rectangle.

<img width="727" height="292" alt="Base sketch" src="https://github.com/user-attachments/assets/dc1cddce-05aa-490e-9f8c-1264552f9216" />

4. Click **Finish Sketch**, go to **Create → Extrude**, set the operation to **New Component** in the dialog box and extrude the profile by 4 mm.

<img width="482" height="377" alt="Screenshot 2026-12-04 192016" src="https://github.com/user-attachments/assets/48c921d4-53e6-4e30-8e14-4d0baf5270e0" />


5. Select the bottom face of this base and click **Create Sketch**.

6. Using **Create → Rectangle → 2-Point Rectangle**, draw four squares of 2 mm side, one at each corner.

7. Click **Finish Sketch**, choose **Create → Extrude**, select the four small squares and extrude them by 2 mm into the base with the operation set to **Cut**. Click OK.

<img width="396" height="375" alt="Corner cuts" src="https://github.com/user-attachments/assets/3ee57539-96f8-4cfa-ba13-3441e79e5f25" />

8. Using the eye icon in the browser (under document settings and sketches), hide the component that was just created.

<img width="378" height="208" alt="Hide component" src="https://github.com/user-attachments/assets/0c757f1e-76fc-439c-8932-006be9649b81" />

9. Click **Front** on the view cube and select **Create Sketch**. Choose **Create → Rectangle → 2-Point Rectangle** and draw a rectangle 30 mm high and 2 mm wide. Click **Finish Sketch**, choose **Create → Extrude**, set the operation to **New Component** and extrude it by 2 mm to obtain a leg of the table.

<img width="303" height="385" alt="Table leg" src="https://github.com/user-attachments/assets/9072d781-c7bd-481a-ad93-cd391bd7983b" />

10. Make the base component visible again. Select the leg component, right-click it and choose **Copy**; then right-click the document settings and choose **Paste**. With the outward arrow on the pasted leg, drag it away to make a copy, and repeat until there are 4 legs in total.

<img width="281" height="395" alt="Four legs" src="https://github.com/user-attachments/assets/e3b73d33-c9ea-4cdf-a65f-f5b266c02382" />

11. Open **Assemble → Joint**. First select the top face of one leg and then the square cut at the bottom of the base, so that the leg is joined under the base. Repeat the same for the other legs.
<img width="562" height="307" alt="Screenshot 2026-12-04 192046" src="https://github.com/user-attachments/assets/90501fa4-11df-41bf-a8ef-759508d48426" />


<img width="330" height="370" alt="Completed assembly" src="https://github.com/user-attachments/assets/011f6e61-91c3-4847-984c-4b76f41d3673" />

## OUTPUT:

<img width="615" height="442" alt="Output view 1" src="https://github.com/user-attachments/assets/02edebcc-4eed-4b12-b8eb-ebcbf2144b3e" />

<img width="926" height="692" alt="Screenshot 2026-12-04 192114" src="https://github.com/user-attachments/assets/297adb25-3d45-4c4d-ba3b-ac3ad8f26595" />

## RESULT:

Thus, the given 3D model is converted into orthographic view.
