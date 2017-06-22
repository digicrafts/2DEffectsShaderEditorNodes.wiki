## **Blur Node**

![](images/nodes/distorteffect/BlurNode.png)

Create blur effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|blur|The offset value for blur effect.|


## **Blur XY Node**

![](images/nodes/distorteffect/BlurXYNode.png)

Create blur effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|blurX|The offset value for blur effect in x direction.|
|blurY|The offset value for blur effect in y direction.|


## **Channel offset Node**

![](images/nodes/distorteffect/ChannelOffsetNode.png)

Create channel offset effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|R offsetX|The offset value for R channel in x direction.|
|R offsetY|The offset value for R channel in y direction.|
|G offsetX|The offset value for G channel in x direction.|
|G offsetY|The offset value for G channel in y direction.|
|B offsetX|The offset value for B channel in x direction.|
|B offsetY|The offset value for B channel in y direction.|


## **Displacement Node**

![](images/nodes/distorteffect/DisplacementNode.png)

Create displacement effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|Map|The color map use to displace each pixel.|
|Dx|The x displacement for each pixel.|
|Dy|The y displacement for each pixel.|


## **Distortion Node**

![](images/nodes/distorteffect/DistortionNode.png)

Create distortion effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|Distortion X|The frequency of wave distortion in x direction.|
|Distortion Y|The frequency of wave distortion in y direction.|
|Distance X|The max distortion distance of x direction.|
|Distance Y|The max distortion distance of y direction.|
|Offset X|The period offset of the wave distortion x direction.|
|Offset Y|The period offset of the wave distortion y direction.|


## **Magnify Node**

![](images/nodes/distorteffect/MagnifyNode.png)

Create magnify effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|radius|The radius of the magnify effect.|
|scale|The scale of magnification.|


## **Outline Node**

![](images/nodes/distorteffect/OutlineNode.png)

Create outline effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|outline|The size of the outline.|
|color|The color of the outline.|
|offset|The offset of the outline.|


## **Pixelate Node**

![](images/nodes/distorteffect/PixelateNode.png)

Create pixelate effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|size|The size of the pixel.|
|aspect ratio|The aspect ratio of the pixel width and height.|


## **Rotate Node**

![](images/nodes/distorteffect/RotateNode.png)

Create rotation effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|rotation|The value of rotation.|
|postiion|The center of rotation.|


## **Scale Node**

![](images/nodes/distorteffect/ScaleNode.png)

Create blur effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|scale|The value of scaling.|
|position|The pivot of scaling.|


## **Scrolling Node**

![](images/nodes/distorteffect/ScrollingNode.png)

Create blur effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|ScrollX|The scrolling value of x direction.|
|ScrollY|The scrolling value of y direction.|
|Wrap Mode|The repeat mode of when scrolling.|


## **Twist Node**

![](images/nodes/distorteffect/TwistNode.png)

Create twist effect.

|Port|Description|
|----|-----------|
|RGBA ouput|The output color.|
|Tex output|The texture2D used.|
|UV input|The UV use for creaeting the effect. Use default if leave blank.|
|Tex input|The texture2D used for sampling the effect. Use default _MainTex if leave blank.|

|Property|Description|
|----|-----------|
|Distortion|The distortion of the twist effect. Value is between -1 and 1.|
|Rotation|The rotation of twist effect.|
|Center|The center position of twist effect.|
|Radius|The radius of the twist effect.|
