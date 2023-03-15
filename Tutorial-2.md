# 3D Import Tutorial

### **Tutorial - Complex Figures**
  
![Imp076](https://user-images.githubusercontent.com/84795093/225184421-903e2ee5-8118-4a49-8be9-8eb835d38480.gif)


## Step 1 - Create Primitives figures

Open **3DSMAX** to create **Primitives Objects** like on the next scheme:

**Ellipse:** Select in **Menu -\> Create -\> Standard Primitives -\> Sphere.**

(Radius: 12, Segments: 32, Move: \[-18,-8,0\], Rotate: \[0,105,0\], Scale: \[210,125,100\])

**Torus:** Select in **Menu -\> Create -\> Standard Primitives -\> Torus.**

(Radius 1: 14, Radius 2: 5, Segments: 24, Sides 12, Move: \[24,-24,0\], Rotate: \[-5,-28,2\], Scale: \[100,100,100\])

**Teapot:** Select in **Menu -\> Create -\> Standard Primitives -\> Teapot.**

(Radius: 16, Segments: 4, Move: \[18,16,0\], Rotate: \[0,0,0\], Scale: \[100,100,100\])

**Tube:** Select in **Menu -\> Create -\> Standard Primitives -\> Tube.**

(Radius 1: 9, Radius 2: 7, Height:32.5 Segments: \[5,1,18\], Move: \[42,40,0\], Rotate: \[0,0,0\], Scale: \[100,100,100\])

**Helix:** Select in **Menu -\> Create -\> Shapes -\> Helix.**

(Radius 1: 11, Radius 2: 3, Height: 40, <Turns:5.3>, Enabple in Viewport, Radial Thickness: 2.21,

Move: \[-22,21.5,0\], Rotate: \[0,0,0\], Scale: \[100,100,100\])

You should get primitive objects like ones shown on the screenshot:

![Imp001](https://user-images.githubusercontent.com/84795093/225184483-7fc87512-0d10-419e-a879-777530bf975e.gif)

Now Export the current file to \*.3ds. Select **Menu -\> File-\> Export...**

![Imp002](https://user-images.githubusercontent.com/84795093/225184496-49de4eb1-38fe-4988-b862-82fefc601395.gif)

Save this file as **ImportsObjects.3ds**

![Imp003](https://user-images.githubusercontent.com/84795093/225184503-192582e1-b4c2-4755-9127-f81754607dc2.gif)

Now open W3DEditor v2.2 and select **Menu -\> File -\> Import 3ds...**

![Imp004](https://user-images.githubusercontent.com/84795093/225184524-57b6989b-29c7-42ba-8ae5-9f92d4157cc1.gif)

In the first time, do not change defaults values, and open the file. Press **Open.**

![Imp005](https://user-images.githubusercontent.com/84795093/225184542-82830234-74e7-454f-b17c-f7b7e515d33d.gif)

Select **ImportObjects.3ds** in the folder where it was saved.

![Imp006](https://user-images.githubusercontent.com/84795093/225184556-5f16ca5c-ddb7-44c3-8405-edb8f6950426.gif)

The first result of the Objects imported has a very bad quality. As you can see Poxels have not the shape of Primitive objects, but that is not a problem.

In next steps we will solve it.

![Imp007](https://user-images.githubusercontent.com/84795093/225184570-fe3e759a-90b5-4c37-a77f-bd8bb08c2c29.gif)

## Step 2 - Ellips

For clear your workplace, press in **W3DEditor v2.2 Menu -\> File -\> New Map...**

![Imp008](https://user-images.githubusercontent.com/84795093/225184592-18177e03-dc85-4580-b9d3-52a7d0b16790.gif)

Change **Options** for **Apoxelation** process. Check**Top Smooth** and **Side Smooth**,

change **Quality Layers Smooth** to **0.001**. And **Open** file.

![Imp009](https://user-images.githubusercontent.com/84795093/225184611-263906e9-f5e1-45c6-9582-97a9361a032b.gif)

Now a more nice result is obtain, but not for all primitives. Only **Ellipse** it perfect.

In next steps we will improve the rest of the Objects.

![Imp010](https://user-images.githubusercontent.com/84795093/225184623-71d828a4-3cac-4fa6-9493-e7e3ea8ff1eb.gif)

## Step 3 - Torus

As you can see, **Torus** in poxel shape has not a hole in middle, therefore we should divide the object into parts.

![Imp012](https://user-images.githubusercontent.com/84795093/225188974-c6cebf02-1003-490d-8bc8-f7541bbe9f7b.gif)

In order to do so, go to **3DSMAX**, select **Torus** and **Convert** to **Editable Mesh**, in **Modify Panel.**

![Imp013](https://user-images.githubusercontent.com/84795093/225188995-068559a6-f50d-44b9-af6f-3957f7043a1b.gif)

For making a division, use polygon method.

![Imp014](https://user-images.githubusercontent.com/84795093/225189006-a3be4834-634d-4fc7-b0b7-05b9a4a8bd18.gif)

To be able to select an object, choose a way to **Circular Selection Region**.

![Imp015](https://user-images.githubusercontent.com/84795093/225189014-65c55e19-6138-43e7-a299-f96aeefe23e6.gif)

We must divide **torus** into 3 parts. Go to **Top View** and select polygons as it's shown on the screenshot:

![Imp016](https://user-images.githubusercontent.com/84795093/225189031-46ff7d67-2592-4c2a-96c2-1a365af97f55.gif)

Disconnecting the selected part, click the **Edit Geometry -\> Detach**

![Imp017](https://user-images.githubusercontent.com/84795093/225189046-141e0d89-645e-43c0-b95a-a3eabf758fd0.gif)

Named the object as **Torus_p1** and press **OK.**

![Imp018](https://user-images.githubusercontent.com/84795093/225189065-5e3eee7c-835e-4358-9f63-3bbfa6b483ba.gif)

The next part requeires selecting a similar method.

![Imp019](https://user-images.githubusercontent.com/84795093/225189072-2873f9d6-56de-470a-94b7-8f52d7302b44.gif)

Try to separate identical fragments.

![Imp020](https://user-images.githubusercontent.com/84795093/225189080-86bcd5ac-b13f-4669-9206-5cf7170850f5.gif)

Name the second part as **Torus_p2** and press **OK.**

![Imp021](https://user-images.githubusercontent.com/84795093/225189099-9095edaf-d08b-4c9a-ae47-646c9c97f5f0.gif)

Select all 3 parts of **Torus** to export them to .3ds.

![Imp022](https://user-images.githubusercontent.com/84795093/225189117-e2332b09-a26e-46b1-9387-d5abbf79f77b.gif)

**3DSMAX -\> Menu -\> File -\> Export Selected...**

![Imp023](https://user-images.githubusercontent.com/84795093/225189149-8e97e5b4-d88a-47f1-8e8b-55ac69789512.gif)

Save as **Torus.3ds.** Then, go to **W3DEditor -\>Menu -\> File -\> Import 3ds...**

Select **Torus.3ds** and watch the results:

![Imp024](https://user-images.githubusercontent.com/84795093/225189164-6fc05f05-1496-40e6-ba16-69d3d676e9d2.gif)

As you can see, now the **Torus** is more similar to the original one.

![Imp025](https://user-images.githubusercontent.com/84795093/225189182-2047f92b-7e65-40e0-aee8-cf579642cf9d.gif)

## Step 4 - Tube

**Tube** shape has to be corrected too. It needs to do divided into 3 parts.

![Imp027](https://user-images.githubusercontent.com/84795093/225190278-023eb945-73a8-4890-9b15-4d41ed79e788.gif)

In 3DSMAX select **Tube**, Convert to **Editable Mesh** and Detach to identical parts.

![Imp029](https://user-images.githubusercontent.com/84795093/225190295-3e28c158-3b4f-42a9-9517-6fe40e3aad4b.gif)

Select all 3 parts of the **Tube** to Exports them to .3ds. **3DSMAX -\> Menu -\> File -\> Export Selected...**

![Imp030](https://user-images.githubusercontent.com/84795093/225190305-8b34d8a7-b108-4513-a219-50b44497825d.gif)

Save as **Tube.3ds**. Then go to **W3DEditor -\> Menu -\> File -\> Import 3ds...**

Select **Tube.3ds** and watch on result.

![Imp031](https://user-images.githubusercontent.com/84795093/225190327-40f7902e-49f1-4a35-b0d7-c97b255da698.gif)

The results are not so good. It needs extra corection.

![Imp032](https://user-images.githubusercontent.com/84795093/225190350-ec34b683-2238-4d16-95f9-6420cf6e3bc1.gif)

If **Apoxelation** works badly, you should change the size of the Original Object.

After **Apoxelation**, it will come back to its previous size.

In **3DSMAX** use **Select and Uniform Size**, select all 3 parts of the **Tube**,

Then keep **Ctrl** pressed and change Y size in **Front View**.

Reduces the size ot the object to about the size shown in the screenshot:

![Imp033](https://user-images.githubusercontent.com/84795093/225190459-a520cec8-372d-4d3e-95da-5146888ca1a8.gif)

In the current opened window write name of the Copy: **Tube_Short**.

![Imp034](https://user-images.githubusercontent.com/84795093/225190476-e8624c70-74a3-4e72-a6b8-4693baeb433d.gif)

Select New and old tube parts and Export them to .3ds.

**3DSMAX -\> Menu -\> File -\> Export Selected...**

Save as **Tube2.3ds**.

In **W3DEditor** in **3DS Import Form** change options:

Off **Top Smooth**, Off **Side Smooth**. Press **Open...**

![Imp035](https://user-images.githubusercontent.com/84795093/225190488-1c9b2d78-eca5-4f95-9ffa-421b434c790d.gif)

You should get some strange poxels, but it's alright.

![Imp036](https://user-images.githubusercontent.com/84795093/225190499-cf66dcc3-cf75-45e6-82af-7d18cf91e382.gif)

In order to delete the incorrect parts go to **Map Tree Panel**, hold **Ctrl** and **Select** Tube01, Tube_p1, Tube_p2.

Then in context menu press **Delete Poxels**.

![Imp037](https://user-images.githubusercontent.com/84795093/225190509-597d258f-9a71-461d-82ea-c799accce3f1.gif)

To get the previous shape of the Tube, you need to change the size of the poxels.

Select a part of the Tube and resize it.

![Imp038](https://user-images.githubusercontent.com/84795093/225190519-c108b246-ddcb-4d89-9824-e73129307e7a.gif)

The new Size must be about **17** on Z Axis.

![Imp039](https://user-images.githubusercontent.com/84795093/225190535-755fc747-2896-4ba0-8392-c02a936fb3e4.gif)

If all steps were correctly done, you should obtain a result like this.

This not a perfect Tube, but it's the most similar to the original you can make.

![Imp040](https://user-images.githubusercontent.com/84795093/225190547-c2a64a49-62e3-4fb2-9903-74a1630eefeb.gif)

## Step 5 - Helix

As you can see, the Helix has a strange shape after Apoxelation.

![Imp042](https://user-images.githubusercontent.com/84795093/225375377-1d22fc8c-c18d-4bc1-aa3d-1ea9b1ffee4d.gif)

In 3DSMAX select Helix, Convert to **Editable Mesh** and Detach to identical parts.

![Imp043](https://user-images.githubusercontent.com/84795093/225375422-2b6ae943-01da-495b-9833-69d02bab1b39.gif)

The best way to do it is by Detaching it to 3 parts from **Top View**.
Select each part and detach it.

![Imp045](https://user-images.githubusercontent.com/84795093/225375447-b89ab52c-ef05-40aa-a149-349a351fbe24.gif)

Select all parts of the helix, then go to **3DSMAX -\> Menu -\> File -\> Export Selected...**

Save it as **Helix.3ds**.

![Imp046](https://user-images.githubusercontent.com/84795093/225375475-97f1cfd1-6f01-4556-8af7-d87637244e4e.gif)

In **W3DEditor** in **3DS Import Form,** change options:

Off **Top Smooth**, On **Side Smooth**. Press **Open...**

![Imp047](https://user-images.githubusercontent.com/84795093/225375510-5f09d919-a336-4460-9707-95fde195c782.gif)

Open **Helix.3ds** to import.

![Imp048](https://user-images.githubusercontent.com/84795093/225375547-4206082d-4316-4697-b80a-742c79eee6dd.gif)

A nicer result should be obtained. Uncheck **Menu -\> View -\> Show 3D Model** to hide Mesh.

![Imp050](https://user-images.githubusercontent.com/84795093/225375558-578224c8-27d2-43ad-a0e6-dd76f792dc9a.gif)

## Step 6 - Teapot

A Teapot it a complex model, that's why it should be divided into simple objects.

![Imp052](https://user-images.githubusercontent.com/84795093/225376851-7b38a3c9-69c0-4a85-aadf-7d4e04311d99.gif)

Go to **3DSMAX**, select **Teapot** and **Convert** to **Editable Mesh**, in **Modify Panel.**

For the division, you have to use **Element** method.

![Imp053](https://user-images.githubusercontent.com/84795093/225376878-a4e29226-8578-4f5c-ae72-08269c33d914.gif)

Select the center of the teapot, as shown in screenshot, and Press **Detach**

![Imp054](https://user-images.githubusercontent.com/84795093/225376901-3450914e-61aa-47e3-9117-be9a3cf35bcd.gif)

Save part as **Teapot_01**.

![Imp055](https://user-images.githubusercontent.com/84795093/225376931-43c5256e-efde-4a5f-93af-5c0f437d42cd.gif)

Change select to **Polygon** mode.

And selects the lower part of the handle **Teapot** . Detach that part.

![Imp056](https://user-images.githubusercontent.com/84795093/225376951-9976b58f-ad0d-49b2-b94c-9fbab40ffdc8.gif)

Again change select to **Element** Mode. And select the lid **Teapot**.

Press Detach and named as **Teapot_Top**. Also check **Detach As Clone** and press **OK**.

![Imp057](https://user-images.githubusercontent.com/84795093/225376983-0b72eaba-fb92-4b4c-a70a-99408ee29358.gif)

Select **Teapot_Top** and use **Select and Uniform Size** change size.

This must be done to obrtain the desired shape of future caps, so we need to enlarge it on the Y axis.

![Imp058](https://user-images.githubusercontent.com/84795093/225377025-c3935738-caed-49bb-bc6d-6c61c72d298b.gif)

The next part to change is the **Center** of the **Teapot**, also change its size on the Y axis, don't forget to hold **Ctrl** to make a copy of this part.

Save the copy as **Teapot_cen**.

![Imp059](https://user-images.githubusercontent.com/84795093/225377057-b5357305-b745-468b-8ed5-49c93dfb95fc.gif)

When all parts are made, select them and export.

![Imp060](https://user-images.githubusercontent.com/84795093/225377085-5f2a82be-5a97-4183-8ce4-c64f648f85e9.gif)

Save as **Teapot.3ds** from **3DSMAX -\> Menu -\> File -\> Export Selected...**

![Imp061](https://user-images.githubusercontent.com/84795093/225377114-e4098277-231f-4e8c-b563-87dd6ebdd9dd.gif)

Then go to **W3DEditor -\> Menu -\> File -\> Import 3ds...** And open **Teapot.3ds**

In order to get a better view, select **Teapot_cen** in the **Map Treee** and press **Edit Mode Panel -\> Hide Parent**

Changing the size of Y in such a way as to align it with the grid 3D model.

![Imp064](https://user-images.githubusercontent.com/84795093/225377144-d08c340b-0054-40bb-a356-b4d62d7c17fd.gif)

Its size should be about **15x6x15**

![Imp063](https://user-images.githubusercontent.com/84795093/225377157-1de0d126-74d8-4102-aab3-fac2bc6733e4.gif)

Next part for change is **Teapot_Top**.

Change size to obtain the desired shape. It should be about **10x1x10**

![Imp066](https://user-images.githubusercontent.com/84795093/225377182-923c101e-02a2-4105-9275-a6691e7f045f.gif)

Remove unnecessary parts (old center and old caps)

Clear the view of the mesh press **Menu -\> View -\> Show 3D Model**

![Imp067](https://user-images.githubusercontent.com/84795093/225377213-8e4de35c-5216-47b0-8b24-fbda84ed1af9.gif)

Turn off **Hide Patent** and then watch your full **Teapot**.

![Imp068](https://user-images.githubusercontent.com/84795093/225377243-d4bf1f41-c301-47cd-bafa-c1ce6d6fbd2e.gif)

## Step 7 - Coloring

In order to have a good view and learn about Color mode, you need to paint your objects.

![Imp070](https://user-images.githubusercontent.com/84795093/225378830-2fde7386-40bb-4a64-ad81-773ec074fe4f.gif)

The best way to paint many pieces of one figure in a single color is by applying the **Replacer**.

Beforehand, it is necessary to paint a piece in the desired color, and then you have to copy the ID of the poxel.

![Imp071](https://user-images.githubusercontent.com/84795093/225378875-79c13b80-20d4-463e-bb73-ff4958a5463f.gif)

Then, select the root object, and through Replacer, apply color to all pieces.

![Imp072](https://user-images.githubusercontent.com/84795093/225378912-615673bd-2aed-4c0e-b275-69c03ec46b64.gif)

If you don't have proper results you should **Update** the model, Save it and Open it again or simply apply textures.

![Imp074](https://user-images.githubusercontent.com/84795093/225378926-b1cc4347-5c71-4640-bbc3-f3061e0f8d69.gif)

Paint the other objects in a similar way.

![Imp076](https://user-images.githubusercontent.com/84795093/225184421-903e2ee5-8118-4a49-8be9-8eb835d38480.gif)

When you obtain results similar to those in the screenshot you can save your map as **ComplexForm.xom**.

Now you can work in 3DImport of W3DEditor to create comlex objects.
