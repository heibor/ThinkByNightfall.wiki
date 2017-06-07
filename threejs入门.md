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

在3D图形中, 通常需要创建网格(mesh), 然后为其应用某种材质(例如位图纹理)。多边形(polygon mesh)网格是一个顶点、边和面的集合, 它们定义了3D计算图形和平滑模型中多面体对象的形状。

单体问题
为质量提供初始位置和速度, 将其运动预测为时间的函数。

## 素材(material)

素材描述了对象的外观. 它定义了如何渲染对象的外表以及如何把纹理、颜色和视频等附着到它们上面.

素材类型主要有:

- 标准素材: physically based rendering (PBR)
- Phong素材: 有如镜子般高亮发光表面的素材
- Lambert素材: 没有专门的高亮, 无发光表面的素材
- Basic素材: 通过简单的着色来绘制几何体的素材, 不受光线影响
- Sprite素材: 和sprite对象使用的特定类型的素材
- shader素材: 这种素材可以使用GLSL代码来自定义



