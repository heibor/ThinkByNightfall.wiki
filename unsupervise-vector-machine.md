无监督学习算法
============

无监督学习的训练集中没有任何标记，而监督学习的训练集中的数据是存在标记的，无监督学习的典型应用是`聚类算法(clustering algorithm)`. 无监督学习算法的结果是把无标记的数据分成有结构的数据.

K均值算法(K-means)
================

K均值算法是应用最广泛的聚类算法. K均值算法最好用图来表达, 先随机选择两个点作为聚类中心(cluster centroids), K均值是一个迭代方法, 它要做两件事:

1. 簇分配, K均值算法的每次循环中, 第一步就是簇分配, 遍历所有样本, 看每个样本距聚类中心的哪个点更近;
2. 移动聚类中心, 把聚类中心移动到和它标记为同类样本数据的均值处；

每一次迭代都重复上面的两个步骤, 当均值中心不变时，就说K均值算法已经收敛了.

K均值算法接受两个输入，簇数和训练样本，训练样本是`n`维不是n + 1维。第一步，随机初始化K个聚类中心

![k-mean algorithm](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/k-mean.png)

如果存在一个没有点分配给它簇中心，通常的处理方式是直接移除那个聚类中心，如果就是想要K个聚类中心，那么可以重新随机找一个聚类中心。

K均值算法用大写的K表示聚类簇的数量，小写的k表示簇的序号。

![k-mean optimization objective](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/k-mean-opt.png)

上图是K均值算法的代价函数的优化对象。

K均值算法的代价函数J也被称为失真代价函数(distortion cost function)

K均值算法首先关于C求代价函数的最小值，然后关于𝜇求代价函数的最小值。K均值算法的核心就是对代价函数的优化过程。

如何避免局部最优来构建K均值聚类算法，比较好的办法是对同一个训练集尝试运行多次(`50 - 1000次`)K均值算法，通过多次尝试来保证得出一个足够好的结果。如果聚类数较小(比如只有2到10个聚类)，这个办法通常能帮你找到更好的聚类结果，即便是聚类很多，通常这也能帮你找到合理的起始点来开始。

选择聚类的数目最常用的方法仍然是通过看可视化图，或者看看聚类算法的输出结果，或其它东西来手动确定聚类数目。聚类问题通常是一种不清晰的边界，这正是无监督学习的特点，因为它没有给数据打上标签，因此同一个训练集有时聚为2类，有时聚为4类，这也很难说对错。在选择聚类数量时，常用到肘部法则(Elbow Method)，肘部法则有时有用，但是它不是对所有情况都有用。

通常来说如何决定聚类的数量通常要看你所划分的聚类数怎样为以后的决策服务。

维数约减(dimensionality reduction)，维数约减就是把n维的特征向量降成维度更低的特征向量，维数约减就是一种数据压缩。

开发高效机器学习算法的前题是理解数据，通过把多维数据降成2维或3维数据，通过数据可视化通常能更好的理解数据。

降维问题最流行的算法是`主成分分析法(Principal Component Analysis, PCA)`，`PCA`通常是用来压缩数据的，通过`PCA`可以给算法提速，PCA所做的就是寻找一个低维的面，把n维数据将到k维，就是要找到k个方向来对数据进行投影，从而最小化投影误差(projection error)。

![PCA algorithm](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-algo.png)

上图说明这个最小化投影误差的方法是，寻找一组向量u(1), u(2) ... u(k)，将数据投影到这k个向量展开的线性子空间上。

`PCA`不是线性回归，因为PCA是样本的投影距离，而线性回归实际是样本点到坐标轴的距离。线性回归是通过x预测y，但是PCA中没有y值，只是一系列的向量(x1, x2, ..., xn)。

![PCA data preprocessing](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-pre-proc.png)

上图是`PCA`的数据预处理过程，其中S𝚓表示特征j的标准差。

![PCA matrix](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-matrix.png)

上图首先要做的是计算出`协方差矩阵(covariance matrix)`，注意区分上图中的∑，一个表示`协方差矩阵`，一个是求和符号。然后通过`协方差矩阵`计算出矩阵的特征向量(`eigenvectors`)，在octave环境中用`svd`(奇异值分解，singular value decomposition)指令就可以了方便的得出它，octave中的另一个指令`eig`也可以计算出它。协方差矩阵满足对称正定(symmetric positive definite)特性。有了对`协方差矩阵`进行进行奇异值分解掉结果后，就可以很方便的进行特征的维度约减了。

![PCA reduce](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-reduce.png)

![PCA matrix](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-sum.png)

上图是`PCA`算法的总结.

![PCA reconstruction](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-recon.png)

上图是`PCA`算法的通过压缩数据对原始数据的重构过程，但是这种重构是近似的反映射，并不绝对一致。

怎样选择`PCA`主成分的数量，

![PCA choose K](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-choose-k.png)

上图说明`PCA`中k值的选择保留了99%，95%或85%的差异性。上图涉及两个术语:

平均平方映射误差(Average Squared Projection Error)

总差变(Total variation)

![PCA K algorithm](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/pca-k-algo.png)

选择`PCA`中k值的算法如上图，需要对`协方差矩阵`进行`奇异值分解`。

用`PCA`压缩数据对提升算法效率很有帮助，即使是在监督算法中，也可以用它来对学习样本的维数进行约减，这种降维的思想对于`交叉测试集`和`测试集`同样有效。`PCA`也可帮助可视化数据。

用`PCA`来避免过度拟合是不可取的，当出现了过度拟合时，就不要用`PCA`来解决过度拟合的问题了，这是用正则化方法可能比较合适。

在设计机器学习算法时，一般是先在原始数据上考虑问题，一开始不要把`PCA`放到算法里，只有当算法收敛地非常缓慢，占用内存或硬盘空间很大时，或者你能证明用原始数据x(𝑖)效果不好时，你可以考虑用`PCA`来压缩数据。

在开发一个机器学习算法时，是不是该加上某个特征变量，这个特征变量对算法的影响到底有多大，为了评价一个异常检测系统，我们通常假定已有了一些带标签的数据，但是异常检测问题是一个非监督问题，使用的是没有标签的数据，所以带标签的数据也就成了评价异常检测算法的标准方法。

![Anomaly evalution](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/ano-eva.png)

如上图，当我们评估算法时，先通过训练样本假设所有样本都没有异常来拟合模型`p(x)`。但是分类精度不能很好的度量异常检测算法的合理性，因为数据是非常偏斜的，异常率总是一个很小的值。可以通过选择多个不同的`ε`来计算评估算法在交叉验证集中的`F1-score`, 对应`F1-score`最大的也就是在交叉验证集中表现最好的`ε`。同理，当我们评估是否选用某些特征时，也可以不断的用交叉验证集计算`F1-score`来评价这个算法。

什么时候用异常检测算法什么时候用监督算法呢?关键的区别是在异常检测算法中，只有少量的正样本，因此学习算法不可能从这些正样本中学出太多的东西。一般来说正样本数很少(0 - 50)，负样本数很多的情况比较适合用异常检测算法，正样本数和负样本数都很大的情况比较适合用监督学习算法。另一种情况，如果正样本的特征太复杂，同时正样本数又很少，这时用异常检测算法是比较合适的，如果你拥有足够多的正样本，你的算法能感觉到正样本是什么样的，那么这时用监督学习算法是合理的。

octave中画柱状图(直方图)的方法是`hist`函数。

对异常检测算法效率影响最大的是特征变量，应该怎么选择特征变量呢?通常是先画出特征数据的柱状图(直方图)，如果图示未呈现正态分布就可以对特征数据进行转化(通常是求log或开方)，使之看起来更像正态分布的排列。然后用调整过的新特征变量来计算异常检测。

怎样得到异常检测算法的特征变量呢?这要用到一个类似监督学习算法中的误差分析思想，先完整地训练出一个学习算法，然后在一组交叉验证集上运行算法，然后找出那些被算法预测出错的样本，然后再看看我们能否找到一些其他的特征变量来帮助改进学习算法，帮助学习算法在交叉验证集中判断出错的样本中表现得更好。通常我们选择特征变量时，会选择那些取值既不是特别大又不是特别小的变量。

多元高斯分布(multivariate gaussian distribution), 协方差矩阵(covariance matrix), octave中可通过`det(Sigma)`来计算协方差矩阵。

![mutivariate gaussian distribution](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-fun.png)

多元高斯分布的计算公式如上图。多元高斯分布模型的一个应用是可以给数据的相关性建立模型，比如:

![mutivariate gaussian distribution example](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-ex1.png)

![mutivariate gaussian distribution example](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-ex2.png)

![mutivariate gaussian distribution example](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-ex3.png)

多元高斯分布模型最重要的优势是它能够描述两个特征变量之间可能存在的正相关或者是负相关关系的情况。

![mutivariate gaussian distribution parameter](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-param.png)

上图是多元高斯分布的计算公式。

![mutivariate gaussian distribution limitation](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-limit.png)

上图是多元高斯分布的约束条件，也就是对协方差矩阵`Σ`的约束。

![mutivariate gaussian distribution choose](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/mnd-choose.png)

参考上图, 什么时候使用原始模型，什么时候使用多元高斯分布模型呢?只有在m远大于n的时候使用多元高斯模型。多元高斯分布的优点是能捕捉特征变量之间的相关性。当你打算使用多元高斯分布算法时，如果发现协方差矩阵`Σ`是奇异的(不可逆)，那么可能有两种情况: 1. m没有大于n; 2. 存在冗余的特征变量(线性相关的特征变量);

机器学习算法存在一个宏大的构想，某些特征变量可以通过算法来推断。

基于内容的推荐，如下图:

![recommandation algorithm formulation](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-formula.png)

![recommandation algorithm optimization](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-opt.png)

上图中θ⁽ʲ⁾表示用户j对应的参数向量，m⁽ʲ⁾表示用户j评价过的电影数，最小化代价函数时梯度下降的更新方法与普通的线性回归类似，唯一的区别是少了一个`1/m`常量。

协同过滤(collaborative filtering)算法能够自动学习所要使用的特性, 它基于一个简单的设想，如果我们能从用户那里得到用户对产品的评价，那么我们就能依赖评价推断产品的某些特征。

![recommandation collaborative formula](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-col-formula.png)

上图是通过参数向量`θ`学习特征向量`x`的公式。可以看看通过`θ ⧴ x`和通过`x ⧴ θ`的计算公式非常类似，这样可以根据此通过计算出的θ推出更好的特征，又通过计算出的特征推断更好的θ，这样不断深入的推断，`θ ⧴ x ⧴ θ ⧴ x ⧴ θ ⧴ x ⧴ θ ...`使得推荐算法的效果更佳。协同过滤算法中协同的另一个意思是每个用户都在为大家的利益学习出更好的特征。

![recommandation collaborative algorithm](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-col-algo.png)

上图是把通过`θ ⧴ x`和通过`x ⧴ θ`合并到一起同时计算`θ`和`x`的代价函数。

![recommandation collaborative filter](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-col-proc.png)

上图是协同过滤算法的计算过程。随机初始化`θ`和`x`的原因类似于神经网络，也是为了消除数据对称性。

![recommandation collaborative filter](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-lrmf.png)

上图是低秩矩阵分解(low rank matrix factorization), 预测结果来自于X * 𝝝ᵀ。寻找相似产品的算法原理很简单，只需要找到距离(距离差`|X1 - X2|`极端小)相近的的两个产品就可以推荐给用户了。


均值归一化(Mean normalization), 首先要做的是对评价求平均值，然后用原来的评价矩阵减去平均值得到一个新的评价矩阵(归一化后的评价矩阵)，然后用新的评价矩阵来进行协同过滤学习，如下图:

![recommandation mean normalization](https://raw.githubusercontent.com/heibor/ThinkByNightfall/master/assets/rec-mn.png)