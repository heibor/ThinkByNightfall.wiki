# WebGL基础

WebGL可以在你的浏览器里显示迷人的实时3D图形，但是很多人却不知道WebGL实际上是一个光栅化API，并非3D API。

WebGL只关心两个东西：剪切空间坐标和颜色。使用WebGL的程序员的工作就是用这两个东西来提供WebGL。你用两个阴影来实现它：一个顶点阴影提供剪切空间坐标，一个碎片阴影提供颜色。

不管你的canvas是什么尺寸，剪切空间坐标总是从－1到＋1。下面是一个以简单方式来显示WebGL的例子:

```javascript
// Get A WebGL context
var canvas = document.getElementById('canvas');
var gl = canvas.getContext('experimental-webgl');

// setup a GLSL program
var program = createProgramFromScripts(gl, ["2d-vertex-shader", "2d-fragment-shader"]);
gl.useProgram(program);

// look up where the vertex data needs to go.
var positionLocation = gl.getAttribLocation(progam, 'a_position');

// 创建一个缓冲区然后把一个剪切空间矩形(两个三角形)放进去
var buffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
gl.bufferData(
  gl.ARRAY_BUFFER,
  new Float32Array([
      -1.0, -1.0,
       1.0, -1.0,
      -1.0,  1.0,
      -1.0,  1.0,
       1.0, -1.0,
       1.0,  1.0],
  gl.STATIC_DRAW);
gl.enableVertexAttribArray(positionLocation);
gl.vertexAttribPointer(positionLocation, 2, gl.FLOAT, false, 0, 0);

// draw
gl.drawArrays(gl.TRIANGLES, 0, 6);
```

下面的代码片段是上面提到的两个阴影：

```
<script id="2d-vertex-shader" type="x-shader/x-vertex">
attribute vec2 a_position;

void main() {
  gl_Position = vec4(a_position, 0, 1);
}
</script>
<script id="2d-fragment-shader" type="x-shader/x-fragment">
void main() {
  gl_FragColor = vec4(0, 1, 0, 1);  // green
}
</script>
```
上面的代码就会在整个canvas区域里画一个绿色的矩形。

再强调一遍，剪切空间坐标总是从－1到1，它和canvas的尺寸没有关系。