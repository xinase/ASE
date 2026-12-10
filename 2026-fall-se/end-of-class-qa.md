# 2026 秋季 现代软件工程 中关村学院


在《现代软件工程》课程中，我们致力于构建一个以学生自发探索为主的 **自然的思辨性的学习环境（Natural Critical Learning Environment, NCL）** ，具体通过两个阶段形成学习闭环：

1. **学期初（提问）：** 要求学生快速通读全书和其他资料，提出5个自己尚不明了的问题，由老师和助教进行初步解答。
2. **12周后（反思与重构）：** 学生重新审视并亲自回答学期初提出的这5个问题，复盘项目实践，并思考两个假设性问题：“如果回到学期初，我会做出什么不同的行动？”以及“如果回到课程开始，我希望课程做出什么改变？”

期末我们收到了大量极具价值的反馈。令人欣慰的是，绝大部分总结都源于学生的独立深思，而非外包给 AI。这正是本课程最珍贵的收获。

“真理之川从错误之沟渠中流过。” 即使在 AI 时代，这种“提问—实践—反思—自答—再提问” 的循环依然不可替代。每个人的困惑都是独特的，唯有亲身投入、 **做中学（Learning by doing）** ，才能真正写出属于自己的答案，并推导出下一个有深度的问题，从而持续探索学生自己的成长道路。

## 第一次问答

1. 作业要求

[gitee.com/vibe-coding-2026-9/zgca_mse_202609/issues/IKE1BA](https://gitee.com/vibe-coding-2026-9/zgca_mse_202609/issues/IKE1BA)

2. 问答的总结：

[gitee.com/zouxin2025/ASE/blob/master/2026-fall-se/homework6-qa-v2.md](https://gitee.com/zouxin2025/ASE/blob/master/2026-fall-se/homework6-qa-v2.md)

## 学期末尾的作业要求

1. 作业要求： [gitee.com/zouxin2025/ASE/blob/master/2026-fall-se/homework6-qa-v2.md](https://gitee.com/zouxin2025/ASE/blob/master/2026-fall-se/homework6-qa-v2.md)
2. 对学生问答的总结和回应（见下）。


## 同学们对课程改进的意见

同学们的总结都很值得看，我从**如何让课程变得更好，学院变得更好的角度**，总结一些：

### 定制版 MicroDuck 项目的同学：

严从营，博客链接：[https://gitee.com/Yan_1205/software-engineering/blob/master/homework-final.md](https://gitee.com/Yan_1205/software-engineering/blob/master/homework-final.md)

* **正视研究生的科研负担，给课程产品要求留出更合理的投入梯度**
  如果考核能在“完成核心工程闭环、拿到学分”和“有余力和创业意愿的同学冲刺高完成度产品”之间做出更清晰的梯度区分，大家的心态和投入产出比会更健康。
* **警惕“选好做的硬件 + 编故事交差”的惯性，鼓励更诚实的小切口与证伪**
  课程或许可以更明确地认可“把一个真问题的小切口做深”，或者把“通过实测诚实证伪一个伪需求”也算作有价值的工程成果。
* **把“解剖麻雀”式的硬核工程专题适当提前并系列化**
  本学期后半段的**订座系统可扩展性作业**是我收获最大的环节之一：从本机复现故障、用 AI 定位根因、修复验证，再到梯度加压（300 → 1000 → 2000 → 10K）直到撞上本机真实瓶颈并做深入剖析，整个过程把并发控制、用户体验（等待分位数）、系统观测和 AI 协作边界拧在了一起。如果能把这类“小而深、可量化、可横向对比”的工程实验安排 2–3 次并适当提前，对工程基本功的训练效果会非常好。
* **把“去比喻、说人话、拿证据”的表达训练前置到日常评审**
  学期初邹欣老师在问答里对绕弯子表达的直接批评非常有价值。如果在前几次作业和早期评审里就明确要求“先给白话结论，再给可复现路径”，同时简化仓库结构与课程看板之间的同步配置成本，团队的沟通效率和文档含金量都会更高。

### 团团项目的同学：

崇瑞宁 博客链接：[https://gitee.com/rainy_C/software-engineer/blob/master/Homework_Final.md](https://gitee.com/rainy_C/software-engineer/blob/master/Homework_Final.md)

1. **我会更早让别人试一个只有核心交互的原型。** 第一周先做一个能摆在桌面的粗模型，用现成的屏幕或手动切换表情模拟“摸头就回应”，找几位平时在宿舍或书房学习的人自己试。第二周再拿实际器件搭一条最短链路，在桌面上跑通触摸和显示，然后定外壳和接口。
2. **我希望课程把一次组间试用放到期中，并在期末给试用后的改动评分。** 各组只需带一个能体验核心交互的原型，换组同学第一次上手时，开发者先旁观，记录一次卡顿、误操作或主动放弃，再请对方说说原因。

冯广元 博客链接：[https://gitee.com/fls624/modern-software-engineering/blob/master/homework-final/README.md](https://gitee.com/fls624/modern-software-engineering/blob/master/homework-final/README.md)

1. 这门课让我有机会把产品想法一路推进到纸壳和 3D 打印外观模型。若下一轮课程有调整空间，我希望每个阶段都明确对应一个学习目标和一个可检查的证据：需求阶段交真实观察记录，原型阶段做一次可复现的操作测试，工程阶段展示最小可运行闭环，最后用一次用户反馈说明做了什么取舍。这样能帮助大家区分“我们觉得用户需要”和“用户表现出这个需要”，也能让外观、软件和硬件的工作在更早的时候衔接起来。

2. 我也希望课程安排一次面向真实用户的集中测试或展示，并为项目集成留出明确时间。对 AI 工具的使用，可以要求大家同时说明它参与了什么、哪些输出经过人工核验、错误由谁发现和修正。这样既能看到效率，也能练习对结果负责。

董圣娇 博客链接：[https://gitee.com/dong-shengjiao/modern-software-engineering/blob/master/homework-final/README.md](https://gitee.com/dong-shengjiao/modern-software-engineering/blob/master/homework-final/README.md)

1. **更早进行一次工程可行性评审。** 在大量制作外观之前，各组带着器件清单、空间布局和一条核心交互流程，说明最可能失败的地方。老师和同学可以重点追问尺寸、接口、装配和验证方法，让关键风险尽早暴露。
1. **在中期安排一次跨组的无提示试用。** 由不熟悉项目的同学操作，开发者先观察，再解释。反馈应具体到某次操作和实际反应，并用于下一轮改进。这会帮助我们发现演示讲稿中看不出来的使用障碍。

1. **在评价中更明确地体现验证和迭代质量。** 除了功能与展示，也评价问题是否被如实记录、为什么调整范围、失败之后补了什么检查，以及其他人能否复现结果。我希望自己能更坦然地展示一次有依据的返工，并说明它如何改善最终交付。
1. **增加围绕真实失败的 AI 协作复盘。** 每组选择一次 AI 帮上忙的经历和一次需要人工纠正的经历，讲清楚输入信息、判断依据、验证方法与最终修改。这样的案例可以帮助我们认识工具的能力，也训练自己的工程判断。

贾适萌 博客链接：[https://gitee.com/jasmer/mse/blob/master/hw6.md](https://gitee.com/jasmer/mse/blob/master/hw6.md)

1. 我希望课程能更早地看见硬件团队遇到的具体困难。产品评审如果能贴着当时的板型、实物进度和测试结果给反馈，会更管用；采购、焊接和调试支持的流程，如果一开始就讲清楚，也能让第一次做硬件的同学少走些弯路。期中若能有一次一对一讨论，我们也许能更早意识到调整方案后的时间压力。

### 忆友项目的同学：

邵家一 博客链接：[https://gitee.com/littlewells/Modern-Software-Engineering/blob/main/Homework_Final.md](https://gitee.com/littlewells/Modern-Software-Engineering/blob/main/Homework_Final.md)

1. 团队作业的分数要能落到人。如果评分只看结项文档和现场演示，团队中个人的贡献就会被平均掉，认真做的人和搭便车的人拿到同样的分。建议把 Sprint 提交、daily-scrum 工时和 evidence 的提交人纳入评分依据，或者要求每项任务标明责任人和验证证据。评分细化并不增加形式负担，只是让真实参与有地方留下痕迹。

2. 产品评审可以更早追问“没做到什么”。这三件未完成事项是结项时才系统写出来的，如果中期评审就要求团队主动列缺陷清单和处理路径，后面不至于那么赶。

王语涵 博客链接：[https://gitee.com/Wang--Yuhan/modern-software-engineering/blob/master/Homework_6.md](https://gitee.com/Wang--Yuhan/modern-software-engineering/blob/master/Homework_6.md)

1. 在学期初增加一个“硬件失望时刻”的预演。
2. 希望老师在课堂上授课的部分多讲一些实际的技能

### Kitbot（奇宝）项目的同学：

陈轶凡 博客链接：[https://gitee.com/ccccy666/modern-software-engineering/blob/master/homework6/README.md](https://gitee.com/ccccy666/modern-software-engineering/blob/master/homework6/README.md)

1. 希望老师和助教做的不一样的事：评审要求早点公布。 如果在学期初，或者至少在每个 Sprint 开始时公布，Sprint 计划第一天就能把用户试用排进去。

黄铮舸 博客链接：[https://gitee.com/huang-zhengge/software-engineering/blob/master/反馈/feedback.md](https://gitee.com/huang-zhengge/software-engineering/blob/master/%E5%8F%8D%E9%A6%88/feedback.md)

1. **我对课程的建议**是把第一次组间互测放到学期前半段。每组带一个只跑通一条关键路径的版本，交给别组十分钟，原组同学只观察。交付物可以是一条失败记录和下一轮准备怎么改。硬件组也可以带关键装配件，拿到反馈后还有时间改设计、重新打印。
2. 我还希望抢座这类作业保留逐级加压的设计，并在题面集中写清每一阶段的改动范围、固定的客户端行为和验收指标。讲评可以挑一个低负载正常、高负载出问题的版本，现场带大家从日志追到代码，再演示怎么用同一条命令验证修复。这样也能看出学生有没有读懂 AI 提交的那段代码。我学期初担心两个人只有一个键盘会拖慢进度。现在如果有十分钟跟同学一起看屏幕，我更想用它来弄清一条自己解释不通的日志。

钟芳梽 博客链接：[https://gitee.com/fangzhi-zhong/model-software-engineering/blob/main/homework-final/README.md](https://gitee.com/fangzhi-zhong/model-software-engineering/blob/main/homework-final/README.md)

1. 我最希望课程增加的是实用的软件工程技能和 vibe coding 技能教学，而不是主要围绕做项目与路演展开。项目让我遇到了真实困难，但如果缺少针对这些困难的具体示范，我可能知道应该提高工程质量，却仍不知道下一步怎样操作。 **（老师注：vibe coding 和下面提到的 git 等操作，我们在这门课程有充分的覆盖： [pq.lab.bza.edu.cn/jyys](https://pq.lab.bza.edu.cn/jyys)）**
2. 我理解路演能训练表达、帮助讨论用户价值；我的建议是调整投入比例，让工程实践本身获得更多课堂时间，并与项目同步推进。

3. 我也希望阶段检查除了展示产品，还能留出时间讨论一个真正卡住的工程问题。老师或助教现场示范如何判断和排查，会比只告诉我们“还需要完善”更有帮助。

4. 对于评分，我希望继续重视用户价值，同时更清楚地认可可复现的失败分析、可靠的测试、清晰的接口和诚实的未完成项。这样，即使一个版本的功能范围较小，学生也有动力把它真正做稳、讲清楚，而不只是扩展展示内容。

5. 这些建议也对应着我对自己的要求：不能只等待课程教到某项技能，而要把项目中遇到的问题整理成具体问题，带着复现步骤和已尝试的方法请教。下一次再介绍 DeskPet，我希望不仅能说明创意为什么值得做，也能让别人亲手运行最重要的流程，并理解它目前的边界。


### 生活感受器（HERE）项目的同学：

苏慧康 博客链接：[https://gitee.com/huikangsu/modern-software-engineering/blob/master/Course-Review.md](https://gitee.com/huikangsu/modern-software-engineering/blob/master/Course-Review.md)

1. 希望课程在开始时更明确地提供共同的最小要求，例如输入输出怎么约定、哪些状态需要日志、演示成功和任务验收分别检查什么。不同专业背景的同学可以在同一基础上开始，再各自深入。

2. 硬件项目还需要更早说明采购、加工和验证所需的时间。

3. 对于 AI 辅助作业，我希望增加针对关键问题的当面讨论。比如现场解释一次返工、复现一个失败，或者说明一个测试为什么足以支持结论。

4. 教材与练习方面，希望给出本学期使用版本、章节和 PQ 题目的对应说明，保留一个方便勘误和追问的入口。我也希望课堂能选一两个完整项目，把需求变化如何影响计划、接口和验收连续讲下来，帮助缺少开发经验的同学建立各章之间的联系。

李国良 博客链接：[https://gitee.com/what2/modern-software-engineering/blob/master/semester-review.md](https://gitee.com/what2/modern-software-engineering/blob/master/semester-review.md)

1. 我希望老师和助教能在项目选题后安排一次真正动手的 ESP32 小实验。给每组一块板和一份故意留有小故障的程序，例如串口有输出、屏幕却没有刷新。老师现场带着大家从引脚表往下查一次，助教再让每位同学独立复现、修好，并把日志交给下一位同学。等到 Alpha 评审，我还希望留出五分钟，让每组拿一条失败记录上台，讲清当时相信什么、实测看到什么、后来改了哪个判断。

林沂蒙 博客链接：[https://gitee.com/fuxiaigc/zgca_mse_202609/blob/master/semester-review.md](https://gitee.com/fuxiaigc/zgca_mse_202609/blob/master/semester-review.md)

1. **第 1 周就公布硬件清单、预算和采购周期** ，让大家按周规划物流。
2. **设 3 个强制中间检查点** （第 4、8、10 周），每个点只要演示"当前能跑的最小版本"——比期末一次答辩能救命。
3. **安排 1~2 次"真实用户日"** ，让每个组在教室外被陌生人评一次。
4. **专门讨论一次 AI 使用规范 / 学术诚信边界** ——用 AI 的边界在哪，这学期大家心里一直没谱。
5. **建一个班级项目进度墙** ，各组进度互相可见。peer pressure 和互相抄作业之间，前者收益明显更大。
6. 设立年度 best project 展示墙并滚动到下一届；保留 2 个往届优秀项目（包括"生活感受器"这种）作为可拆解案例；增加一个"失败复盘"环节——做砸的组和做成的组同等有价值。

### 贾维斯（智能码表）项目的同学

王秋雨 博客链接：[https://gitee.com/fallrainme/modern-software-engineering/blob/master/homework_6_王秋雨_期末反思.md](https://gitee.com/fallrainme/modern-software-engineering/blob/master/homework_6_%E7%8E%8B%E7%A7%8B%E9%9B%A8_%E6%9C%9F%E6%9C%AB%E5%8F%8D%E6%80%9D.md)


1. **工具链前置。** 模板 2、构建.py、校验.py 这套"单源日报 + 机器校验 DoD"是 Beta 才给我们的。Alpha 我们手工维护 DATA，失真三周。**建议第一周就发这套工具，让学生先体验"被机器管住"，再体验"管不住自己"。**
2. **实物交接纳入课程要求。** 课程假设每组有设备，但真实瓶颈是设备的物理流转。建议要求"实物签收记录"进 evidence，和代码 commit 同等地位。
3. **用户测试的硬截止提前到 Alpha。** 12/05 20:00 的视频硬截止是 Beta 才有的，它确实逼出了收敛。Alpha 若有同等硬截止，我们的用户接触不会是 0。
4. **缺勤预警机制。** 一人全勤、两人缺日报时，燃尽图留空是诚实的，但诚实不等于及时。建议日报连续缺 2 天自动预警助教——**让"缺席"在第二周暴露，而不是期末。**
5. **建一个跨组的"AI 出错案例库"。** 我们的 `stale_render_callback`（刷屏跨 TTL）和检修孔 23.1mm vs 板宽 17.5mm 两个案例，是典型的"AI 在物理耦合处出错"模式。这类案例应该成为课程共享资产，下一届直接学，不必每组重新踩一遍。
6. **品类定义放宽。** "桌面智能硬件"装不下我们的车把码表。手机伴侣架构（低 BOM、手机中转大模型）是 AI 硬件最现实的落地路径，建议课程明确鼓励，而不是默认独立设备。

杨凯辰 博客链接：[https://gitee.com/kc_yang/modern-software-engineering/issues/IL1MS4](https://gitee.com/kc_yang/modern-software-engineering/issues/IL1MS4)

唐锐  博客链接：[https://gitee.com/Pickck/ruanjian/blob/master/hw-final.md](https://gitee.com/Pickck/ruanjian/blob/master/hw-final.md)

**AI 降低了软件开发的门槛，但并没有降低做好一个软件的难度。**

1. 增加从概念原型到真实产品的实践要求。对于智能硬件项目，可以进一步安排纸壳原型、开发板联调、真实场景测试等阶段性任务。让学生不仅要完成产品设计文档，还要尽可能做出一个能够实际运行的最小产品。
2. 更加重视用户验证和工程证据。 产品评审除了关注创意、功能和展示效果，也可以要求学生提供真实用户反馈、操作过程、测试结果和迭代记录。这样能够帮助大家避免把漂亮的产品设计误认为真实的产品价值。
3. 增加 AI 辅助软件工程的系统性实践。现在大家都在使用 AI 编程工具，但不同人使用 AI 的效果差异很大。我希望课程可以进一步安排 AI 辅助需求分析、代码生成、代码复审、自动化测试和系统调试的完整实践，让大家不仅知道 AI 能做什么，还知道如何判断 AI 做得对不对。
4. 增加对失败案例的分析。我觉得软件工程中很多重要的经验来自失败。比如需求判断错误、架构设计不合理、测试没有发现问题、性能优化没有达到预期等。如果能够结合真实项目，分析这些问题是如何产生的，以及团队如何调整和解决，会让课程更加贴近真实工程环境。

### 双机械臂项目的同学

陈智良 博客链接：[https://gitee.com/czl7642/modern-software-engineering/blob/project/陈智良-现代软件工程课程反思.md](https://gitee.com/czl7642/modern-software-engineering/blob/project/%E9%99%88%E6%99%BA%E8%89%AF-%E7%8E%B0%E4%BB%A3%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%E8%AF%BE%E7%A8%8B%E5%8F%8D%E6%80%9D.md)

* 在开课初就说明基础与进阶交付范围，以及大致时间投入，让学生结合科研安排选择项目规模。
* 更早提供用户研究、购买意愿和商业假设的具体案例，在技术实现前安排一次场景收敛反馈。
* 尽早统一计划、日报、工时和证据的示例；规则变化时说明迁移方式，减少格式调整占用工程时间。
* 在中期增加一次针对关键问题的短反馈，及时指出哪些能力值得深化、哪些扩展应暂缓。
* 最终评价既看成果，也看判断依据：是否诚实记录失败，是否能解释AI方案，是否因证据主动缩减了不合理范围。
