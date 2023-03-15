# 3D Import Tutorial

### **<font size="5">Tutorial - Complex Figures</font>**
  
![Imp076](https://user-images.githubusercontent.com/84795093/225184421-903e2ee5-8118-4a49-8be9-8eb835d38480.gif)


## Step 1

**Create Primitives figures**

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

## Step 2

**Ellips**

For clear your workplace, press in **W3DEditor v2.2 Menu -\> File -\> New Map...**

![Imp008](https://user-images.githubusercontent.com/84795093/225184592-18177e03-dc85-4580-b9d3-52a7d0b16790.gif)

Change **Options** for **Apoxelation** process. Check**Top Smooth** and **Side Smooth**,

change **Quality Layers Smooth** to **0.001**. And **Open** file.

![Imp009](https://user-images.githubusercontent.com/84795093/225184611-263906e9-f5e1-45c6-9582-97a9361a032b.gif)

Now a more nice result is obtain, but not for all primitives. Only **Ellipse** it perfect.

In next steps we will improve the rest of the Objects.

![Imp010](https://user-images.githubusercontent.com/84795093/225184623-71d828a4-3cac-4fa6-9493-e7e3ea8ff1eb.gif)
