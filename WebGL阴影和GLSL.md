# WebGL阴影和GLSL

WebGL每次绘图的时候都需要两个阴影：顶点阴影(vertex shader)和碎片阴影(fragment shader)。每个阴影实际上是一个函数，一个顶点阴影和碎片阴影会一起被链接进一个阴影程序，一个典型的WebGL应用会有多个阴影程序(```shader program```)。

## 顶点阴影

一个顶点阴影的工作是生成剪切空间坐标，它通常来源于

```
void main() {
   gl_Position = doMathToMakeClipspaceCoordinates
}
```

你的阴影会在每个顶点上被调用一次，每次调用它的时候，你需要把专门的全局变量```gl_Position```设置成相应的剪切空间坐标。

顶点阴影需要数据，它们可以通过三种方法获取数据:

1. Attributes (从缓冲区buffer中拉出的数据)
2. Uniforms (在某一次绘图过程中对所有顶点可用的值)
3. Textures (来自于像素或纹理的数据)

### 属性(Attributes)

最常见的方法是通过缓冲区和属性，比如你创建一个缓冲区:

```
var buf = gl.createBuffer();
```

把数据放在缓冲区中:

```
gl.bindBuffer(gl.ARRAY_BUFFER, buf);
gl.bufferData(gl.ARRAY_, someData, gl.STATIC_DRAW);
```

然后通过定位属性找到阴影程序:

```
var positionLoc = gl.getAttribLocation(someShaderProgram, "a_position");
```

然后告诉WebGL怎样把数据冲缓冲区中取出来放进属性中:

```
// turn on getting Data out of a buffer for this attribute
gl.enableVertexAttribArray(positionLoca);

var numComponents = 3; // (x, y, z)
var type = gl.FLOAT;
var normalize = false; // leave the values as they are
var offset = 0; // start at the beginning of the buffer
var stride = 0; // how many bytes to move to the next vertex
                // 0 = use the correct stride for type and numComponents
gl.vertexAttribPointer(positionLoc, numComponents, type, false, stride, offset);
```

我们可以在阴影中直接把数据传进去:

```
attribute vec4 a_position;
void main() {
    gl_Position = a_position;
}
```

当我们把剪切空间顶点放进缓冲区中，它就可以工作了。

属性可以使用```float```, ```vec2```, ```vec3```, ```vec4```, ```mat2```, ```mat3```和```mat4```作为类型。

### Uniforms

对一个顶点阴影而言uniforms是在一次绘制调用过程中传给顶点阴影的值，这些值对于所有的顶点都是相同的。比如上面的例子，我们给顶点添加了一个偏移量:

```
attribute vec4 a_position;
uniform vec4 u_offset;
void main() {
    gl_position = a_position + u_offset;
}
```

现在我们就可以把每个顶点偏移一个数量。我们先查找uniform的定位:

```
var offsetLoc = gl.getUniformLocation(someProgram, "u_offset");
```

然后在绘制之前我们需要设置uniform:

```
gl.uniform4fv(offsetLoc, [1, 0, 0, 0]);
```

Uniforms可以有很多类型，对于每种类型你必须调用相应的函数来设置它。

## 碎片阴影

碎片阴影的任务就是为当前正被光栅化的像素提供颜色。它总是这种形式:

```
precision mediump float;
void main() {
    gl_FragColor = doMathToMakeAColor;
} 
```

碎片阴影在每个像素上都会被调用一次，每次它被调用的时候，你需要把全局变量```gl_FragColor```设置成某个颜色。

给碎片阴影传递数据也有三种方式:

1. Uniforms (在单个绘图过程中对每个像素都相同的值)
2. 纹理 (来自于像素或纹理的数据)
3. Varying (从顶点阴影或通过内插值传递过来的数据)

### 碎片阴影中的纹理

我们先创建一个```sampler2D```的uniform，然后用GLSL函数```texture2D```把值从这个uniform中取出来，这就是一个在阴影中取得纹理数据值的例子:

```
precision mediump float;
uniform sampler2D u_texture;
void main() {
    vec2 texcoord = vec2(0.5, 0.5); // get a value from the middle of the texture
    gl_FragColor = texture2D(u_texture, texcoord);
}
```

纹理中会出来什么数据依赖于很多设置。我们首先需要创建并把数据放到纹理中:

```
var tex = gl.createTexture();
gl.bindTexture(gl.TEXTURE_2D, tex);
var level = 0;
var width = 2;
var height = 1;
var data = new Uint8Array([255, 0, 0, 255, 0, 255, 0, 255]);
gl.textImage2D(gl.TEXTURE_2D, level, gl.RGBA, width, height, 0, gl.RGBA, gl.UNSIGNED_BYTE, data);
```

然后在阴影程序中查找uniform定位:

```
var someSamplerLoc = gl.getUniformLocation(someProgram, "u_texture");
```

WebGL然后需要你把它绑定到纹理单元:

```
var unit = 5; // Pick some texture unit
gl.activeTexture(gl.TEXTURE0 + unit);
gl.bindTexture(gl.TEXTURE_2D, tex);
```

然后告诉阴影你所绑定纹理的单元:

```
gl.uniform1i(someSamplerLoc, unit);
```

### Varings

一个varying就是一个把值从顶点阴影传到碎片阴影的方法。

要使用varying我们需要在顶点和碎片阴影中都声明匹配的varyings。在顶点阴影中我们用某个值为每个顶点设置一个varying，当WebGL绘制像素时，它会在这些值之间插值，并在碎片阴影中把它们传给对应的varying。

顶点阴影代码片段:

```
attribute vec4 a_position;
uniform vec4 u_offset;
varying vec4 v_positionWithOffset;
void main() {
    gl_Position = a_position + u_offset;
    v_positionWithOffset = a_postion + u_offset;
}
```

碎片阴影代码片段:

```
precision mediump float;
varying vec4 v_PpositionWithOffset;
void main() {
    // convert form clipspace (-1 <-> +1) to color (0 -> 1).
    vec4 color = v_positionWithOffset * 0.5 + 0.5;
    gl_FragColor = color;
}
```

## GLSL

```GLSL```表示图形库阴影语言(Graphics Library Shader Language)。它是用来书写阴影的语言，它被设计成针对光栅化图形进行常见的数学计算。比如它内置了vec2, vec3, vec4等向量类型，它还提供了mat2, mat3, mat4来表示2X2, 3X3, 4X4的矩阵。你可以方便的进行向量乘积:

```
vec4 a = vec4(1, 2, 3, 4);
vec4 b = a * 2.0;
// b is now vec4(2, 4, 6, 8)
```

类似的，还可以方便进行矩阵意见矩阵和向量的乘积:

```
mat4 a = ???
mat4 b = ???
mat4 c = a * b
vec4 v = ???
vec4 y = c * v
```

GLSL是类型严格的语言，比如:

```
float f = 1; // Error 1 is an int
```

正确的用法应该是这样的:

```
float f = 1.0;      // use float
float f = float(1); // cast the integer to a float
```

GLSL提供了一系列的内置函数，在多值操作方面具有很大的优势。

## WebGL是什么

WebGL实际上是上是创建各种阴影，并为这些阴影提供数据的东西。通过在当前顶点阴影上调用```gl.drawArrays```或```gl.drawElements```让WebGL处理每个顶点，然后通过调用当前碎片阴影为每个像素进行渲染。