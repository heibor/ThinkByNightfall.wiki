# WebGL是怎样工作的

在认识WebGL前，我们需要了解两个WebGL和GPU中的基本概念:

- 如何把顶点(或数据流)处理成剪切空间顶点；
- 如何基于顶点绘制像素；

当你调用```gl.drawArrays(gl.TRIANGLE, 0, 9);```时，这里9的意思是"处理9个顶点"，因此这里就有9个顶点被处理。

![Process vertices](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/vertex-shader-anim.gif)

顶点阴影就是一个你用```GLSL```写的函数，每个顶点都会把它调用一次，你可以用它来做一些数学运算，然后用一个剪切空间值来为当前顶点设置专门的gl_Position变量。GPU会得到这个值并把它存储在内部。

假设你在画一系列的三角形，那么每次都要产生三个顶点，GPU就会用它们来画一个三角形。WebGL会指明这三个点对应的像素，然后光栅化这个三角形，也称作"用像素进行绘制"。它会对每个像素调用你的碎片阴影(fragment shader)问你需要用什么颜色来画它，你的碎片阴影必须针对这个像素的颜色来设置一个专门的```gl_FragColor```变量。

下面的例子，我们将用一个简单的三角形进行绘制:

```
// 用定义三角形的值来填充缓冲区
function setGeometry(gl) {
  gl.bufferData(gl.ARRAY_BUFFER,
  new Float32Array([
         0, -100,
       150,  125,
      -175,  100]),
  gl.STATIC_DRAW);
}
```

我们需要画三个顶点:

```
// Draw the scene.
function drawScene() {
  ...
  // Draw the geometry.
  gl.drawArrays(gl.TRIANGLES, 0, 3);
}
```

然后在顶点阴影中，我们定义一个*varying*来把数据传给碎片阴影:

```
varying vec4 v_color;
...
void main() {
  // Multiply the position by the matrix.
  gl_Position = vec4((u_matrix * vec3(a_position, 1)).xy, 0, 1);
  // Convert from clipspace to colorspace.
  // Clipspace goes -1.0 to +1.0
  // Colorspace goes from 0.0 to 1.0
  v_color = gl_Position * 0.5 + 0.5;
}
```

然后我们在碎片阴影中声明相同的*varying*:

```
precision mediump float;
varying vec4 v_color;
void main() {
  gl_FragColor = v_color;
}
```

WebGL会把顶点阴影中的*varying*和碎片阴影中具有同名和同类型的*varying*连接起来。

现在让我们来想想，我们只计算了三个顶点，因此顶点阴影也只会被调用三次，因此它也只会计算出三个颜色。然而，三角形却包含了很多颜色，这也就是它被称为*varying*的原因。

WebGL拿着我们为每个顶点计算出的三个值，在它光栅化三角形的时候它就会插入我们为每个顶点计算出的值。它会用针对像素被插入的值为每个像素调用碎片阴影。

在上面的例子中，我们从三个顶点开始：

|    X    |    Y   |
| -------:| ------:|
|       0 |   -100 |
|     150 |    125 |
|    -175 |    100 |

我们的顶点阴影通过一个矩阵来移位、旋转、缩放并转化成剪切空间。转换、旋转和缩放的默认值是```translation=200,150```，```rotation=0```，```scale=1,1```，我们的backbuffer是一个400x300的矩阵，顶点阴影会应用这个矩阵然后计算下面的三个剪切空间的顶点:

<table>
<tr><th colspan="3">values written to gl_Position</th></tr>
<tr><td>0.000</td><td>0.660</td></tr>
<tr><td>0.750</td><td>-0.830</td></tr>
<tr><td>-0.875</td><td>-0.660</td></tr>
</table>

它也会把这些数据转换成```colorspace```然后把它们写成我们已经声明的*varying*```v_color```:

<table class="vertex_table">
<tr><th colspan="3">values written to v_color</th></tr>
<tr><td>0.5000</td><td>0.750</td><td>0.5</td></tr>
<tr><td>0.8750</td><td>0.915</td><td>0.5</td></tr>
<tr><td>0.0625</td><td>0.170</td><td>0.5</td></tr>
</table>

然后这三个被写入```v_color```的值将会针对每个像素修改并传给碎片阴影(fragment shader)。

![v_color](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/canvas.png)

上图就是在v0, v1和v2间修改v_color。

我们也可以把更多的数据传给顶点阴影，然后我们还可以把它们传给碎片阴影。比如，我们画一个用两种颜色的三角形组成的矩形，我们需要往顶点阴影添加另一个属性，这样我们可以把更多的数据传给它，我们还可以把那个数据直接传给碎片阴影：

```
    attribute vec2 a_position;
    attribute vec4 a_color;
    ...
    varying vec4 v_color;

    void main() {
       ...
      // Copy the color from the attribute to the varying.
      v_color = a_color;
    }
```

## 这些缓存(buffer)和属性(attribute)命令做了什么呢

缓存是取得顶点并把每个顶点数据交给GPU的方法。```gl.createBuffer```创建一个缓存，```gl.bindBuffer```设置将会被启用的缓存。```gl.bufferData```会把数据拷贝到缓存中。

一旦数据到了缓存中，我们需要告诉GPU将数据从中取出，然后把它交给顶点阴影的属性。首先我们问GPU它要给什么定位赋属性值，比如上面的代码:

```
// look up where the vertex data needs to go.
var positionLocation = gl.getAttribLocation(program, "a_postion");
var colorLocaton = gl.getAttribLocation(program, "a_color");
```

我们知道属性的定位后我们就可以发出两个命令:

```
gl.enableVertexAttribArray(location);
```

上面的命令告诉WebGL我们想把缓存中的数据提供给它。

```
gl.vertexAttribPointer(
    location,
    numComponents,
    typeOfData,
    normalizeFlag,
    strideToNextPieceOfData,
    offsetIntoBuffer);
```

上面的命令告诉WebGL从上次用```gl.bindBuffer```绑定的缓存中取出数据，每个顶点有几个组件(1 - 4)，数据的类型(```BYTE```, ```FLOAT```, ```INT```, ```UNSIGNED_SHORT```等)，```stride```表示当从一块数据跳到下一块数据时会有几个字节被忽略，```offset```表示我们数据在缓存中的偏移量。

如果每种类型的数据只使用一个缓存，那么```stride```和```offset``就都总是为0。