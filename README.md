# DL-CV-Books

整理了一些深度学习、机器学习和计算机视觉相关的书籍、课程与论文网站，方便学习和查找资料。

**部分书籍可在仓库中查看 PDF**，同时保留作者官网、官方项目和相关学习资料链接，方便找到最新版本。部分资料来自网络收集，如有版权问题可联系处理。

**目录：** [书籍资料](#一深度学习与计算机视觉书籍) · [相关课程](#二深度学习相关课程) · [论文与在线资源](#三论文与在线资源) · [个人研究](#四个人研究)

## 一、深度学习与计算机视觉书籍

### 1. 《深度学习入门：基于 Python 的理论与实现》（鱼书）

- **英文名：** Deep Learning from Scratch
- **作者：** 斋藤康毅（Koki Saito）
- **简介：** 从 Python 和 NumPy 开始，自己动手实现神经网络、反向传播、CNN 等内容。不用一上来就依赖 PyTorch，比较适合理解神经网络的基本原理。
- **适合：** 深度学习初学者，以及想重新理清神经网络基础的读者。
- **仓库收录：** [中文版 PDF](Books/%E3%80%8A%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E5%85%A5%E9%97%A8%EF%BC%9A%E5%9F%BA%E4%BA%8EPython%E7%9A%84%E7%90%86%E8%AE%BA%E4%B8%8E%E5%AE%9E%E7%8E%B0%E3%80%8B%E9%AB%98%E6%B8%85%E4%B8%AD%E6%96%87%E7%89%88.pdf)（`《深度学习入门：基于Python的理论与实现》高清中文版.pdf`）
- **相关链接：** [原版配套代码（O’Reilly Japan）](https://github.com/oreilly-japan/deep-learning-from-scratch)

### 2. 《深度学习》（花书）

- **英文名：** Deep Learning
- **作者：** Ian Goodfellow、Yoshua Bengio、Aaron Courville
- **简介：** 深度学习的经典教材，讲了相关数学基础、机器学习、神经网络、优化、卷积网络和表示学习等。虽然出版得比较早，但基础理论仍然很有参考价值。
- **适合：** 已经知道一些深度学习概念，想系统补充理论知识，或读论文时查阅基础内容的读者。
- **仓库收录：** [中文翻译 v0.5-beta PDF](Books/dlbook_cn_v0.5-beta%20%E8%8A%B1%E4%B9%A6.pdf)（`dlbook_cn_v0.5-beta 花书.pdf`）
- **相关链接：** [英文原版（免费在线阅读）](https://www.deeplearningbook.org/) ｜ [中文翻译项目](https://github.com/exacity/deeplearningbook-chinese) ｜ [中文版 v0.5-beta 发布页](https://github.com/exacity/deeplearningbook-chinese/releases/tag/v0.5-beta)

### 3. 《机器学习的数学》

- **英文名：** Mathematics for Machine Learning
- **作者：** Marc Peter Deisenroth、A. Aldo Faisal、Cheng Soon Ong
- **简介：** 介绍线性代数、矩阵分解、微积分、概率和优化等机器学习常用的数学知识，也有一些简单的机器学习应用例子。
- **适合：** 想补数学基础，或看论文时经常碰到不熟悉的公式的读者。
- **仓库收录：** [英文版 PDF](Books/Mathematics%20For%20Machine%20Learning%20by%20Marc%20Peter%20Deisenroth%2C%20A.%20Aldo%20Faisal%2C%20Cheng%20Soon%20Ong.pdf)（`Mathematics For Machine Learning by Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong.pdf`）
- **相关链接：** [作者官网（提供免费 PDF）](https://mml-book.github.io/)

### 4. 《计算机视觉：算法与应用》（英文第二版）

- **英文名：** Computer Vision: Algorithms and Applications, 2nd Edition
- **作者：** Richard Szeliski
- **简介：** 比较全面的计算机视觉教材，涵盖图像处理、特征匹配、几何视觉、三维重建和视觉识别等内容。第二版也加入了更多深度学习相关内容。
- **适合：** 想系统了解计算机视觉，而不只是学习某一类深度学习模型的读者。
- **官方资源：** [作者官网（提供第二版免费 PDF）](https://szeliski.org/Book/)

### 5. 《计算机视觉：算法与应用》（中文版）

- **英文书名：** Computer Vision: Algorithms and Applications
- **作者：** Richard Szeliski
- **简介：** 适合配合英文版学习计算机视觉基础。常见中文译本对应英文第一版，与第二版的内容和章节有所不同；仓库文件的具体版本应以版权页为准。
- **适合：** 更习惯中文阅读，或想学习传统计算机视觉内容的读者。
- **仓库收录：** [中文版 PDF](Books/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89%E7%AE%97%E6%B3%95%E4%B8%8E%E5%BA%94%E7%94%A8%E4%B8%AD%E6%96%87%E7%89%88.pdf)（`计算机视觉算法与应用中文版.pdf`）
- **相关链接：** [作者官网（含第一版、第二版信息）](https://szeliski.org/Book/)

### 6. 《线性代数的艺术》

- **英文名：** The Art of Linear Algebra
- **作者：** Kenji Hiranabe；内容参考 Gilbert Strang 的《Linear Algebra for Everyone》
- **简介：** 用图解的方式介绍矩阵、向量、特征值分解、SVD 等线性代数知识。篇幅不长，适合用来建立直观理解。
- **适合：** 已经学过一点线性代数，想通过图示重新理解相关概念的读者。
- **仓库收录：** [中文版 PDF](Books/The-Art-of-Linear-Algebra-zh-CN.pdf)（`The-Art-of-Linear-Algebra-zh-CN.pdf`）
- **相关链接：** [原作者项目](https://github.com/kenjihiranabe/The-Art-of-Linear-Algebra) ｜ [中文翻译项目](https://github.com/kf-liu/The-Art-of-Linear-Algebra-zh-CN)

### 7. 《机器学习》（西瓜书）

- **作者：** 周志华
- **简介：** 国内经典的机器学习教材，包含决策树、支持向量机、贝叶斯分类器、集成学习、聚类、降维等内容。学习机器学习基础时很值得参考。
- **适合：** 想系统补充机器学习知识，尤其是传统机器学习方法的读者。
- **仓库收录：** [西瓜书 PDF](Books/%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%20%E5%91%A8%E5%BF%97%E5%8D%8E%20%28%E8%A5%BF%E7%93%9C%E4%B9%A6%29.pdf)（`机器学习 周志华 (西瓜书).pdf`）
- **相关链接：** [清华大学出版社图书页面](https://www.tup.tsinghua.edu.cn/bookscenter/book_06402703.html)

### 8. 《南瓜书》（机器学习公式详解）

- **来源：** Datawhale 社区开源项目，配套《机器学习》（西瓜书）
- **简介：** 对西瓜书里省略的一些公式推导进行补充，也会解释部分不容易理解的计算过程。比较适合和西瓜书一起看。
- **适合：** 学习西瓜书时遇到公式推导问题的读者。
- **仓库收录：** [南瓜书 PDF](Books/%E5%8D%97%E7%93%9C%E4%B9%A6.pdf)（`南瓜书.pdf`）
- **相关链接：** [在线阅读](https://datawhalechina.github.io/pumpkin-book/) ｜ [GitHub 项目](https://github.com/Cai1001/PumpkinBook)

---

## 二、深度学习相关课程

### 1. Stanford CS231n：Deep Learning for Computer Vision

- **课程方向：** 深度学习与计算机视觉
- **推荐理由：** 斯坦福大学的经典计算机视觉课程。从图像分类、神经网络、CNN 讲到目标检测、图像分割、Transformer、自监督学习和生成模型。课程笔记、课件、作业都很值得参考。
- **适合：** 想系统学习计算机视觉，或者已经做相关研究、希望查漏补缺的读者。
- **官方资源：** [课程主页（2026 Spring）](https://cs231n.stanford.edu/) ｜ [课程安排与课件](https://cs231n.stanford.edu/schedule) ｜ [官方笔记与作业](https://cs231n.github.io/) ｜ [2024 年课件](https://cs231n.stanford.edu/slides/2024/)
- **中文资料：** [知乎：CS231n 官方笔记中文翻译（杜客等）](https://zhuanlan.zhihu.com/p/21930884) ｜ [ShowMeAI：CS231n 中文笔记合集](https://www.showmeai.tech/article-detail/381)

> 中文资料主要对应较早的课程版本，适合学基础；想了解新增加的内容，可以结合 2026 年官方课件阅读。

### 2. Stanford CS224n：Natural Language Processing with Deep Learning

- **课程方向：** 自然语言处理、深度学习与大语言模型
- **推荐理由：** 斯坦福大学的经典 NLP 课程，从词向量、神经网络、Transformer 逐步讲到预训练语言模型与大语言模型。虽然不是计算机视觉课程，但对理解 CLIP、视觉语言模型等多模态方法也很有帮助。
- **适合：** 对自然语言处理、Transformer、大语言模型或多模态方向感兴趣的读者。
- **官方资源：** [课程主页（2026 Winter）](https://web.stanford.edu/class/cs224n/) ｜ [课程安排与课件](https://web.stanford.edu/class/cs224n/#schedule) ｜ [2024 年公开课视频（YouTube）](https://www.youtube.com/playlist?list=PLoROMvodv4rOaMFbaqxPDoLWjDaRAdP9D)
- **中文资料：** [知乎：斯坦福 CS224n 学习资料整理](https://zhuanlan.zhihu.com/p/600368065) ｜ [知乎：CS224n 课程笔记汇总](https://zhuanlan.zhihu.com/p/31977759) ｜ [ShowMeAI：CS224n 全套中文笔记](https://www.showmeai.tech/article-detail/229)

> 2026 年课程的授课录像仅对选课学生开放。上面的 2024 年公开视频可以直接观看；中文笔记主要基于更早版本，适合补基础，不能完全代替 2026 年新课件。

### 3. 《动手学深度学习》（Dive into Deep Learning，D2L）

- **课程方向：** 深度学习基础与代码实践
- **作者：** Aston Zhang、Zachary C. Lipton、李沐、Alexander J. Smola 等
- **推荐理由：** 免费的在线教材，中文内容很完整，从神经网络、CNN、RNN、注意力机制和 Transformer，一直到优化算法、计算机视觉等。书里有配套代码，可以边看边做。
- **适合：** 深度学习初学者，以及想通过 PyTorch 代码巩固基础的读者。
- **相关链接：** [第二版中文官网](https://zh.d2l.ai/) ｜ [中文 GitHub 项目](https://github.com/d2l-ai/d2l-zh) ｜ [英文官网](https://d2l.ai/)

---

## 三、论文与在线资源

### 1. arXiv（cs.CV）

- **推荐理由：** 可以查看计算机视觉领域新提交的论文预印本，很多 CVPR、ICCV、ECCV 等会议论文也会先出现在这里。不过，arXiv 论文不等于已经被会议接收。
- **适合：** 关注最新视觉研究、查找论文原文。
- **链接：** [arXiv cs.CV 最新论文](https://arxiv.org/list/cs.CV/recent)

### 2. CVF Open Access

- **推荐理由：** 可以直接查询 CVPR、ICCV、WACV 等会议正式收录的论文，很适合和 arXiv 配合使用。
- **适合：** 查找计算机视觉顶会论文，核对论文的正式发表情况。
- **链接：** [CVF Open Access](https://openaccess.thecvf.com/)

### 3. Hugging Face Papers / Papers with Code

- **推荐理由：** 用来浏览热门 AI 论文，以及查找相关代码、模型和数据集。原来的 `paperswithcode.com` 已经跳转到 Hugging Face；`paperswithcode.co` 是后来推出的网站，不要混淆。
- **适合：** 了解近期热门研究，寻找论文的开源实现。
- **相关链接：** [Hugging Face Papers](https://huggingface.co/papers) ｜ [Papers with Code 新站](https://paperswithcode.co/)

---

## 四、个人研究

### ModuSeg（ECCV 2026）

**ModuSeg: Decoupling Object Discovery and Semantic Retrieval for Training-Free Weakly Supervised Segmentation**

- **会议：** ECCV 2026
- **研究方向：** 弱监督语义分割（WSSS）
- **简介：** 这是我参与的一项研究工作。ModuSeg 将目标区域发现和语义类别识别分开处理：先借助基础模型找到图中的候选区域，再通过特征库检索确定各区域的类别，整个方法不需要额外训练。
- **相关链接：** [正式论文（Springer）](https://link.springer.com/chapter/10.1007/978-3-032-37624-4_37) ｜ [arXiv](https://arxiv.org/abs/2604.07021) ｜ [GitHub 代码](https://github.com/Autumnair007/ModuSeg)

---

这个仓库主要用于个人学习和资料整理。教材适合打基础，了解最新研究还是建议结合论文原文、官方代码和实验结果一起看。