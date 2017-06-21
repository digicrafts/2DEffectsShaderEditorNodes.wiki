# **Sprite Shader Node**

***

![](images/nodes/SpriteShaderNode.png)

Core node for shader output. This is the node for shader settings.

|Port|Description|
|----|-----------|
|RGBA|Set the output color for the shader.|

**General Properties**

|Property|Description|
|----|-----------|
|Shader Name|Set the name of the shader.|
|Shader Model|Set the shader model supported by this shader.|
|Cull Mode|Set the Cull mode.|
|ZWrite|Set the ZWrite mode.|
|ZTest|Set the ZTest mode.|
|LOD|Set the LOD of this shader.|
|Advanced Lighting|Output as surface shader and support lighting.|
|Lighting Model|Lighting model using in the surface shader.|
|Stereo Support|Enable the stereo support.|
|CPU Instancing|Enable the CPU instancing support.|
|Custom Editor|Set the custom editor class name.|
|Fallback|Set the fallback shader.|
|Precision|Set the output precision of the shader.|

**Sprite Properties**

|Property|Description|
|----|-----------|
|Multiple Sprite Mode|Enable this if you using multiple sprite for the texture.|
|Pixel Snap Support|Enable pixel snap support.|
|Unity UI Support|Enable this if you want to use the shader in Unity UI.|

**Blend Mode Properties**

More information please visit [Unity Doc](https://docs.unity3d.com/Manual/SL-SubShaderTags.html)

|Property|Description|
|----|-----------|
|Render Type|RenderType tag categorizes shaders into several predefined groups, e.g. is is an opaque shader, or an alpha-tested shader etc. |
|Render Queue|You can determine in which order your objects are drawn using the Queue tag.|
|Blend Operation|[Unity Doc](https://docs.unity3d.com/Manual/SL-Blend.html)|
|Blend Src|[Unity Doc](https://docs.unity3d.com/Manual/SL-Blend.html)|
|Blend Dis|[Unity Doc](https://docs.unity3d.com/Manual/SL-Blend.html)|

**Sampler 2D Node**

![](images/nodes/Sampler2DNode.png)

Core node for shader output. This is the node for shader settings.

|Port|Description|
|----|-----------|
|Tex input|Input texture property for sample. Use _MainTex as texture input if blank.|
|UV input|UV coordinate for sampling the texture. Use default uv from mesh if blank.|
|RGBA ouput|Output color for samplered texture 2D|

|Property|Description|
|----|-----------|
|Precision|The output precision of the sampling color.|