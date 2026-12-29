# 文献要点卡

> 由 `scripts/build_references.py build` 从 `sources.json` 生成，请勿手改（要点写在 `sources.json` 的 note / caveat 字段）。
> 每条 = 正文该写的短引用 → 这篇文献说了什么（转述）→ 引用边界。引用前先读这里：不确定一篇文献说了什么，就不要替它说更多。
> 要点是转述，不是摘录；不要把原文段落复制进 skill（版权）。

## 伦理、隐私与批判 GIS

- **Pickles (1995)** Ground truth: The social implications of geographic information systems. 批判GIS的奠基性文集：从社会理论、伦理与认识论角度审视GIS，主张GIS并非中性工具，而是嵌入特定社会、政治与经济情境的技术；书中讨论GIS的对象化、边界与类别化如何塑造对世界的理解，以及GIS在军事、资本与治理中的角色。它为后来的批判GIS、参与式GIS与GIS伦理研究奠定了基础。 *边界*：1995年文集，针对的是当时的GIS技术；不能直接用来评价当代GeoAI模型，需要转译。
- **Andrés et al. (2013)** Geo-indistinguishability: differential privacy for location-based systems. 提出地理不可区分性（geo-indistinguishability）：把差分隐私推广到度量空间，要求机制在任意两个位置上输出相同结果的概率之比随两地距离有界——一个地点附近的任何位置都不可区分，从而保护精确位置而不牺牲粗略区域信息；论文给出了满足该性质的位置扰动机制与在位置服务中的应用。 *边界*：保护的是位置本身的隐私，隐私参数与尺度选择需权衡效用；不处理时间维度和多次查询的组合泄漏。此处为ACM CCS 2013版本的注册记录。
- **Crampton & Krygier (2006)** An introduction to critical cartography. 批判制图学导论：地图从来不是中性的工具，而是嵌入权力关系的社会产物，既反映又生产关于空间的知识；文章梳理了批判制图学的思想来源，主张研究谁在制图、为谁制图、地图如何被使用，以及GIS与制图同军事、监视和资本的关系。 *边界*：立场性综述，不涉及具体技术方案；要点据通识，未核全文。
- **de Montjoye et al. (2013)** Unique in the Crowd: The privacy bounds of human mobility. 分析150万匿名手机用户的移动元数据，发现人类轨迹高度独特：只需要四个时空点（小时级精度）就能唯一刻画95%的个体；因为轨迹的规律性，对坐标做粗化或哈希等常规匿名化并不能有效降低重识别风险，所以移动数据集需要新的隐私框架而非简单去标识化。 *边界*：基于单一国家的手机数据；“四个点”的结论取决于数据集的时空分辨率。
- **Dwork & Roth (2014)** The Algorithmic Foundations of Differential Privacy. 差分隐私的权威入门：通过在输出上加入与查询敏感性校准的随机噪声，使数据集中任何一个体的存在与否都几乎不改变输出分布，从而提供可证明、可组合的隐私保证（ε-与(ε, δ)-差分隐私）；系统介绍了Laplace机制、指数机制、组合定理以及差分隐私下的机器学习。 *边界*：理论教材；隐私预算ε的选择与实用性之间的权衡需要结合具体应用，不给出位置数据特有的处理方法。
- **Elwood (2006)** Critical Issues in Participatory GIS: Deconstructions, Reconstructions, and New Research Directions. 梳理参与式 GIS 的三个批判性议题：参与由谁定义、如何被结构化，技术门槛与知识不对等如何影响参与，以及 PGIS 如何被用来强化或挑战既有的权力关系；主张把 PGIS 放回政治与制度情境中考察。 *边界*：综述止于 2000 年代中期；Web 2.0 与移动端之后的参与式制图未涉及。要点据通识，未核全文。
- **Keßler & McKenzie (2018)** A geoprivacy manifesto. 宣言式文章，主张地理隐私应成为GIScience的核心议题：位置数据高度敏感且难以真正匿名化，而法律保护和行业实践都跟不上；作者呼吁研究者重视位置数据的采集、共享和使用中的伦理，把隐私保护纳入GIS教育与系统设计。 *边界*：观点性文章，不提供具体的技术方案；要点据通识，未核全文。
- **Kwan (2002)** Feminist Visualization: Re-envisioning GIS as a Method in Feminist Geographic Research. 提出“女性主义可视化”：回应女性主义对GIS的批判，主张不必放弃GIS，而可以把它用于表达个体的、日常的、具身的空间经验；文章用三维GIS可视化个体活动空间（结合活动日志与情绪）的案例，说明GIS既能服务权力，也能成为呈现边缘群体经验的工具。 *边界*：方法论文章，案例规模有限；不能推广为对所有GIS实践的辩护。
- **Rocher et al. (2019)** Estimating the success of re-identifications in incomplete datasets using generative models. 用生成模型估计在包含人口学属性的不完整数据集中对个体重识别的成功率：以美国人口数据为例，只需15个人口学属性就能唯一重识别99.98%的美国人；即使数据严重不完整（大量缺失），重识别风险依然很高，说明基于“数据已足够稀疏”的匿名化假设不成立。 *边界*：针对人口统计数据中的准标识符，不涉及轨迹和位置数据；结论依赖于属性在人群中的分布。
- **Sieber (2006)** Public Participation Geographic Information Systems: A Literature Review and Framework. 综述公众参与GIS（PPGIS）的文献并提出分析框架：PPGIS试图把GIS从专家工具变为公众参与空间决策的工具；Sieber指出PPGIS既有政府主导的制度化参与，也有自下而上的草根实践，并梳理了其中的张力——参与由谁定义、谁被排除在外、技术与知识的不对等，以及参与是否真正影响决策。 *边界*：2006年的综述，早于众包与社交媒体时代的VGI；框架是描述性的，不提供参与效果评估的方法。
- **Sweeney (2002)** k-anonymity: A model for protecting privacy. 提出k-匿名模型：通过泛化和抑制处理，使数据集中每条记录在准标识符（如邮编、生日、性别）上至少与另外k−1条记录相同，从而个体不能被唯一识别；论文给出了k-匿名表的形式化定义、实现算法以及判断泛化是否“最小”的标准。 *边界*：k-匿名不能防止同质攻击和背景知识攻击（后续有l-多样性、t-接近等扩展）；对高维、稀疏的轨迹数据基本不适用。

## 移动性与轨迹

- **Andrienko et al. (2011)** A conceptual framework and taxonomy of techniques for analyzing movement. 给出分析移动数据的通用框架和分类法：从分析问题（如典型模式、异常、相互作用、扩散）出发，而不是从技术出发，把现有方法归入不同的问题类别；提醒研究者先问要回答什么问题，再选聚类、分类或可视化方法。 *边界*：框架性综述，不涉及深度学习方法。要点据通识，未核全文。
- **Barbosa et al. (2018)** Human mobility: Models and applications. 综述人类移动的统计规律与模型：个体移动呈现高度规律性（探索与回归两种模式、反复回访常去地点），行程距离具有重尾分布且存在个体间差异；文章梳理了重力模型、辐射模型、探索—优先访问模型等，并讨论这些规律在交通、流行病传播和城市规划中的应用。 *边界*：综述；所依据的数据多来自手机和GPS记录，存在采样与测量偏差。
- **Dodge et al. (2008)** Towards a taxonomy of movement patterns. 从移动分析的实际问题出发提出移动模式的分类法：按移动对象自身的行为（单个对象在局部或全局范围内的移动、多个对象同时移动等）组织成层级分类，作为讨论和比较移动分析方法时的共同词汇。 *边界*：概念性分类，不涉及具体的挖掘算法。要点据通识，未核全文。
- **Geurs & van Wee (2004)** Accessibility evaluation of land-use and transport strategies: review and research directions. 综述可达性的概念与测度：可达性由土地利用（机会的空间分布）、交通（出行时间/成本）、时间（机会的开放时间和个人时间预算）和个人（能力、需求）四个部分决定；现有的基础设施、区位、个人和效用四类测度各只强调其中一部分，评估土地使用与交通战略时应根据目的选择测度并说明其局限。 *边界*：综述；没有唯一“正确”的可达性指标，选择取决于评估目的。
- **González et al. (2008)** Understanding individual human mobility patterns. 分析十万匿名手机用户半年的记录，发现个体移动距离服从截断的幂律、个体之间高度异质，并可由带探索倾向与偏好返回的随机模型再现；人类移动因此比随机游走更可预测。 *边界*：基于单一运营商的手机数据，距离按基站位置估算。
- **Hägerstrand (1970)** What about people in Regional Science?. 时间地理学的奠基文献：批评区域科学只见群体不见个人，主张追踪个体在时间与空间中的路径；人的活动受三类约束——能力约束（能做什么）、组合约束（必须与谁、什么资源在时空上结合才能活动）和权威约束（制度与规范的限制），个体一天中可行的活动路径因此非常有限。 *边界*：概念框架而非定量模型；当时未考虑信息通信技术带来的“虚拟共存”，对远程活动的适用性需要扩展。要点据通识，未核全文。
- **Hansen (1959)** How Accessibility Shapes Land Use. 提出把可达性作为土地利用模型的核心变量：一个区位被开发的程度取决于它相对于城市其他部分的可达性，而可达性可以用各区位的机会规模按出行时间衰减加权来度量（即重力模型的形式）；用都市区的数据说明可达性如何塑造居住与商业分布。 *边界*：概念与实证都较粗略；后续的城市经济学与交通模型对其作了大量修正。要点据通识，未核全文。
- **Kwan (1999)** Gender and individual access to urban opportunities: A study using space–time measures. 用个体活动日志和GIS中的时空测度研究性别与城市机会可达性的关系：基于美国哥伦布市的数据发现，女性因家庭责任在时间上受更多约束，日常活动空间更小、可达机会更少；并论证基于个体时空约束的可达性度量能揭示传统的基于分区的度量所看不到的差异。 *边界*：单一城市、特定年份的样本；结论不能直接外推到其他文化和交通环境。要点据通识，未核全文。
- **Miller (1991)** Modelling accessibility using space-time prism concepts within geographical information systems. 把时间地理学的时空棱镜引入GIS以测量可达性：个体在给定起点、终点和时间预算下所能到达的机会集合（可行机会集）才是其真实的可达性，Miller给出了在网络中以棱镜约束计算这一集合的方法，使个体层面的可达性可以被操作化。 *边界*：假设旅行时间固定、网络已知；不涉及实时交通与个体偏好。
- **Miller (2005)** A Measurement Theory for Time Geography. 为时间地理学建立测度论基础：把时空棱镜、可行路径与可达机会表述为形式对象，讨论在连续与离散、平面与网络环境下如何定义和计算，为个体层面的时空可达性分析提供统一框架。 *边界*：理论性文章，不涉及具体软件实现。要点据通识，未核全文。
- **Simini et al. (2012)** A universal model for mobility and migration patterns. 提出辐射模型预测地点间的人口流动：只输入各地人口分布，不需要拟合参数——从某地出发的人会被离它最近、且比它“更有吸引力”的机会截留，因此两地间的流量取决于两地之间的人口分布；在美国的通勤和迁移数据上，它与观测的吻合度优于需要拟合的重力模型，并能再现长距离流动。 *边界*：模型不含距离衰减、收入差异和交通成本等显式因素，后续有大量扩展；验证基于美国数据。
- **Song et al. (2010)** Limits of Predictability in Human Mobility. 分析1000万匿名手机用户的长时段记录，发现个体移动高度规律：用户大部分时间在少数几个常去地点之间往返，用信息论度量出的移动可预测性上限平均约93%，且与出行距离、人口密度、性别、年龄等基本无关。 *边界*：可预测性是群体层面的统计上限，不等于能准确预测每个人的具体位置；数据为基站级的手机用户记录，对其他人群和传感器不一定适用。

## 空间统计与不确定性

- **Anselin (1995)** Local indicators of spatial association—LISA. 提出局部空间关联指标（LISA）：每个位置的局部统计量衡量该单元与其邻居的关联程度，局部统计量之和与全局指标（如全局Moran's I）成比例；由此可以画出局部聚集图、识别热点/冷点与空间离群值，并给出条件随机化下的显著性检验。 *边界*：局部指标之间相互相关且涉及大量检验，显著性容易被高估，需要多重检验校正和谨慎解释；结果依赖空间权重与尺度（MAUP）。
- **Anselin (2010)** Thirty years of spatial econometrics. 以个人视角回顾空间计量经济学三十年：它已从边缘进入应用计量经济学与社会科学方法论的主流，经历前提条件、起飞与成熟三个阶段；其核心议题始终是在回归框架中处理空间依赖（如空间滞后与空间误差模型）和空间异质性，并发展相应的设定检验、空间权重矩阵与软件工具。 *边界*：学科史式的个人回顾，不是方法教程；不能用来引用具体估计量或检验的细节。
- **Brunsdon et al. (1996)** Geographically Weighted Regression: A Method for Exploring Spatial Nonstationarity. 地理加权回归（GWR）允许回归系数随空间位置变化：在每个位置用按距离加权的局部样本单独估计参数，从而探测并建模空间非平稳性（变量间关系在空间上不一致），而不是假设一组全局系数处处成立。 *边界*：局部系数之间存在相关与多重检验问题，带宽选择影响结果；属于探索性方法，不提供因果解释，对共线性和外推敏感。
- **Case et al. (1993)** Budget spillovers and fiscal policy interdependence. 用美国各州的数据发现一个州政府的支出会显著影响邻近州的支出，即使控制了收入、人口等共同因素；这是“结果相互依赖”（策略性交互）的经典经验证据，促使空间计量把邻居的结果直接放进模型。 *边界*：以美国州级财政数据为例；作者用空间权重刻画“邻近”，权重的选择会影响估计。要点据通识，未核全文。
- **Congalton (1991)** A review of assessing the accuracy of classifications of remotely sensed data. 综述遥感分类结果的精度评估：主张用概率抽样的参考数据构建误差矩阵，报告总体精度、生产者精度与用户精度，并用 Kappa 一类指标考虑偶然一致性；精度评估必须与分类目的相匹配。 *边界*：1991 年的综述；抽样与面积估计方法后来被 Olofsson 等修正。要点据通识，未核全文。
- **Cressie (1993)** Statistics for Spatial Data. 空间统计的权威教材：把空间数据分为三大类——连续空间上的点参考数据（地统计）、区域/格数据（lattice）和点模式，并分别为其建立基于随机过程/随机场的统计模型（变异函数与克里金、马尔可夫随机场与CAR/SAR模型、点过程），统一在“空间统计”的框架之下。 *边界*：教科书（1993年修订版）；不涉及机器学习与时空数据的后续发展。
- **Fotheringham & Wong (1991)** The Modifiable Areal Unit Problem in Multivariate Statistical Analysis. 用模拟与真实数据展示可塑性面积单元问题（MAUP）在多变量分析中的表现：改变区域的划分方式（分区效应）或聚合的尺度（尺度效应），相关系数和回归参数等会大幅变动，甚至改变符号；相比之下，单变量的汇总统计量对聚合方式不那么敏感。 *边界*：基于特定数据与尺度组合的实证，不能用来量化某项具体研究的MAUP偏差大小。
- **Geary (1954)** The Contiguity Ratio and Statistical Mapping. 提出 Geary's C：用相邻位置取值之差的加权平均衡量空间自相关，取值小于 1 为正相关、大于 1 为负相关；与 Moran's I 互补，对局部差异更敏感。 *边界*：全局统计量，依赖空间权重的定义；只描述关联，不解释成因。要点据通识，未核全文。
- **Getis & Ord (1992)** The Analysis of Spatial Association by Use of Distance Statistics. 提出 Gi 与 Gi* 统计量：对每个位置检验其邻域内的取值是否显著高于或低于全局均值，从而定位热点与冷点；与 Moran's I 这类全局统计量互补，是热点分析的标准工具。 *边界*：需要设定距离阈值与空间权重；局部统计量之间相互相关，显著性要谨慎解释。
- **Gibbons & Overman (2012)** Mostly pointless spatial econometrics?. 对空间计量提出尖锐批评：空间滞后模型里“邻居的结果影响自己”在多数应用中缺乏可信的识别策略，空间权重矩阵带有任意性，报告的间接效应往往没有政策含义；主张优先使用有明确识别策略的常规计量方法，把空间相关当作需要解释的模式而不是直接套模型。 *边界*：立场性争论文章；针对的是应用微观计量中的空间滞后设定，不是否定对空间数据的描述性分析。要点据通识，未核全文。
- **Heuvelink (1998)** Error propagation in environmental modelling with GIS. 系统论述GIS与环境建模中的误差传播：输入数据的不确定性可以用（随机场形式的）误差模型刻画，经过空间操作和模型运算后传递到输出，可用泰勒级数近似或蒙特卡洛模拟来量化；结果对模型运算的非线性和输入误差的空间自相关结构高度敏感。 *边界*：1998年专著，侧重连续型数值误差与确定性环境模型；不涉及分类不确定性、深度学习模型或更新的时空误差方法。
- **LeSage & Pace (2009)** Introduction to Spatial Econometrics. 空间计量经济学的系统教材：从空间权重矩阵出发介绍空间滞后、空间误差与空间杜宾模型的设定与估计，强调系数要分解为直接效应与间接（溢出）效应来解释，不能按普通回归的方式读。 *边界*：教材；以截面数据为主。要点据通识，未核全文。
- **Levin (1992)** The problem of pattern and scale in ecology: The Robert H. MacArthur Award Lecture. 生态学的核心问题是格局与尺度：观察到的格局取决于观察尺度，没有一个“正确”的尺度，不同机制在不同尺度上起作用并向其他尺度传递；要实现预测与理解，关键在于显式地处理尺度与跨尺度转换。 *边界*：面向生态学的论述，结论是概念性的；不提供具体的尺度选择或升尺度方法。
- **Moran (1950)** Notes on Continuous Stochastic Phenomena. 引入Moran's I：把变量值与其空间加权邻居值的乘积标准化，得到对“相近取值是否相似”的整体度量，并给出零假设下的期望与方差，成为检验空间自相关的标准统计量。 *边界*：需要预先定义空间权重矩阵，结果对权重定义和尺度敏感；只是描述性/检验性统计量，不解释空间依赖的成因。
- **Olofsson et al. (2014)** Good practices for estimating area and assessing accuracy of land change. 给出土地变化面积估计与精度评估的“良好实践”：用概率抽样（推荐分层随机抽样）获取参考数据，以混淆矩阵为基础、按各层地图面积加权估计用户精度、生产者精度与总体精度，并用误差调整得到无偏的面积估计和置信区间；强调参考数据的时空一致性、类别定义和协方差处理。 *边界*：面向基于样本的精度评估与面积估计；不适用于没有良好抽样设计的便利样本；参考数据本身的质量是前提。
- **Openshaw (1984)** The modifiable areal unit problem. 系统阐述可塑性面积单元问题：绝大多数地理统计单元（普查区、网格、行政区）并非“自然”单元，而是可任意划分的，因此基于聚合数据的分析结果同时依赖单元的大小（尺度效应）和划分方式（分区效应）；Openshaw主张分析者必须检验结论对聚合方式的敏感性，而不能把任一划分下的结果当作唯一答案。 *边界*：1984年专著，其建议偏重统计上的敏感性分析；对基于个体（非聚合）数据的分析不适用。出版记录标为1983，通行引用为1984。
- **Robinson (1950)** Ecological Correlations and the Behavior of Individuals. 生态相关（基于群体聚合数据计算的相关，如各州的移民比例与文盲率）在数值上通常远高于基于个体数据的相关，因为聚合抹去了个体差异；因此不能把群体层面的相关当作个体层面关系的证据（生态学谬误）。 *边界*：讨论的是相关的量级差异；生态相关本身有其群体层面的意义，问题只在于跨层级推断。
- **Stehman & Foody (2019)** Key issues in rigorous accuracy assessment of land cover products. 总结土地覆盖产品精度评估的现状与良好实践：精度评估由抽样设计、响应设计和分析三部分构成——参考数据必须高质量、抽样必须是概率抽样、混淆矩阵及其派生指标要正确估计并报告置信区间；要针对产品用途区分地图层面与局部层面的精度，并处理空间自相关、混合像元与类别不平衡等问题。 *边界*：综述性文章，不提供具体软件实现；许多“良好实践”在历史产品中并未被遵循。

## 众源地理数据与知识

- **Barron et al. (2014)** A Comprehensive Framework for Intrinsic OpenStreetMap Quality Analysis. 提出不依赖参考数据集的“内在质量”评估框架：只用OSM数据自身的历史（版本数、编辑次数、贡献者数量、标签完整性等）构造25个以上的方法和指标，从而在没有权威数据可比的情况下也能对任意地区的OSM质量做出近似判断。 *边界*：内在指标只是质量的间接代理，与真实精度的关系需要校验；框架针对OSM的数据模型。
- **Boeing (2017)** OSMnx: New methods for acquiring, constructing, analyzing, and visualizing complex street networks. OSMnx是一个Python库：从OpenStreetMap下载任意地区的街道网络（以及建筑、兴趣点等其他要素），投影并拓扑校正为图模型，简化路网，计算路口密度、街区长度、方向熵等形态指标并可视化；使大规模、可复现的街道网络研究变得简单。 *边界*：工具论文；结果依赖OSM数据质量和网络简化的设定，简化会改变部分统计量。
- **Fonseca et al. (2002)** Using Ontologies for Integrated Geographic Information Systems. 提出本体驱动的GIS架构（ODGIS）：把本体作为系统的组成部分（像数据库一样），不同层级和不同领域的本体各自描述一类信息社群的概念化，用户通过浏览本体了解系统中的知识，不同来源的地理信息（如遥感影像与矢量GIS数据）据此在语义层面上集成，而不依赖具体的表示形式。 *边界*：架构设想性的论文，实现案例有限；不涉及后续的机器学习方法。
- **Girres & Touya (2010)** Quality Assessment of the French OpenStreetMap Dataset. 以法国 OSM 数据为例做外在质量评估：与官方数据对比，考察完整性、位置精度、属性精度、逻辑一致性等维度，发现 OSM 几何精度尚可，但完整性因地区与要素类型差异很大，属性质量参差。 *边界*：针对 2009–2010 年前后的法国数据与当时的 OSM。要点据通识，未核全文。
- **Goodchild (2007)** Citizens as sensors: the world of volunteered geography. 提出“公民作为传感器”的视角：普通人借助带GPS和联网的设备，能够自发地创建、汇编和分发地理信息（志愿地理信息，VGI），这是对由权威机构垄断的地理信息生产方式的重大转变；VGI既有独特的价值（局部知识、现势性、覆盖广），也带来质量、覆盖不均和制度上的挑战。 *边界*：评论性/纲领性文章，不含质量评估的实证。
- **Goodchild & Li (2012)** Assuring the quality of volunteered geographic information. 讨论VGI的质量保证问题：沿袭官方地理信息的质量维度（位置精度、属性精度、完整性、逻辑一致性、现势性等），提出三条路径——与权威数据对比、依靠贡献者社群的同行评审与声誉机制、以及从贡献者的行为模式推断数据质量。 *边界*：概念性讨论；要点据摘要与通识，未核全文。
- **Gruber (1993)** A translation approach to portable ontology specifications. 本体工程的早期方法论文献：提出“本体是对概念化的明确规格说明”这一定义，并主张用与具体表示语言无关的方式设计本体，再翻译到Ontolingua、一阶逻辑等实现语言，以保证本体可以复用和移植。这是后来地理本体与地理语义研究的基础。 *边界*：面向知识工程的一般方法论，不涉及地理信息的特殊性问题。
- **Haklay (2010)** How good is volunteered geographical information? A comparative study of OpenStreetMap and Ordnance Survey datasets. 第一份对VGI质量的系统实证：以英格兰为例把OpenStreetMap与英国地形测量局（OS）的数据集比较，发现OSM的位置精度较高（平均与OS记录相差约6米），机动车道对象约80%重合，但完整性差异很大——四年内仅覆盖英格兰约29%，城市远好于乡村。 *边界*：基于2008年前后的英格兰数据，OSM此后已大幅完善；结论只针对被比较的道路等要素。
- **Han et al. (2025)** Research on multiscale OpenStreetMap in China: data quality assessment with EWM-TOPSIS and GDP modeling. 用 EWM-TOPSIS 评估 2014–2020 年中国多尺度 OSM 数据质量：全国尺度质量先升后降再趋稳，省、市尺度差异显著并受人口与地理环境影响；评价指标含路网长度完整性、道路名称属性完整度、POI 名称属性完整度、POI 更新频率等。 *边界*：评价指标与权重是作者构建的；数据到 2020 年为止，不保证今天仍相同。
- **Kuhn (2005)** Geospatial Semantics: Why, of What, and How?. 论述地理空间语义的三个基本问题：为什么需要（不同学科和社群对同一地理概念的理解不同，需要语义互操作）、关于什么（语义的对象是人头脑中的概念化，而非数据本身）、以及如何做（通过本体、概念体系和与自然语言的联系）；主张从日常语言和人类认知出发为地理信息建立语义。 *边界*：概念性综述，没有给出可操作的工程标准；要点据通识，未核全文。
- **Zhang et al. (2015)** Density and diversity of OpenStreetMap road networks in China. 用 2014 年 5 月中国 OSM 路网分析 340 个地级市的道路密度与类型多样性：东部整体较高、中部差异明显、西部路网密度低；道路多样性的空间格局在沿边、沿海与核心内陆城市较高，并讨论了 OSM 信息采集机制。 *边界*：只反映 2014 年 5 月的 OSM 路网；分析的是密度与类型多样性，不是与权威路网的完整性对比。
- **Zheng & Zheng (2014)** Assessing the Completeness and Positional Accuracy of OpenStreetMap in China. 首次评估中国 OSM 数据质量：以百度地图为参照比较完整性与位置精度，2011–2013 年间全国超过 94% 的区域是要素很少或没有的“不完整区域”，北京、上海最完整；约 71% 的 OSM 数据比百度简略，平均约 66% 的数据准确。 *边界*：数据为 2011–2013 年，此后中国 OSM 已有增长；参照是百度数据而非权威测绘数据；不能把 94% 当今天的现状。

## 时空预测与城市计算

- **Batty (2013)** The New Science of Cities. 主张城市科学要以网络和流而不是位置为中心：城市是由人的相互作用构成的系统，形态、规模与标度都源于这些相互作用，距离、密度和通达性等测度必须围绕流与连接来定义；为城市计算提供了“关系比位置更根本”的理论视角。 *边界*：理论性专著，不涉及具体预测模型；案例多来自西方城市。
- **Jin et al. (2024)** Spatio-Temporal Graph Neural Networks for Predictive Learning in Urban Computing: A Survey. 综述面向城市计算预测任务的时空图神经网络（STGNN）：梳理时空图数据的构造方法和主流架构（图神经网络与各种时间学习模块的组合），按交通、环境、气候、公共安全、医疗等应用领域整理具体预测任务，并讨论可解释性、可扩展性、不确定性等挑战。 *边界*：综述，不提供统一基准；不同论文的数据集划分和预处理不一致，所引性能数字不可直接比较。
- **Li et al. (2017)** Diffusion Convolutional Recurrent Neural Network: Data-Driven Traffic Forecasting. DCRNN把交通预测建模为有向图上的扩散过程：用双向随机游走定义的扩散图卷积捕捉空间依赖，用带计划采样的序列到序列编码器—解码器捕捉时间依赖；在洛杉矶公路和湾区高速公路两个真实数据集上优于多种基线。 *边界*：需要预定义的路网图，长期预测精度会衰减，对事件等外生因素建模有限；以arXiv版注册（ICLR 2018）。
- **Wu et al. (2019)** Graph WaveNet for Deep Spatial-Temporal Graph Modeling. 把图卷积与一维扩张因果卷积结合用于交通预测：用自适应邻接矩阵让模型自己学习节点间的隐含依赖，不依赖预先给定的图，并用扩张卷积捕捉长时依赖。 *边界*：以北京与加州 PeMS 交通数据评测；学到的邻接矩阵可解释性有限。要点据通识，未核全文。
- **Yu et al. (2018)** Spatio-Temporal Graph Convolutional Networks: A Deep Learning Framework for Traffic Forecasting. STGCN完全由时空卷积块构成——交替的图卷积捕捉空间依赖、门控时间卷积捕捉时间依赖——不使用循环单元，因此参数更少、训练更快；在多个真实交通数据集上持续优于当时的基线。 *边界*：需要给定的图结构；对长时依赖和突发事件的处理有限。
- **Yuan et al. (2012)** Discovering regions of different functions in a city using human mobility and POIs. 提出从人的移动和POI中自动发现城市中功能不同的区域：把城市划分为区域后，同时利用区域内的POI分布和区域之间的人流（出租车轨迹），把区域嵌入到一个低维“功能空间”并聚类，从而给区域赋予住宅、商业、教育等功能标签；在北京的数据上得到验证。 *边界*：基于单一城市（北京）的出租车与POI数据；功能划分依赖预设的区域粒度。
- **Zhang et al. (2017)** Deep Spatio-Temporal Residual Networks for Citywide Crowd Flows Prediction. ST-ResNet用残差卷积网络端到端预测城市每个区域下一时段的进出人流：分别用级联卷积建模时间上的邻近性、周期性和趋势性依赖，动态聚合三者的结果，并融合天气、节假日等外部因素；在北京出租车和自行车两种真实数据上优于当时的方法。 *边界*：预测的是按区域聚合的流量，不是个体轨迹；依赖大量历史数据，对突发事件和极端情况的建模有限。
- **Zheng (2015)** Trajectory Data Mining: An Overview. 综述轨迹数据挖掘的整体框架：从GPS轨迹中先推断停留点/停留区域，再围绕轨迹做模式挖掘（聚类、同行、频繁路径）、分类、异常检测和序列模式挖掘，最终服务于基于位置的社会网络、智能交通和城市规划等应用。 *边界*：综述止于2015年，对深度序列模型覆盖有限；要点据通识，未核全文。
- **Zheng et al. (2014)** Urban Computing: Concepts, Methodologies, and Applications. 城市计算的奠基性综述：把城市计算定义为用城市中无处不在的感知数据（交通流、手机、环境监测等）解决交通、环境、能耗和城市规划等城市问题的过程，提出从感知、数据管理、分析到应用服务的分层框架，并强调跨领域的数据融合是难点。 *边界*：框架性综述，不涉及具体预测模型的性能；要点据通识，未核全文。

## 地理大模型与推理

- **Bhandari et al. (2023)** Are Large Language Models Geospatially Knowledgeable?. 从三方面检验自回归大语言模型的地理能力：探测其记忆的地理坐标、用地理介词测试其地理感知、用多维尺度分析检验其根据城市间距离推断位置的空间推理；结果表明要把文本中的地理信息综合成可用的地理知识，不仅需要更大的模型，也需要更“聪明”的模型。 *边界*：短篇实验论文，评测基于提示；结论随模型更新而变化。
- **Brown et al. (2020)** Language Models are Few-Shot Learners. 展示超大规模语言模型无需微调即可通过上下文学习完成翻译、问答、填空等任务，性能随规模持续提升，部分任务上接近微调模型；确立了“规模带来通用少样本能力”的范式。 *边界*：复杂推理任务上仍然较弱；模型未开源，结果难以独立复现。要点据通识，未核全文。
- **Gurnee & Tegmark (2023)** Language Models Represent Space and Time. 通过分析Llama-2系列模型的内部表征发现，大语言模型学到了关于真实世界空间和时间的线性表征：在世界、美国、纽约市三个空间尺度和三个时间数据集上都能线性解码出地点的经纬度和事件的时间，这种表征对提示变化稳健并在不同实体类型间统一，还存在单独编码空间坐标的“空间神经元”。 *边界*：以arXiv版注册；分析限于Llama-2系列和线性探针方法；存在线性表征不等于模型能可靠地做空间推理。
- **Janowicz et al. (2020)** GeoAI: spatially explicit artificial intelligence techniques for geographic knowledge discovery and beyond. 把GeoAI定义为“空间显式”的人工智能技术：模型必须在问题定义和结构中显式体现空间依赖、空间异质性和尺度，而不是把空间数据当作普通表格喂给现成模型；文章讨论GeoAI在地理知识发现中的前景以及可解释性、数据偏差等挑战。 *边界*：期刊专栏的纲领性短文，提出研究议程而非实证结论。
- **Ji et al. (2025)** Foundation models for geospatial reasoning: assessing the capabilities of large language models in understanding geometries and topological spatial relations. 评估大语言模型（GPT-3.5、GPT-4、DeepSeek-R1等）对矢量几何及其拓扑空间关系的理解：以WKT表示把几何送入模型，比较几何嵌入、提示工程和日常语言三种方式；识别两个几何间拓扑关系的平均准确率刚超过0.6，GPT-4少样本提示最高约0.66——说明基础模型可以做部分空间推理，但远未达到可靠程度。 *边界*：限于拓扑关系识别任务和特定模型版本；不能推广为对所有空间推理能力的评估。
- **Kuckreja et al. (2024)** GeoChat: Grounded large vision-language model for remote sensing. GeoChat是面向遥感的视觉—语言大模型：通用VLM在遥感影像上会给出不准确或编造的回答，作者用自行生成的遥感多任务指令数据集微调，使模型能进行图像级和区域级的对话、场景理解和视觉问答，并能在回答中用空间坐标定位对象。 *边界*：基于LLaVA架构和有限的高分辨率光学影像数据；对多光谱、SAR和多时相数据不支持。
- **Li (2020)** GeoAI: Where machine learning and big data converge in GIScience. 把GeoAI定位为数据密集型GIScience的新兴空间分析框架：利用机器学习与高性能计算实现地理大数据的可扩展处理与智能分析；提出GeoAI的“三支柱”观点和两条方法论线索——数据驱动与知识驱动——并指出两者结合是发展方向。 *边界*：概述性文章，不提供具体方法细节；要点据摘要，未核全文。
- **Mai et al. (2024)** On the Opportunities and Challenges of Foundation Models for GeoAI (Vision Paper). 愿景论文：评估现有基础模型在七个地理空间任务（地理语义、健康地理、城市地理、遥感等）上的表现，发现通用大模型在纯文本任务（地名识别、位置描述识别、时间序列预测等）上零/少样本就能超过专门训练的模型，但在涉及多种数据模态（如POI、栅格）的任务上明显不足；据此论证需要面向地理空间的多模态基础模型。 *边界*：愿景论文，评测任务有限；结论随基础模型快速迭代而变化。
- **Manvi et al. (2024)** Large Language Models are Geographically Biased. 把“地理偏差”定义为大语言模型在地理空间预测中的系统性误差：LLM 能做出与真值强单调相关的零样本地理评分（Spearman 相关最高约 0.89），但在吸引力、道德、智力等主观话题上给社会经济条件较差的地区（如非洲大部分地区）打的分系统性偏低；作者提出偏差分数来量化这一点，不同模型之间偏差程度差异显著。 *边界*：评估基于模型的评分输出，反映的是训练语料的偏见；偏差分数的定义带有作者的规范性判断。
- **Manvi et al. (2023)** GeoLLM: Extracting Geospatial Knowledge from Large Language Models. GeoLLM表明大语言模型内部蕴含可用于地理预测的知识：只用经纬度直接提问效果很差，但把该点附近的OpenStreetMap兴趣点等辅助地理信息写进提示，让LLM生成描述再抽取特征，就能预测人口密度、经济生计等指标，相比最近邻和只用提示信息的基线提升约70%，并达到或超过基于卫星影像的方法。 *边界*：以arXiv版注册（ICLR 2024）；LLM可能“记得”训练数据中的统计值，评估并非完全独立；不能当作独立测量替代实地数据。
- **Vaswani et al. (2017)** Attention Is All You Need. 提出Transformer：完全依靠缩放点积注意力和多头注意力建模序列中任意位置之间的依赖，抛弃循环与卷积，配合位置编码，可高度并行训练；在WMT 2014英德、英法翻译上达到当时最优且训练成本更低，成为此后几乎所有语言模型、视觉Transformer和遥感/地理基础模型的底层架构。 *边界*：面向机器翻译；没有针对空间数据的特殊结构（如球面几何、多尺度），地理应用需要专门的位置编码与多模态融合。

## 空间机器学习

- **Breiman (2001)** Random Forests. 随机森林通过对训练样本做bootstrap、并在每个节点只从随机子集中选特征来构建大量去相关的决策树再聚合，是一种稳定的非参数预测方法；Breiman同时给出袋外误差估计和变量重要性，并倡导以预测精度为目标的“算法建模”文化。 *边界*：面向独立同分布数据；没有考虑空间依赖、空间外推与空间交叉验证；变量重要性不能当作因果效应。
- **Elith et al. (2008)** A working guide to boosted regression trees. 把梯度提升树作为生态学的通用方法介绍：用逐步拟合残差的小树集成拟合复杂的非线性关系，用交叉验证确定树数、学习率与树深，并给出变量重要性、偏依赖图等解释工具，与随机森林、GAM 做了比较。 *边界*：生态学教程性质；不讨论空间自相关与空间交叉验证。要点据通识，未核全文。
- **Hengl et al. (2018)** Random forest as a generic framework for predictive modeling of spatial and spatio-temporal variables. 提出RFsp框架：用随机森林做空间预测时，把到观测点的缓冲距离作为解释变量，从而把地理邻近效应（空间自相关）显式纳入模型；在数值、二值、多类别和时空变量的示例中，RFsp的交叉验证精度与不同版本的克里金相当且无偏，并且更容易加入其他协变量。 *边界*：基于示例数据集的比较；缓冲距离变量在训练区之外会失效，仍有外推问题；若交叉验证残差仍有空间自相关，说明预测可能有偏。
- **Kapoor & Narayanan (2023)** Leakage and the reproducibility crisis in machine-learning-based science. 对17个学科中由数据泄漏导致的可复现性问题做了系统调查：泄漏的形式包括在划分数据前对全部数据做预处理或特征选择、训练集与测试集没有干净分离、重复样本、时间与分组泄漏等；对相关案例的复现显示，修正泄漏后报告的性能普遍大幅下降。作者给出了识别泄漏的检查清单。 *边界*：元科学调查，以被举报的案例为主，不能据此估计所有文献中泄漏的比例。
- **Kipf & Welling (2016)** Semi-Supervised Classification with Graph Convolutional Networks. 图卷积网络（GCN）用邻接矩阵的归一化形式对节点特征做逐层传播，得到一阶近似的谱图卷积，在图结构数据上做半监督节点分类：只标注少量节点就能利用整个图的结构；是后续时空图神经网络（如交通预测模型）的基础组件。 *边界*：原始模型是转导式的，依赖固定的图和节点集；本身不包含地理或空间概念，空间关系需要由使用者通过图的构造引入。
- **Meyer & Pebesma (2021)** Predicting into unknown space? Estimating the area of applicability of spatial prediction models. 提出“适用区域”（AOA）：机器学习只能可靠地应用于与训练数据相似的预测变量组合，所以用预测变量空间中到训练数据的最小距离（按变量重要性加权）构造相异指数，超过交叉验证中训练点之间的阈值就视为外推。制图时应同时报告AOA，把不可信的外推区域从地图中区分出来。 *边界*：阈值基于预测变量空间，不能发现“变量相似但地理情境不同”导致的失效；结果依赖特征选择与重要性度量。
- **Meyer & Pebesma (2022)** Machine learning-based global maps of ecological variables and the challenge of assessing them. 针对机器学习生成的全球生态变量地图，检视其数据与方法并讨论预测值的质量能否在全球和局部尺度上被评估：训练与参考数据的地理偏差、随机交叉验证的高估和跨区域外推使这些地图的实际可靠性存疑；呼吁公开参考数据并用地统计/空间外推视角补充评估。 *边界*：评论性文章，针对全球制图；不针对单一研究区的小范围插值。要点据摘要与通识，未核全文。
- **Phillips et al. (2006)** Maximum entropy modeling of species geographic distributions. 提出用最大熵模型做物种分布建模：只用物种出现点（presence-only）和环境变量，在满足环境特征期望约束的分布中选熵最大的一个作为物种适宜性的估计；Maxent能处理复杂响应与变量交互，并输出每个环境变量的贡献。 *边界*：估计的是相对适宜性而不是真实概率或丰度；对采样偏差、正则化设置和背景点选择敏感，需要独立的评估数据。
- **Ploton et al. (2020)** Spatial validation reveals poor predictive performance of large-scale ecological mapping models. 用中非1180万棵树的森林清查数据训练随机森林并预测地上生物量：非空间的随机验证显示模型能解释一半以上的变异，而考虑空间自相关（在新位置验证）的方法显示预测能力几乎为零。这说明大规模制图研究中常见的随机验证会制造出虚假的高精度。 *边界*：单一案例（森林生物量）；性能下降的幅度不能直接外推到其他变量和区域。
- **Radosavljevic & Anderson (2014)** Making better Maxent models of species distributions: Complexity, overfitting and evaluation. 用模拟与真实物种分布数据比较 Maxent 的不同复杂度设置：默认设置容易过拟合（样本少、变量多时尤甚），迁移到新区域或新时期的预测因此变差；应调参降低模型复杂度并用独立数据评估，而不是只看训练区内的 AUC。 *边界*：以物种分布建模为背景；推广到其他空间预测任务需谨慎。要点据通识，未核全文。
- **Roberts et al. (2017)** Cross‐validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. 当数据有时间、空间、层级或系统发育结构时，普通随机交叉验证会因训练点与测试点过于相似而系统性高估预测能力；应使用保留结构的交叉验证（空间分块、按环境距离分块、留一站点、时间前推等），并让验证方案对应模型的实际用途（插值还是外推）。 *边界*：分块大小没有唯一标准，要依据自相关范围和预测目标确定；结构化CV与随机CV回答的是不同问题，两者的分数不能直接比较。
- **Rolf et al. (2024)** Mission critical – satellite data is a distinct modality in machine learning. 立场论文：卫星数据是机器学习中一种独特的模态，而不是自然图像的一个应用领域——它多光谱、多时相、多传感器，标注昂贵且分布有偏，决策场景（农业、灾害、气候）风险高；直接套用为自然图像设计的模型、基准和评估方法会出问题，需要围绕卫星数据的特性建立专门的研究议程。 *边界*：立场论文，提出议程而非实证结论；论断限于卫星/地球观测数据，不适用于街景影像。
- **Wadoux et al. (2021)** Spatial cross-validation is not the right way to evaluate map accuracy. 反对把空间交叉验证当作地图精度评估工具：地图精度（地图上所有位置的预测与真值的接近程度）应该用基于概率样本的设计基准推断来估计，而空间CV估计的是模型对未采样位置的外推误差，其期望随样本的空间分布而变，用它替代概率抽样会得到有偏、不稳定的“精度”。空间CV只适用于模型的比较与选择。 *边界*：立场性/争论性文章；与Roberts、Ploton、Meyer等的观点构成一组对照，应并列引用，不能单独引用来否定空间CV。要点据摘要与通识，未核全文。

## 应用与实务

- **Burke et al. (2021)** Using satellite imagery to understand and promote sustainable development. 综述卫星影像与机器学习结合在可持续发展中的应用与前景：从影像中学到的指标（作物产量、贫困、人口、环境质量）能以低成本、可复现、全球覆盖的方式补充稀缺的地面数据，用于研究和管理可持续发展目标；作者讨论了测量误差、标签稀缺、跨地区泛化和公平性等挑战，并呼吁审慎评估和公开数据。 *边界*：综述/展望；许多应用仍处于研究阶段，距离政策使用还有距离。
- **Church & ReVelle (1974)** The maximal covering location problem. 提出最大覆盖选址问题（MCLP）：在设施数量（预算）给定的前提下，选择设施位置使规定距离内被覆盖的需求最大化；当资源不足以覆盖全部需求时，这是比集合覆盖更现实的模型，并给出了线性规划松弛与启发式求解方法，成为医疗、应急与公共服务选址的标准工具。 *边界*：需求集中于点、服务距离固定、无容量约束；目标只计“被覆盖”而忽略覆盖内的服务质量差异。要点据通识，未核全文。
- **Gebru et al. (2017)** Using deep learning and Google Street View to estimate the demographic makeup of neighborhoods across the United States. 用深度学习从5000万张Google街景图像中检测汽车（车型、年份、品牌），再利用汽车分布与居民特征的关联推断社区的社会经济属性：例如一个城市轿车多于皮卡，则该城市在下次大选中投票给民主党的概率约88%；用这种方法可以准确估计社区的收入、种族、教育程度和投票模式。 *边界*：反映的是美国城市的关联模式，汽车—人群的关联不一定适用于其他国家和时期；属于生态相关，不能推到个体。
- **Gorelick et al. (2017)** Google Earth Engine: Planetary-scale geospatial analysis for everyone. 介绍Google Earth Engine：把数PB的公开卫星影像和地理数据集与谷歌的并行计算能力结合，用户通过JavaScript/Python接口即可在浏览器里做全球尺度的时空分析（如森林变化、地表水动态、作物分类），大幅降低了行星尺度分析的门槛。 *边界*：平台论文，不涉及具体模型方法；依赖商业云平台生态与数据授权，长期可复现性需要注意。
- **Hakimi (1964)** Optimum Locations of Switching Centers and the Absolute Centers and Medians of a Graph. 提出网络选址的两条基本定理：使加权距离之和最小（p-中位）或最大距离最小（p-中心）的最优解总能在网络节点上找到，从而把连续的选址问题化为离散的组合问题。 *边界*：假设需求与路径确定、网络已知；不含容量约束与随机需求。要点据通识，未核全文。
- **Jean et al. (2016)** Combining satellite imagery and machine learning to predict poverty. 展示如何用白天的高分辨率卫星影像加少量调查数据预测当地的经济消费与资产：先以夜间灯光作为中间标签训练卷积神经网络提取影像特征，再用调查数据训练回归，并在国家之间迁移；在非洲五个国家，该方法解释的消费变异远高于单独使用夜间灯光。 *边界*：预测的是调查年份的家庭消费/财富指标，不是GDP；精度受调查样本和影像分辨率限制；不能解释为因果。
- **Malczewski (2006)** GIS-based multicriteria decision analysis: A survey of the literature. 综述GIS与多准则决策分析（MCDA）结合的文献：GIS-MCDA把栅格/矢量图层转化为决策准则，经过标准化、加权（如用层次分析法确定权重）和叠加规则（加权线性叠加、有序加权平均、优势关系等）合成综合评价或适宜性地图，广泛用于土地适宜性评价、选址和规划；方法选择与权重设定带有主观性。 *边界*：综述；没有“正确”的权重和决策规则，结果必须做敏感性分析。
- **Naik et al. (2017)** Computer vision uncovers predictors of physical urban change. 开发计算机视觉方法，用深度学习按外观质量给街景图像打分，量化美国五个城市社区物理环境随时间的变化；发现教育水平和人口密度能预测社区的改善，初始外观较好的社区改善更多（符合“临界点”理论），靠近市中心和宜人社区的社区改善更多（符合“入侵”理论）。 *边界*：基于美国城市和特定时间窗的街景数据；打分模型反映的是外观印象，与真实投资和居住质量不完全一致。
- **Owen & Daskin (1998)** Strategic facility location: A review. 系统综述战略层面的设施选址模型：按目标分为中位问题（最小化总/平均距离）、中心问题（最小化最大距离）和覆盖问题，再按是否有容量约束、是否考虑动态/随机/竞争环境分类，并讨论精确算法、启发式方法与实际问题之间的差距。 *边界*：1998年的综述，不涉及此后基于机器学习和大数据的选址方法。要点据通识，未核全文。
- **Stevens et al. (2015)** Disaggregating Census Data for Population Mapping Using Random Forests with Remotely-Sensed and Ancillary Data. 提出用随机森林把人口普查单元的总人口拆分到约100米网格的方法：以普查单元为训练样本，用夜间灯光、土地覆盖、建筑物、水体等协变量估计每个像元的相对人口权重，再按普查总数约束分配；经留出普查单元检验，精度优于传统的面积加权和城市生长模型等分区方法，成为WorldPop全球人口格网的基础方法。 *边界*：精度受普查数据质量和协变量分辨率限制；结果是不确定性较大的估计值，不能当作计数。
- **Toregas et al. (1971)** The Location of Emergency Service Facilities. 把应急设施（如消防站）的选址表述为等成本的集合覆盖问题：每个需求点必须被某个设施在规定时间或距离内“覆盖”，目标是设施数量最少；用线性规划求解，出现分数解时加入单一割约束，从而证明运筹学方法可以直接支撑公共服务设施的规划决策。 *边界*：假设覆盖半径固定、需求点与候选点已知、出行时间确定；不考虑排队、容量与随机需求，覆盖标准本身是政策选择。

## 遥感与地理基础模型

- **Cong et al. (2022)** SatMAE: Pre-Training Transformers for Temporal and Multi-Spectral Satellite Imagery. SatMAE把掩码自编码器预训练扩展到多光谱、多时相卫星影像：对不同光谱组和时间戳分别做嵌入，用更大的patch，并在预训练中加入时间顺序预测作为辅助任务；在fMoW等遥感基准上，微调后的表现优于ImageNet预训练和此前的遥感自监督方法。 *边界*：预训练以fMoW（中分辨率多光谱）为主；优势大小随下游任务和标注量而变化。要点据摘要与通识，未核全文。
- **Deng et al. (2009)** ImageNet: A large-scale hierarchical image database. 构建了基于 WordNet 名词层级组织、覆盖上万类别（约 2.2 万类）、含数百万张标注图像的大规模图像数据库 ImageNet，用众包平台完成标注；它及其衍生的识别竞赛确立了“大规模标注数据+统一基准竞赛”驱动进展的范式，也是遥感基础模型最常用的预训练与对照来源。 *边界*：数据库论文而非方法论文；内容是日常照片而非遥感影像，其类别分布与地理偏差不适用于遥感。
- **Hong et al. (2024)** SpectralGPT: Spectral Remote Sensing Foundation Model. SpectralGPT是面向光谱遥感影像的基础模型：用3D生成式Transformer做自监督预训练，以3D分词耦合空间与光谱、多目标重建捕捉光谱序列模式，并在约一百万幅光谱影像上渐进式训练（模型超过6亿参数）；微调后在多项下游任务上显著优于从头训练和非光谱预训练模型。 *边界*：以光学光谱数据为主；下游评估限于作者选定的任务，不等于在任意地区和传感器上可用。
- **Jakubik et al. (2023)** Foundation Models for Generalist Geospatial Artificial Intelligence. 介绍IBM与NASA合作的Prithvi：在超过1TB的HLS（Harmonized Landsat Sentinel-2）多光谱影像上预训练的Transformer基础模型，并提出高效的预训练—微调框架；微调后用于多时相云缺口填补、洪水制图、火烧迹地分割和作物分割等任务，相比随机初始化能加快收敛，并与当时最优方法相当。 *边界*：预印本；数据为30米级HLS中分辨率影像；下游任务有限，基础模型在小样本任务上的优势并不总是成立。要点据摘要，未核全文。
- **Lacoste et al. (2023)** GEO-Bench: Toward foundation models for Earth monitoring. GEO-Bench是为地球监测基础模型建立的标准化基准：从众多公开数据集中精选并统一为六个分类任务和六个分割任务，配有严谨的评测方法与汇总报告方式，并给出20个基线模型的结果，使不同遥感基础模型可以被可靠、可复现地比较。 *边界*：基准只覆盖分类与分割；在基准上的排名不等于在特定地区、特定产品上的实际可用性。
- **Mai et al. (2022)** A review of location encoding for GeoAI: methods and applications. 系统综述位置编码（location encoding）——把一个点位置映射为机器学习模型可用向量的过程：按输入和编码方式分类，从是否参数化、多尺度、保距、感知方向四个维度比较，并证明现有位置编码器可以统一在一个形式化框架下；位置编码是GeoAI中处理点、折线、多边形等空间数据的基础步骤。 *边界*：综述止于2021年前后，未覆盖之后基于卫星影像学习位置嵌入的方法；不涉及位置编码的地理可解释性。
- **Mai et al. (2020)** Multi-Scale Representation Learning for Spatial Feature Distributions using Grid Cells. Space2Vec受哺乳动物网格细胞的多尺度周期性位置表征启发，用多尺度位置编码器同时编码地点的绝对位置和空间上下文；在POI类型预测和借助地理位置的图像分类两项任务上，多尺度表征优于单尺度的网格编码和简单坐标特征。 *边界*：评估限于其两项下游任务与数据；要点据摘要，未核全文。
- **Ronneberger et al. (2015)** U-Net: Convolutional networks for biomedical image segmentation. U-Net由收缩路径与对称的扩张路径组成，通过跳跃连接把低层定位特征与上采样的高层语义特征拼接，在全卷积网络里同时获得上下文和精确的像素级定位；依靠数据增强，只用极少量标注图像就能完成端到端训练，是遥感语义分割最常借用的基础架构。 *边界*：原始工作是针对二维生物医学图像（细胞分割）；直接用于遥感需要处理多波段、多尺度与大尺寸影像，且不建模多时相信息。
- **Xiong et al. (2024)** Neural Plasticity-Inspired Multimodal Foundation Model for Earth Observation. DOFA受神经可塑性启发，用波长条件化的动态超网络让同一模型处理五种不同卫星传感器（不同空间分辨率、光谱范围与波段数）的输入；在多种模态上持续预训练后，在多项下游任务上达到当时最优，并能泛化到训练中未见过的模态。 *边界*：以arXiv预印本注册；实验规模与任务由作者选定，跨传感器的实际泛化仍需更多验证。要点据摘要，未核全文。
- **Zhu et al. (2017)** Deep Learning in Remote Sensing: A Comprehensive Review and List of Resources. 系统综述截至2017年深度学习在遥感中的应用与资源：按数据类型（高光谱、多光谱、SAR、LiDAR）和任务（场景分类、目标检测、像素级分类与变化检测等）整理数据集、网络与方法；结论是有足够标注数据时深度学习方法优势明显，而标注不足、多传感器多尺度、类内差异大等遥感特有问题仍未解决。 *边界*：综述止于2017年，不包含Transformer与基础模型；各方法的数据集与评价口径不同，不能据此比较具体方法的优劣。

## GIScience 与空间思维

- **Couclelis (1992)** People manipulate objects (but cultivate fields): Beyond the raster-vector debate in GIS. 地理现象有两类不可互相还原的基本本体——离散的、有边界的对象和连续变化的场；人的认知与日常语言天然偏对象视角，而许多地理现象本质上是场，这种错位是栅格/矢量之争及GIS表达困难的深层原因。 *边界*：概念性论述，不涉及具体数据模型的性能比较；此处为Springer LNCS会议版，同一论文更常被引用的IJGIS 6(2): 101–131版不在Crossref。
- **Egenhofer & Franzosa (1991)** Point-set topological spatial relations. 用点集拓扑的9交集模型形式化定义空间关系：两个区域各自的内部、边界、外部的两两交集是否为空，决定了它们之间的拓扑关系；对简单区域可区分出8种完备且互斥的拓扑关系，成为GIS空间关系查询与空间推理的标准框架。 *边界*：针对边界良好的简单区域；带洞多边形、线/点混合、模糊或不确定边界需要扩展模型。
- **Goodchild (1992)** Geographical information science. 地理信息科学（GIScience）是围绕地理信息的本质、而不只是GIS这个工具展开的科学领域：GIS的设计、开发与使用需要一套关于空间数据表达、获取、处理、显示与不确定性的基础理论。Goodchild把不确定性、尺度与聚合、场的表达、空间推理与认知等列为这一新学科的核心议题。 *边界*：纲领性文章，提出研究议程而非实证结论，不能用来支持任何具体技术优劣的判断。
- **Goodchild (2004)** GIScience, Geography, Form, and Process. GIS及GIScience传统上擅长表达地理世界的“形式”（位置、几何、静态形态），而地理学的核心是“过程”；GIS要真正对地理学作出贡献，必须从描述形式走向表达与模拟过程。 *边界*：立场性评论，无实证；“形式/过程”的二分是作者的概念框架，不是已被检验的分类。
- **Goodchild (2011)** Scale in GIS: An overview. 综述 GIS 中尺度的多重含义（制图比例、粒度、范围、分辨率）及其在数据获取、存储、分析与显示中的表现；尺度既是数据固有的性质也是分析时的选择，并与 MAUP 直接相关。 *边界*：综述性质；不提供尺度选择的统一标准。要点据通识，未核全文。
- **Kuhn (2012)** Core concepts of spatial information for transdisciplinary research. 主张把空间信息的核心概念（如位置、邻域、场、对象、网络、事件以及尺度、粒度、精度等）明确化、系统化，作为跨学科交流空间思维的共同词汇；这些概念比具体技术更稳定，GIS与GeoAI应用应围绕它们来组织。 *边界*：概念框架文章；概念清单仍在演进，不能当作已定论的本体。
- **Mark et al. (1999)** Cognitive models of geographical space. 综述认知科学对地理空间表征与推理的研究：人用多种方式表征空间（方位、路径、地标、分区与层次结构），且这些心理表征带有系统性偏差与扭曲；因此GIS与空间信息系统的设计如果忽视人的空间认知方式，会在可用性与推理上出问题。 *边界*：综述；以小尺度与城市尺度的空间认知为主，不能据此推出GeoAI模型应当模仿人类认知；要点据摘要与通识，未核全文。
- **Miller (2004)** Tobler's First Law and Spatial Analysis. 从空间分析的角度为第一定律辩护：它本质上是关于空间依赖（近处更相似）的工作原则，是空间统计、插值与空间回归的共同基础；同时它与空间异质性原则互为补充，应用时要明确其适用条件与尺度。 *边界*：讨论性文章；不能据此断言空间依赖在任何数据、任何尺度上都成立。
- **NRC (2006)** Learning to think spatially: GIS as a support system in the K-12 curriculum. 美国国家研究委员会的报告，把“空间思维”视为一种基本思维方式——借助空间表征（地图、图表、图像）理解世界的结构与关系，并论证它是可以教、可以学的；GIS被视为支持空间思维教学的有力工具，但前提是课程与软件要为教学目标服务。 *边界*：面向K-12教育的报告；关于空间思维可教性的结论以教育研究为依据，不涉及GeoAI技术。
- **Randell et al. (1992)** A spatial logic based on regions and connection. 以单一原语“连接”（两个区域共享至少一个点）为基础构建基于区域的一阶空间逻辑（RCC），从中推导出部分、重叠、相离、内外等关系；其中8种互斥且联合完备的拓扑关系（RCC-8）成为定性空间推理的标准演算，与Egenhofer的9交集模型互为对照。 *边界*：只处理区域间的拓扑关系，不涉及方向、距离、大小与不确定边界；要点据通识，未核全文。
- **Sui (2004)** Tobler's First Law of Geography: A Big Idea for a Small World?. 考察托伯勒第一定律的思想渊源及其在GIS与空间分析中的核心地位：空间插值、空间自相关统计等方法都以“近处更相似”为隐含前提；但在一个被远程互联缩小的“小世界”里，这一定律应被当作可修正的大理念而非教条。 *边界*：讨论性文章，无新实证；要点据摘要与通识，未核全文。
- **Tobler (1970)** A Computer Movie Simulating Urban Growth in the Detroit Region. 提出地理学第一定律——“任何事物都相关，但相近的事物更相关”；并以底特律地区为例，用基于邻域作用的简单规则在栅格上迭代模拟城市增长，是后来元胞自动机与空间自相关研究的思想源头。 *边界*：第一定律是经验通则而非严格定律，对远程相互作用（航空、网络流等）需要修正；模拟是概念性的，不构成因果证据。

## 研究范式综述

- **Karpatne et al. (2019)** Machine Learning for the Geosciences: Challenges and Opportunities. 综述：介绍地球科学数据的常见类型与特性，以及这些特性为什么给机器学习带来新挑战（时空结构、尺度与异质性、数据稀缺与噪声等），并梳理地球科学问题的常见类别、跨领域研究主题以及机器学习与地球科学深度合作的必要性。 *边界*：综述/议程性文章，面向机器学习社群介绍地球科学问题；不是系统综述，不提供统一基准或方法排名；不能直接当作某一具体方法优劣的证据。
- **Reichstein et al. (2019)** Deep learning and process understanding for data-driven Earth system science. 综述/观点文章：深度学习能从地球系统海量数据中学习复杂关系，但黑箱模型缺乏可解释性、难以保证物理一致性与外推；主张把过程模型与深度学习结合（混合建模），并讨论数据质量、不确定性、因果与可解释性等挑战。 *边界*：综述/观点性文章，提出议程而非系统方法比较；不能用来证明某一具体混合模型更好；面向地球系统科学，不覆盖社会与城市地理数据。

