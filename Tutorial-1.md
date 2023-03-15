# Make Map Tutorial

### **Tutorial - Simple Figures**

![Tut000](https://user-images.githubusercontent.com/84795093/225183102-0bfa14ab-bc0c-4cbd-a7d0-5a141e75b150.gif)

## Step 1 - Creating a Poxel

Open **W3DEditor v2.2** and select in **Menu -\> File -\> New map**.

![Tut001](https://user-images.githubusercontent.com/84795093/225183166-d9ef7840-5413-46a1-83a5-6ed9ed3fba95.gif)

Select **Add Poxel** using Context Menu from **Map Tree**.

![Tut002](https://user-images.githubusercontent.com/84795093/225183180-fd25f869-19b8-454c-a2f9-0bf15cda2f33.gif)

In **Properties Panel,** set New Size of Poxel.  
For **X = 2, Y = 4, Z = 2**, and Press Apply.

![Tut003](https://user-images.githubusercontent.com/84795093/225183195-3e281510-47b6-4ad1-af43-7cd89048428e.gif)

Set in **Surfaces Type** next Values:

**Top Smooth ON**, **Side Smooth On** and press Apply.

![Tut004](https://user-images.githubusercontent.com/84795093/225183240-f06f064d-0b00-43db-9fcb-df70058d0e5d.gif)

Then select your Poxel with the Mouse and press Move mode (hotkey **W**) in **Tool panel** .

Hold **Ctrl**and drag the poxel to any position. You should get a Copy of it.

![Tut005](https://user-images.githubusercontent.com/84795093/225183257-3cadc316-06a9-4e90-800e-d7c4e90ac361.gif)

## Step 2 - Cone

Select New Poxel and Press on **Layers Mode** in Layers Panel.

Set Soft Len to **5**.

Select one of the points in the top, hold **Ctrl** and select another point from the same height.

You should have 2 red points as show on image.

![Tut006](https://user-images.githubusercontent.com/84795093/225183287-f8f0a588-a22b-4ca5-b78d-4427f18728bb.gif)

Now you must select Size Mode (hotkey **R**) in **Tool panel** and

hold **Shift** (**Proportional Scale**) for form resize to layers.

The rusult should be like on this image:

![Tut007](https://user-images.githubusercontent.com/84795093/225183304-e2ec4ed3-e859-404e-b9f7-36f89ecc1a8e.gif)

## Step 3 - Sphere

Select First Poxel, and make Copy using the **Move mode Ctrl**.

Select New Poxel and Press On **Layers Mode**.

Put two points in middle layer linke on the image:

![Tut008](https://user-images.githubusercontent.com/84795093/225183450-83c186c5-4aa1-45b0-aa6f-5d7136c73fe3.gif)

Choose the mode size (hotkey **R**), hold the **Shift** key (**Proportional Scale**), and increase the size, until you obtain the shape of a sphere.

![Tut009](https://user-images.githubusercontent.com/84795093/225183458-cc510e3d-d2a3-423e-8e86-57c3d77a5c70.gif)

To improve the shape, there are two high and low points.

Reduce their size holding **Shift** .

![Tut010](https://user-images.githubusercontent.com/84795093/225183478-96edaa27-f1e4-4725-9af0-beaf26b25ae6.gif)

## Step 4 - Box

Copy the first poxel, holding **Ctrl** and dragging in to a new location.

Set its size to **4x4x4** in **Poxel Size**. Click Apply.

In **Surfaces Type** remove all the ticks, select color **Red: 0 Green: 128 Blue: 129** and click Apply.

As a result, you should get what is shown in the screenshot.

![Tut011](https://user-images.githubusercontent.com/84795093/225183518-13798ad6-2dc7-45ed-a144-93303706ba00.gif)

## Step 5 - **Cylinder**

Choosing the first poxel, go to **Surfaces Type** and choose only **Side Smooth**, color **R: 255 G: 0 B: 128**. Click Apply.

After using Size Mode (hotkey **R**) by pressing in the center of the Transform gizmo (**Uniform Scale**), which selects all three axes at the same time, increase the size of the object to about **2.3** .

![Tut012](https://user-images.githubusercontent.com/84795093/225185527-07936af4-99cb-4111-b8cc-871b14d12eb4.gif)

## Step 6 - Cone

Select the previous conoid poxel.

In **Surfaces Type** set only **Side Smooth**, choosing the color **R: 0 G: 255 B: 0**. Click Apply.

Change its size through the **Size mode** (hotkey **R**).

Change the size of all the axis to **3.6**, then select click on the center of the Transform gizmo (**Uniform Scale**).

Go to **Layers Mode** . Select **two diagonal** points in the top.

Press **R** for **Size Mode** and reduce the size (**Proportional Scale**) so as to obtain the devices cone.

As a result, you should get what is shown in the screenshot.

![Tut013](https://user-images.githubusercontent.com/84795093/225185592-5a82f9bf-242d-4e76-aaba-ded7a9db159c.gif)

## Step 7 - Sphere

Choosing the shape of a poxel into a sphere.

In **Surfaces Type** set full smoothing (**Side** and **Top Smooth**).

Choose yellow **R: 255 G: 255 B: 0**. Click Apply.

As a result, you should get what is shown in the screenshot.

![Tut014](https://user-images.githubusercontent.com/84795093/225185638-dbd8d057-49df-4bab-8b5d-b5484c08b2b0.gif)

Now you know how to work with the poxels to create primary shapes.

## Step 8 - Voxels or Texture Mode

To work with voxels editor, there is a tool called **Poxel Texture**.

Chouse a **Box** and make a copy of it, as explaned before.

Having created this new poxel, choose **Poxel Texture** panel.

Turn the material texture to 0.

**Mat** from the left and right should be **0**.

Choose bucket (**Fill Mode**) hotkey **M** . The cursor must turn into a bucket.

![Tut015](https://user-images.githubusercontent.com/84795093/225185695-6d21372a-e0a0-4218-90a4-8bc4a8a4d62c.gif)

Using Zero textures (to remove them) delete 4 pieces in the center of each size of the poxel, so as to get a shape similar to the one in the screenshot.

![Tut016](https://user-images.githubusercontent.com/84795093/225185708-5ffa4afa-c96c-42e0-bd84-8cf78b657428.gif)

## Step 9 - Texture Loading

Select **Textures panel** . Press **Texture View**.

Open the window and click on the button **Load Texture Dir**.

Look for a folder in **data/Bundles**.

When you find the right folder, the **OK button** will become active. Click it.

Close the **Texture View** window.

Next step: You need a list of textures.

Click **Open Textures** and select folder **ThemePirate** to open the texture list - **ThemePirate.txt**.

Then the **Load Texture**button becomes active, click on it to put the selected texture on your poxels.

As a result, you should get the same picture as the one the screenshot.

![Tut017](https://user-images.githubusercontent.com/84795093/225186789-44ab408b-e5db-437f-8ded-bd25ad7a2f8c.gif)

## Step 10 - Applying Textures

Now you need to choose a texture for the poxels.

To do this, click on **Show Boxs** in Textures panel.

Remember the number of the texture you want to apply, for example, the white box has the number **6** .

![Tut018](https://user-images.githubusercontent.com/84795093/225186841-ed30f4c7-0bd4-4c95-acaf-3c9f5adbd3a0.gif)

To apply textures use **Replacer** tool.

Select **Root** and open the context menu.

![Tut019](https://user-images.githubusercontent.com/84795093/225186860-453fb63f-995a-40d1-b054-9c6d40e857d7.gif)

To change the texture, the command **(texture=n\>\>m).**

Example: Find section **(poxel=any)**, Replace section **(texture=1\>\> 6)**.

This means that all the textures found will be replaced from 1 to 6 (the white texture). Click Replace.

![Tut020](https://user-images.githubusercontent.com/84795093/225186881-47225eda-6bc0-4d7d-8191-7379d06b4705.gif)

## Step 11 - Putting a Texture

For example, find the texture of gold in the **Show Box** window.

It's the no. **25**.

![Tut021](https://user-images.githubusercontent.com/84795093/225186924-6cf29dc4-2636-432f-9a46-8db637b56c2c.gif)

Now return to the panel **Poxel Texture** and in the upper left blank, select **25** , the window should show this texture.

Click on the **Fill Mode (**hotkey **M)** button.

![Tut022](https://user-images.githubusercontent.com/84795093/225186958-29c5bbc7-037d-4356-bb8b-1c605c6e87c9.gif)

Select all the central voxels in the last edited poxel.

![Tut023_1](https://user-images.githubusercontent.com/84795093/225186977-4082b90c-71cc-4192-b22f-7aa05a549541.gif)

You should obtain the following:

![Tut023](https://user-images.githubusercontent.com/84795093/225186983-a082788d-1e6f-4dbc-bc54-f6afa84a0d90.gif)

## Step 12 - Making a plain

Make a New Poxel, selecting **Add Poxel** in the Context Menu from **Edit Tree**.

Go to **Poxel Size** Panel and put the fallowing size for poxel:**12x2x12** and texture **34**. Press Apply.

![Tut024](https://user-images.githubusercontent.com/84795093/225187032-faa9a2d9-3d96-4d05-a34e-e38af24d819d.gif)

You must have a poxel named **Poxel02**, like on image:

![Tut025](https://user-images.githubusercontent.com/84795093/225187064-a0e60255-da87-4f59-bcb5-e63cbb8856cc.gif)

Now resize it with **Size Mode** (hotkey **R**).

Change size in Axis X and Z using **Proportional Scale** with two axis. Keep **Shift** and move the mouse to do so.

Its size should be about **6x1x6** .

![Tut026](https://user-images.githubusercontent.com/84795093/225187088-585d81fd-1c5a-40c0-a929-5bbb33d5af20.gif)

## Step 13 - Height Map (High levels)

For the next operation, you should turn off the textures.

To do so, select **Menu -\> View -\> Textures** or hotkey **Ctrl T** .

![Tut027](https://user-images.githubusercontent.com/84795093/225187642-94e8a41e-81a3-4a8f-ac17-3f1dfbbee2ea.gif)

Also also hide unnecesary objects.

To do so, press **Hide Parent** in the **Edit Mode** panel.

![Tut028](https://user-images.githubusercontent.com/84795093/225187660-0d9fbdc6-0b7a-4541-9458-1fb0e38a50f2.gif)

Go to **Height Map** panel and activate **Pick** mode.

Select central point in the point grid. This point change its color to red.

For re-point more then one choice, it is necessary to keep **Ctrl** pressed.

Change **Smooth Radius** to **10.7** in **Height Map** panel.

![Tut028_1](https://user-images.githubusercontent.com/84795093/225187679-4fdb9279-05e6-47f0-8b71-8283fbff4ca6.gif)

In **Height Map** panel, find the Height value and change about **55.5** .

![Tut029](https://user-images.githubusercontent.com/84795093/225187699-cf4e8ecc-fa4d-46ec-b966-a621c2e05200.gif)

The hill is completed. Compare your result to the screenshot:

![Tut029_1](https://user-images.githubusercontent.com/84795093/225187710-1076ce43-5867-4fda-bcba-90ae3df71d3d.gif)

## Step 14 - Replacer with Hlevel

This is to remove unnecessary parts of the hill, to make its bottom flat.

Open **Replacer** for **Poxel02**.

In Find section, write **(poxel=any)**, in Replace section, write **(hlevel=28)**.

Press Replace for remove all the voxels below the Level **28**.

![Tut030](https://user-images.githubusercontent.com/84795093/225187749-2ca3abb1-6834-4c27-a337-9961b85f52d5.gif)

You should obtain the following:

![Tut031](https://user-images.githubusercontent.com/84795093/225187768-442fcbda-92de-4952-9003-e0a4f6a76a89.gif)

In **Height Map** panel, change Height value to **0** .

![Tut032](https://user-images.githubusercontent.com/84795093/225187788-88fa66c7-5769-4f21-a0d1-36db5896404a.gif)

## Step 15 - Texture Coordinates

Activate Texture (**Ctrl T**) and look at the model top.

This step is to expand the texture in order to avoid the mosaic effect.

![Tut033](https://user-images.githubusercontent.com/84795093/225187848-4e435cb6-2584-4b7c-a0e2-9a1e9ce1d13f.gif)

Go to **Texture Coordinates** panel.

To select any cell in table, press left mouse button.

In **Context Menu** select **Edit Value**.

Change S\[1\] and T\[2\] cell to **0.08**.

![Tut034_1](https://user-images.githubusercontent.com/84795093/225187943-844e8f14-eba6-495a-b71a-6f20e51f6a17.gif)

The coordinates table should be like on this:

![Tut034](https://user-images.githubusercontent.com/84795093/225187877-bd1bbf59-8b27-4c78-a20f-98b5c13f07a4.gif)

The texture has been corrected.

![Tut035](https://user-images.githubusercontent.com/84795093/225187959-6ddc4cd1-0109-40df-ad0b-5581fac83237.gif)

## Step 16 - Grouping and Save

In **Map Tree** panel select all poxels with name **Poxel01**. Keep **Ctrl** pressed to do so.

Then in **Context Menu** select **Group Poxels**.

![Tut036](https://user-images.githubusercontent.com/84795093/225188009-03012da9-89d4-4d95-bf11-600bc8c3bdee.gif)

Turn to the Move tool (hotkey **W**) and drag the objects on the plane.

![Tut037](https://user-images.githubusercontent.com/84795093/225188025-a7660195-c99e-4fd5-8a02-80ad55772fa3.gif)

Finally, let's save the map on your harddisk.

**Select Menu -\> File -\> Save Map As..** (hotkey **Ctrl S**).

For example, Choose a folder and write the map name **001**

![Tut038](https://user-images.githubusercontent.com/84795093/225188058-e352728e-6ada-48a1-914e-1038820fc62b.gif)

Now you can work with W3DEditor to create your own maps.