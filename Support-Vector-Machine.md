支持向量机
========

在监督学习中，许多学习算法的性能类似, 因此你不能说哪个算法更好, 另一方面, 当你把大规模数据应用到某个学习算法时，算法的表现依赖于你的水平. 但是`支持向量机(Support Vector Machine)`与逻辑回归和神经网络相比, 在学习复杂的非线性方程时, 却提供了更清晰更强大的方法. `SVM`也是一种监督学习算法.

优化目标(optimization objective)

![optimization objective](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/opt-obj.png)

如上图的逻辑回归, 支持向量机是一种对代价函数中多个有影响作用的对象进行优化的过程, 支持向量机就是在对上图的`cost1`和`cost0`进行优化.

![svm min h(θ)](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-minh.png)

支持向量机的最小化函数按惯例就表示成`C * A + B`, 这种写法同样能得到和逻辑回归的假设函数中同样的学习参数θ, 通过参数来约定, 是更关心第一项的优化还是更关心第二项的优化. 通常`C`是一个非常大的数.

![svm hypothesis](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-hypo.png)

上图演示了支持向量机为什么能得到和逻辑回归的假设函数一样的`学习参数θ`.

有时人们也把支持向量机看作是大间距分类器, SVM的决策边界通常是这样决策的:

![svm decision boundary](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-db.png)

支持向量机的间距(margin)是向量机决策边界划分的重要因素, 通常这个间距尽可能的划得最大(这样能包容很多的异常点), 因此也称作大间距分类器(large margin classfier). 它就是用最大的间距把正负样本分开(这也就是为什么把正则化常量`C`取值如此大的原因). 当正则化常量C的取值不是足够大的时候，它可以忽略掉一些异常点的影响，得到更好的异常边界，甚至当数据不是线性可分界的时候，支持向量机也可以给出好的结果.

大间距分类器背后的数学

![svm mathmatic length](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-math-len.png)

![svm largin margin](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-margin.png)

支持向量机做的事情就是最小化参数向量θ的范数(长度)的平方, svm最小化目标函数的目的就是, 它试图极大化这些P(i)的范数, 它们是训练样本到决策边界的距离(这也是大间距的由来), 当P(i)极大化时就可以找到一个较小的θ的范数.

核函数(kernels)就是样本变量x和标记量ℓ间的相似度:

![kernel similarity](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/kernel-sim.png)

上图的核函数是高斯核函数

![kernel similarity f](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/kernel-f.png)

这种相似度表示样本x和标记ℓ间的距离, 表示成f, 那么f根据两者距离的不同, f的取值在0和1之间.

在高斯核函数中, `𝜎²`表示f从1降到0的速度, 𝜎²越小表示降得越快, 𝜎²越大降得越慢.

![kernel predict](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/kernel-predict.png)

上图显示复杂的非线性分类器的分类过程, 通过f(x和ℓ的相似度)值可以很好的计算出分类边界.

选择标记点

![svm kernel vector](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-ker-vec.png)

当给定核函数和相似度函数后, 你就可以使用最小化函数`C * A + B`了.

![svm kernel vector](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-min.png)

用于支持向量机的计算技巧不能不能较好的推广到其他算法，比如逻辑回归上, 因为有些优化技巧是专为`svm`开发的, 但是里面的问题又只有你自己亲自实现最小化函数时才会遇到. 

怎样选择支持向量机中的参数, 一般是偏差 - 方差折中, 如下图:

![svm parameter](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-param.png)

在使用svm时，尽管使用现成的svm包，但是你通常需要指定参数C的值, 你还需要选择核函数(相似度函数).

![svm select parameter](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-sel-param.png)

上图中没有指定核函数的svm实际上是一个默许了一个线性核函数的线性分类器. 如果要用核函数去拟合一个复杂的非线性判定边界, 高斯核函数会是不错的选择.

![svm kernel](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-kernel.png)

当你打算使用高斯核函数时, 如果不同特征间的差异悬殊, 就需要对特征向量进行归一化(feature normalization), 这样能同等地观察到所有不同的特征变量。

![svm kernel selection](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-ker-sel.png)

并不是所有你能想得出来相似度函数都是有效的核函数, 所有的核函数都需要满足默塞尔定理(Mercer's Theorem).

![svm multi-classification](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-mul-cls.png)

svm的多分类问题也是要用到一对多点分类思想.

何时用逻辑回归何时用svm呢?

![svm logistic regression](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/svm-logi.png)

如果准备选择逻辑回归或没有核函数的svm时, 到底哪个好还是要通过运行看具体的效果. 一般而言神经网络在上图列出的三个区间都会表现的不错, 只是它的效率要底些. 而且好的svm包一般总是会找到**全局最小值**(或接近它的值), 但在实际使用中, 神经网络有时可能会面临局部最优值的问题, 但svm不会遇到这个问题.

