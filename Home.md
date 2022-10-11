
***

# Mobile Applications
## Robert LiKamWa, Yunxin Liu, Nicholas D. Lane, Lin Zhong. MoodScope: Building a Mood Sensor from Smartphone Usage Patterns. Proc. of ACM MobiSys, 2013.     
   文章设计了一款Moodscope手机应用，提取了12个特征，包括用户使用应用程序的类别、使用某类应用程序时长、时间序列特征（ two most recent pleasure-activeness pairs of previous mood averages）。以日常情绪平均值为标签，使用记录为特征表，对每个数据应用回归算法情绪维度来选择模型。Sequential Forward Selection选择特征。用pleasure和activeness来量化了8种情绪（x,y坐标直观）。

***

# MC Smart Cities
## Yi-Liang Zhao, Liqiang Nie, Xiangyu Wang, and Tat-Seng Chua. Personalized Recommendations of Locally Interesting Venues to Tourists via Cross-Region Community Matching. ACM Trans. Intell. Syst. Technol. 2014, 5(3):Article 50.   
   利用来自 LBSN 的丰富用户生成的位置内容，为游客提供个性化的位置推荐。当地有趣的场所确定为当地人经常光顾但对大多数外国人来说却很模糊的场所。了解集体本地用户行为，然后通过跨区域社区匹配，从向游客提供场地推荐。提出了贝叶斯概率张量分解和社交和位置正则化（BPTFSLR）的新框架**用户的访问行为、社交关系和场地相似性**放在了同一个框架里。首先使用自适应亲和传播挖掘每个地理区域中的本地兴趣社区。然后，根据社区成员的聚合行为，使用全局属性（例如场地类别和访问时间）来代表每个本地社区。最后，将不同地理区域的社区关联起来，为游客生成当地有趣场所的个性化推荐。（**针对游客到一个陌生地点推荐有趣小众地点**)    
  `那当地小众有趣的地点是怎么挑选出来的呢？`

***
# OSN GitHub
## Antonio Lima, Luca Rossi, Mirco Musolesi. Coding Together at Scale: GitHub as a Collaborative Social Network. Proc. of ICWSM 2014.
分析github 18个月发生的事件。使用了github上18个时间流，构建了5个图分别是：关注流产生的followers graph，Collaborators graph，协作者图在用户图上的投影，用户分配给仓库的星图，push事件产生的贡献者图。github不同于别的社交网络（Twitter）具有低互惠性（互关）因为用于开发人员，不相关的消息通知很具有干扰性，所以关注某个人的成本很高。
## Vasilescu B, Yu Y, Wang H, et al. Quality and productivity outcomes relating to continuous integration in GitHub.Proc. of the 2015 10th joint meeting on foundations of software engineering. 2015.
分析了github中使用CI（Continuous Integration）的项目。研究了这两个问题：CI如何影响团队的生产力？CI对软件质量有什么影响？。通过控制影响生产力和质量的几个已知因素，辨别CI本身的影响。文中专门考虑了CI的整体质量和生产力影响。dataset：Travis-CI 的pull request大于200的项目。对data分为两个方面的指标收集：Productivity Data和Quality Data（BUG相关）。使用了多元线性回归做预测。
## Georgios Gousios, Margaret-Anne Storey, Alberto Bacchelli. Work Practices and Challenges in Pull-Based Development: The Contributor’s Perspective. Proc. of ICSE, 2016.
目标是了解如何在社交编码网站的背景下使用基于拉的开发模型为OSS(open source software)项目做出贡献.survey:（1）人口统计信息和（2）4 个开放式问题、4 个带有可选开放式回答的李克特量表问题和 11 个多项选择题（5 个带有可选字段）。使用GHTorent Dataset（https://github.com/gousiosg/github-mirror）。拉取请求贡献者的工作实践以及他们面临的挑战等。
## Maëlick Claes, Mika V. Mäntylä, Miikka Kuutila, Bram Adams. Do Programmers Work at Night or During the Weekend? Proc. of ICSE, 2018.
the first large-scale study of software engineers' working hours by investigating the time stamps of commit activities of 86 large open source software projects 
文章通过调查86个大型开源软件项目的提交活动的时间戳，对软件工程师的工作时间进行了第一次大规模研究。使用了Mozilla、 Apache、local company projects三个项目。分析了项目的昼夜节律。
## Hu Y, Wang S, Ren Y, et al. User influence analysis for github developer social networks.Proc. of Expert Systems with Applications, 2018.
对Github用户社交互动的数据进行分析，分析数据以了解用户对平台的社交影响。提出了一种基于 Follow-Star-Fork-Activity 的方法来衡量 Github 开发者社交网络中的用户影响力：包括流行度、中心度、内容价值、贡献度和活跃度。 最后，我们分析了不同用户影响力度量的相关性，并使用 Borda Count 对用户影响力进行了全面量化并验证了结果。github用户数据集、过滤、UserRank, HITS, H-index, Spearman rank correlation algorithm, and Borda Count method计算用户影响力。未来开发一个自动化工具收集数据分析数据识别有影响用户帮助决策。
## Imtiaz N, Middleton J, Chakraborty J, et al. Investigating the effects of gender bias on GitHub.Proc. of IEEE/ACM 41st International Conference on Software Engineering (ICSE). IEEE, 2019.
数据集：GHTorrent data.提出五个关于女性在github相关方面的假设，来一一实验验证。
## Tan X, Zhou M, Sun Z. A first look at good first issues on GitHub.Proc. of the 28th ACM Joint Meeting on European Software Engineering Conference and Symposium on the Foundations of Software Engineering, 2020.
开源项目加入新人是很常见的。文章通过分析来自816个热门GitHub项目的9368个GFI（good first issue 用来标记新人的问题），并对新人和项目成员进行电子邮件调查.一些新人确实通过GFI加入项目，但几乎一半的GFI没有解决新人的问题。有GFI和没有相等数量的项目从resolution process和effect两方面进行了分析。
## Huajie Shao, Dachun Sun, Jiahao Wu, Zecheng Zhang, Aston Zhang, Shuochao Yao, Shengzhong Liu, Tianshi Wang, Chao Zhang, and Tarek Abdelzaher. Paper2repo: GitHub Repository Recommendation for Academic Papers. Proc. of WWW, 2020. 
跨平台推荐系统，Microsoft Academic中的学术论文推荐相关的github repo
## Continuous integration in a social-coding world: Empirical evidence from GITHUB 2014 IEEE International Conference on Software Maintenance and Evolution
文章主要研究了GITHUB开发人员如何使用持续集成，以及贡献类型（直接与间接）和不同的项目特征（例如，主要编程语言或项目年龄）是否与自动构建的成功相关联。文章用了GHTORRENT数据集和TRAVIS-CI API。对于子数据集（数据集中用了TRAVIS-CI的）文章用χ2检验用于编程语言、项目年龄、项目贡献者数量对项目是否成功构建的判断。**文章没有使用机器学习的算法对项目成功构建进行预测。**
## TravisTorrent: Synthesizing Travis CI and GitHub     2017 IEEE/ACM 14th International Conference on Mining Software Repositories (MSR)
文章构建了 TravisTorrent、travistorrent.testroots.org，基于 Travis CI 和 GHTorrent数据集。TravisPoker:一个轻量级应用程序，用于收集数据；找出 GitHub 上哪些项目以及有多少项目使用了 TRAVIS CI；GITHUB 项目名称作为输入。TravisHarvester:汇总输入项目 TRAVIS CI构建历史的详细信息。它将 GITHUB 项目名称作为输入，并在 CSV 文件中收集项目历史中每个构建的一般统计信息；输出是日志。
## Golzadeh M, Decan A, Mens T. On the rise and fall of CI services in GitHub[C]//2022 IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER). IEEE, 2022: 662-672.
定量研究了七个流行的CI（Travis GHA CircleCI AppVeyor Azure GitLabCI Jenkins）的演变，Travis CI使用量显著下降，可能是由于策略更改和迁移到了GitHub Actions。2019 年 11 月公开发布了Github Actions（GHA）。数据集收集通过可重用软件包的注册表来找到大型的项目（那研究的语言主要是集中在JS吗？改进的话可以看一下不同语言的），然后过滤留下在github有repo的，再进行一些过滤，最终留下的克隆下来。分析了不同CI工具的占比数量等趋势，还研究了同一个repo使用CI工具的migration。最后用RDD（Regression Discontinuity Design）模型分析了GHA出现这个事件对别的CI工具的影响。
## Valenzuela-Toledo P, Bergel A. Evolution of GitHub Action Workflows[C]//2022 IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER). IEEE, 2022: 123-127.
文章用了10个repo，GA（github action）工作流的 222 个提交。文章分了三类分别是：（i）文件修改 (ii) 执行配置 (iii) 工作流构建并对每个进行了二级分类。用了开放式卡片分类方法（有助于从数据中推导出分类）。文章的dataset很小定量分析了一下但都属于统计学范畴比较简单，但是文章提供了一个GA工作流的分类方式可以参考。**文章主要是针对yaml文件的修改**
## Decan A, Mens T, Mazrae P R, et al. On the Use of GitHub Actions in Software Development Repositories[J]. ICSME 2022.
文章定量GHA生态系统，定量分析了工作流程。分析了repo中用了GHA中的workflow分别有语言方面、以及workflow中的10个events（pull、pr、issuse等）。大多数repo都会用GHA定义两个及以上的workflow，workflow中最常用的event是push和pr。从job层面分析了yaml文件，以及job的下一层的step。
## Junxiao Han, Shuiguang Deng, Xin Xia, Dongjing Wang and Jianwei Yin. Characterization and Prediction of Popular Projects on GitHub. Proc. of IEEE COMPSAC, 2019. 
识别GitHub上的热门项目可以帮助开发人员选择合适的项目来关注或贡献，并为构建热门项目提供指导。首先确定冷门热门项目的阈值（star数），从 GitHub 和 Stack Overflow 中提取 35 个特征，分为三个维度：项目、进化和项目所有者。基于这些特性构建了一个随机森林分类器来识别流行的 GitHub 项目。实现了 0.76 的平均 AUC。
## Yu Zhang, Frank F. Xu, Sha Li, Yu Meng, Xuan Wang, Qi Li, Jiawei Han. HiGitClass: Keyword-Driven Hierarchical Classification of GitHub Repositories. Proc. of IEEE ICDM, 2019. 
targets the automatic repository classification problem as keyword-driven hierarchical classification
在 GitHub 上基于主题的搜索仍不理想，因为大多数 GitHub repo没有任何标签阻碍了基于主题的搜索。文章用关键字驱动的层次分类动解决存储库分类问题（有监督分类）。
## Lingfeng Bao, Xin Xia, David Lo and Gail C. Murphy. A Large Scale Study of Long-Time Contributor Prediction for GitHub Projects. IEEE Transactions on Software Engineering, 2021, 47(6):1277-1298. 
effectively predict newcomers in OSS projects to be LTCs based on their activity data that is collected from Github
长期贡献者 (LTC) 的持续贡献是支持开源软件 (OSS) 的关键因素项目要成功和生存，研究有助于开源项目留住新人。GITHUB因为它有大量的 OSS 项目和数百万的贡献者，这使得研究从新手到 LTC 的过渡成为可能。如果ta在项目中的第一次和最后一次提交之间的时间间隔大于某个时间 T，我们将开发人员确定为项目的 LTC。在实验中，我们对时间间隔使用三种不同的设置：1、2 和 3 年。开发人员在GitHub上的活动提取了五个维度的特征，开发人员配置文件、repo配置文件, 开发人员每个月的活动、repo每个月活动、协作者网络。然后用了几个分类器。
## Understanding the Working Time of Developers in IT Companies in China and the United States
文章分析了中国和美国软件开发工程师的工作时间的相似和差异。使用数据驱动的机器学习方法，确定了Github上86家IT公司的提交活动中的三种时间模式。
## M. Allamanis and C. Sutton. Mining source code repositories at massive scale using language modeling. In MSR, pages 207–216. IEEE, 2013.
基于 3.52 亿行 Java 构建了第一个 giga-token 源代码概率语言模型。解决的是代码建议问题。文章构建了一个新的metric：data-driven complexity metrics。文章用了Github里14,807个java repo。两个新的 metric：n-gram log probability (NGLP)、identifier information metric (IIM)衡量源文件的域特定程度。dataset：Top Projects by Number of **Forks** in Corpus。用GitHub repo进行NLP语料库训练，这篇文我主要是想看一下dataset收集部分，NLP部分不了解没看懂。
# Github CI
## Golzadeh M, Decan A, Mens T. On the rise and fall of CI services in GitHub[C]//2022 IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER). IEEE, 2022: 662-672.
定量研究了七个流行的CI（Travis GHA CircleCI AppVeyor Azure GitLabCI Jenkins）的演变，Travis CI使用量显著下降，可能是由于策略更改和迁移到了GitHub Actions。2019 年 11 月公开发布了Github Actions（GHA）。数据集收集通过可重用软件包的注册表来找到大型的项目（那研究的语言主要是集中在JS吗？改进的话可以看一下不同语言的），然后过滤留下在github有repo的，再进行一些过滤，最终留下的克隆下来。分析了不同CI工具的占比数量等趋势，还研究了同一个repo使用CI工具的migration。最后用RDD（Regression Discontinuity Design）模型分析了GHA出现这个事件对别的CI工具的影响。
## Vasilescu B, Yu Y, Wang H, et al. Quality and productivity outcomes relating to continuous integration in GitHub.Proce. of the 2015 10th joint meeting on foundations of software engineering. 2015.
分析了github中使用CI（Continuous Integration）的项目。研究了这两个问题：CI如何影响团队的生产力？CI对软件质量有什么影响？。通过控制影响生产力和质量的几个已知因素，辨别CI本身的影响。文中专门考虑了CI的整体质量和生产力影响。dataset：Travis-CI 的pull request大于200的项目。对data分为两个方面的指标收集：Productivity Data和Quality Data（BUG相关）。使用了多元线性回归做预测。
## Zampetti F, Bavota G, Canfora G, et al. A study on the interplay between pull request review and continuous integration builds.Proc.of IEEE 26th International Conference on Software Analysis, Evolution and Reengineering (SANER), 2019.
文章分析了托管在 GitHub 上并使用 Travis-CI 作为 CI 基础设施的 69 个开源项目的 PR 审查过程。第一步查看PR打开和关闭时build status。还查看了PR审查期间执行的构建的数量和状态。最后，确定CI build的相关因素对现有PR接受预测模型的贡献程度。虽然构建通过的PR被合并的概率比构建被破坏的情况略多。数据集获取及过滤：**根据star数从最受欢迎和最不受欢迎且使用了Travis-CI的repo（本地clone repo搜索.travis.yml文件的存在），用travis-CI API过滤掉没有执行任何build的repo**。Travis-CI API 提取了每个构建的信息：构建状态（通过、失败、错误或取消）、生成构建的事件类型（推送、拉取请求）、与事件相关的提交 ID 及其消息、带有标识符的构建作业的数量，最后是指向 GitHub 存储库中更改的链接。     
PR合并因素（14个）+build因素（4个）。过滤特征（层次聚类）->机器学习模型预测的分类问题：合并/未合并。
## Cassee N, Vasilescu B, Serebrenik A. The silent helper: the impact of continuous integration on code reviews[C]//2020 IEEE 27th International Conference on Software Analysis, Evolution and Reengineering (SANER). IEEE, 2020: 423-434.  

## Beller M, Gousios G, Zaidman A. Oops, my tests broke the build: An explorative analysis of travis ci with github[C]//2017 IEEE/ACM 14th International Conference on Mining Software Repositories (MSR). IEEE, 2017: 356-367.
**构建日志、CI测试模式、静态动态语言**文章意义：对开发人员（特别是维护者和新手）。对于每个repo文章从 GHTORRENT 中提取了 5 个 GITHUB 特征：language 、watchers、external contributors、 pull requests、issues 、active years 以及 TravisPoker：输入repo名字 输出：构建次数。文章对repo使用Travis CIbuild次数进行了量化，分了三个等级没用过、<=50、>50。文章更深入的研究用了1359 Java and Ruby projects，下载了 2,640,825 build logs。文章发现大多数项目执行少量测试，而少数运行大量测试。接下俩主要研究了几个字段之间的关系，例如test对build的影响，environment对test结果的影响。**文章发现测试是CI的核心，与编译错误、依赖关系解析问题和其他静态检查相结合，失败的测试具有更高的影响。**。并没有抽象成图或者提取什么新的特征。
## Matthies C, Treffer A, Uflacker M. Prof. CI: Employing continuous integration services and Github workflows to teach test-driven development[C]//2017 IEEE Frontiers in Education Conference (FIE). IEEE, 2017: 1-8.
文章开发了 Prof. CI，一种进行在线练习的新方法。对MOOC的扩展性具有一定意义，在线编程课程的结构性和自由度中需要权衡，比如说用浏览器进行编程，学生对于配置文件位置、如何进行测试等问题都不清楚。Prof. CI使用 CI 服务和 Github 工作流来教授test-driven development (TDD) practices. 文章使用一个项目有 30 名本科生学习 Ruby on Rails Web 开发框架，来进行评估。首先是用调查的形式，参与者对Prof CI的意见。其次是和学生去年软件开发的成果做比较。论文主要是围绕Prof CI辅助学生进行软件开发展开，但是我觉得在评估部分该软件对学生进行测试阶段的意义有待讨论，因为该软件的出现比起在web界面写代码必然会导致学生更多的进行测试阶段。再者说，有可能老师强迫着几十个学生用，然后就说这个软件提升了学生写测试的积极性，感觉不是很客观。以及评估部分一部分不是可以量化的所以感觉是先开发出来了这个Prof CI然后硬凑的文章。
## Yu Y, Vasilescu B, Wang H, et al. Initial and eventual software quality relating to continuous integration in GitHub[J]. arXiv preprint arXiv:1606.00521, 2016.
文章定义了initial quality record和eventual quality record。研究了IQR和EQR的影响关系。建立了五个metric：product metric、process metric、churn metric、social metric和CI metric。每个metric包含若干个具体定义的预测因素，要么为十进制数要么是一个二元变量。IQR由ci_result(二元变量)，EQR由is_buggy（二元变量）所定义。根据log里对应的issues再使用SZZ算法等（这两个指标的获取没有看懂）。然后用了逻辑回归对每个PR在project层面对应的metric做了逻辑回归。研究了每个PR IQR对EQR的影响。文章分析得出在文件层面IQR和EQR不是非常相关，还研究了各个metric对EQR的影响程度（比如正负相关或者影响不大等）。**该论文定义metric比较清楚，这个论文相比之前看过的论文算是用到机器学习比较多，还有论文里在用机器学习方法前研究因变量相关性的方面也可以学习**但是论文写的比较早用到的就是只有Travis CI的，而且论文分析了很多log里细节的层面，所以最终用的repo也不多才64个。
![image](https://user-images.githubusercontent.com/44944432/191218306-00ff20a2-a689-4ed8-a9dd-77146395a920.png)

## Vasilescu B, Yu Y, Wang H, et al. Quality and productivity outcomes relating to continuous integration in GitHub[C]//Proceedings of the 2015 10th joint meeting on foundations of software engineering. 2015: 805-816.（FSE）

## Zhou S, Vasilescu B, Kästner C. How has forking changed in the last 20 years? a study of hard forks on github[C]//2020 IEEE/ACM 42nd International Conference on Software Engineering (ICSE). IEEE, 2020: 445-456.

## Gousios, Georgios, et al. "Lean GHTorrent: GitHub data on demand." Proceedings of the 11th working conference on mining software repositories. 2014.
创建了 GHTorrent数据集。
