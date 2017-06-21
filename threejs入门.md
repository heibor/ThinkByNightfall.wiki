# threejs入门

## 三个要素

1. scence
2. camera
3. renderer - 渲染器

### camera的要素:

- filed of view - 视野(FOV)
- aspect ratio - 宽高比(纵横比)
- near clipping plane - 近裁剪平面(near viewing frustum - 近视锥平面)
- far clipping plane - 远裁剪平面 (far viewing frustum - 远视锥平面), 超出远近视锥的对象将会被剪切掉。

camera分为透视相机和正投影相机.

threejs和opengl类似, 使用右手坐标系(right hand rule)。计算机屏幕与xy平面重合且中心位于原点(0, 0, 0)。正z轴指向屏幕外并正对着观察者的视角。

在数学和物理学中, 右手坐标系是用于理解三维向量符号约定的常用助记符。

threejs将对象添加到场景时, 该对象默认会被添加到坐标系的原点(0, 0, 0)。因此, 如果你要向场景中添加摄像机和球体对象, 它们二者最后都会位于(0, 0, 0), 并且你需要由内到外查看球体, 解决方案是将相机移到适当位置, 如z轴下方50个单位: camera.position.z = 50。

var camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);

上面的四个参数, 第一个参数定义了相机的垂直视野,并采用度为单位(从视图的底部到顶部), 它表示任意时间在屏幕上看到的可观察内容的范围。水平FOV是通过使用垂直FOV计算出来的(可以查阅wiki)。
第二个参数定义相机的宽高比。
第三个定义了较近的摄像机的视锥平面，0.1表示视锥平面几乎与xy平面(即屏幕)重合。
第三个定义了较远的摄像机的视锥平面, 超出远近视锥的对象将会被剪切掉。

- Camera: 摄像机的抽象基类. 当你构建新的摄像机时需要继承它.
- CubeCamera: 创建6个用于渲染的```WebGLRenderTargetCube```的摄像机.
- OrthographicCamera: 使用了正投影的相机. 不管对象距离摄像机有多远, 它被渲染出来的尺寸总保持不变. 它可用于渲染2D场景和UI元素等等.
- PerspectiveCamera: 使用了透视投影的摄像机. 这种投影模式旨在模仿人眼所看到的方式, 它是渲染3D场景的最常用的模式.
- StereoCamera: 把两个PerspectiveCameras用于3D浮雕或视差屏障等效果.

在3D图形中, 通常需要创建网格(mesh), 然后为其应用某种材质(例如位图纹理)。多边形(polygon mesh)网格是一个顶点、边和面的集合, 它们定义了3D计算图形和平滑模型中多面体对象的形状。

单体问题
为质量提供初始位置和速度, 将其运动预测为时间的函数。

## 矩阵转换

每个```Object3D```实例都有一个存放了对象的位置、旋转和缩放数据的矩阵, 矩阵转换通过调用对象的```updateMatrix()```方法可以对对象进行矩阵转换. 如果对象被加入到场景, 或者它是另一个场景中的对象的子孙, 那么这个对象默认都是自动更新矩阵.

此外, 也有其它几种矩阵变换的方法, 比如设置```object.matrixAutoUpdate```, 也可以调用```object.matrix.set*```方法来修改矩阵.

对象存储的矩阵位置转换信息是相对于父对象的, 如果想取得对象在视界坐标系中的位置转换信息, 可以使用```Object3D.matrixWorld```. 当父对象或子对象的位置发生了改变, 你可以调用```updateMatrixWorld()```来更新对象及其子对象的```matrixWorld```.

Three.js中可以用**欧拉角**和**四元组**来表征3D旋转. 欧拉角存在一个万向节锁(gimbal lock)的问题, 因此对象的旋转总是以四元组的方式存储. 

## 几何

```BufferGeometry```是一个```Typed Array```, 它比标准的几何绘制更具效率, 但是它的大小(size)不能动态调整, 所以当你使用它前, 你需要先预先分配足够的空间.

```Geometry```不同于```BufferGeometry```, ```Geometry```也能存储几何数据, 但是对于大量数据而言, 它的绘图效率不高.

## 动画系统

在同个或不同对象上的各个动画可以被同步. Threejs的动画系统经过了重写, 它的体系现在类似于Unity和Unreal引擎. 

动画系统提供了:

- 动画剪辑
- 关键帧追踪
- 动画合成器
- 动画动作(action)
- 动画对象组

## 素材(material)

素材描述了对象的外观. 它定义了如何渲染对象的外表以及如何把纹理、颜色和视频等附着到它们上面.

素材类型主要有:

- 标准素材: physically based rendering (PBR)
- Phong素材: 有如镜子般高亮发光表面的素材
- Lambert素材: 没有专门的高亮, 无发光表面的素材
- Basic素材: 通过简单的着色来绘制几何体的素材, 不受光线影响
- Sprite素材: 和sprite对象使用的特定类型的素材
- shader素材: 这种素材可以使用GLSL代码来自定义

## 缩放

- 当resize时保留场景(scene)的缩放值, 可以设置合适的视高:

```
visible_height = 2 * Math.tan( ( Math.PI / 180 ) * camera.fov / 2 ) * distance_from_camera;
```

另外如果能知道高度增量的百分比, 也可以想法改变视野(FOV):

```
camera.fov = ( 360 / Math.PI ) * Math.atan( tanFOV * ( window.innerHeight / windowHeight ) );
```

用第一种方法可能会好一些.

## 光

- AmbientLight: 会同等照亮场景中的所有物体. 因为这个光没有方向, 所以它不能用来投射阴影.
- DirectionalLight: 这个光从一个特定的方向发射. 这种光线的行为就好像它是无限远的, 从它产生的光线都是平行的. 最常见的用法是用它来模拟日光, 太阳足够远因此它的位置可以被认为是无限远, 所有来自它的光线都是平行的.
- HemisphereLight: 光源位于场景正上方, 颜色由天空的颜色逐渐渐变为地面的颜色. 这个光不能用来投射阴影.
- Light: 所有光的抽象基类, 其它类型的光会继承它的属性和方法.
- PointLight: 从单个点向所有方向发出的光. 一个常见的用例是复制从一个裸灯泡发出的光. 这个光可以投射阴影(可以参考```LightShadow```).
- RectAreaLight: 这个光均匀的从一个矩形平面上发出. 它可以用于模拟像明亮的窗户或带状照明的东西. 这个光可以投射阴影(可以参考```RectLightShadow```).
- SpotLight: 这个光从一个单点沿一个方向发射, 光照区域沿锥体增大, 距离越远面积越大. 这个光可以投射阴影(可以参考```SpotLightShadow```).

## 光的投射阴影

- DirectionalLightShadow: 它被```DirectionalLight```内部用来计算阴影, 因为```DirectionalLight```的光线是平行的, 所以不像其它的阴影类, 它使用```OrthographicCamera```而不是```PerspectiveCamera```来计算阴影.
- LightShadow: 它被```PointLight```内部用来计算阴影， 此外它还是其它几个阴影类的基类.
- RectAreaLightShadow: 它被```RectAreaLight```内部用来计算阴影.
- SpotLightShadow: 它被```SpotLight```内部用来计算阴影.

## SPE

SPE颗粒引擎几个主要指标:

- 最大颗粒数
- 颗粒的纹理
- 方向
- 颗粒发射的速率
- 颗粒发射器的类型
- 颗粒的最大生命期
- 颗粒在创建时相对于发射器的位置
- 颗粒创建时的速度
- 颗粒创建时的加速度
- 颗粒在生命期中的旋转
- 颗粒在生命期中的颜色