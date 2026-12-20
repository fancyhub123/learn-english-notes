# How AI Chatbots Work： LLMs, Tokens & Hallucination ｜ Stanford CS193T Lecture 1 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / How AI Chatbots Work： LLMs, Tokens & Hallucination ｜ Stanford CS193T Lecture 1 with Cynthia Bailey（I7zvCSGMkoc）

**背景**：这是斯坦福 CS193T（Thinking with AI）第 1 讲，讲者 Cynthia Bailey 是斯坦福计算机系高级讲师。课程面向非计算机专业学生，是整套 AI 通识的第一块基石。她先把「AI」拉回历史与定义，从规则与统计方法讲到多模态生成模型；再拆开大语言模型内部——文本被切成 token（词元），模型在上下文窗口内做「下一个词元预测」，Transformer 的注意力机制让权重随语境变化；随后讲预训练、微调、RLHF 三个阶段与上下文工程；最后落到幻觉、谄媚、拟人化措辞的风险与监管治理。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1485、中文槽 1486–2970，时间轴逐条逐字节一致；英文改 201 条、中文改 282 条，逐条依据见目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语体；精修已改掉的误识这里已是改后形式（如 `Polle v`→PollEv、`seed`→`seat`、`Claud`→Claude、`sick offense`→sycophancy、中文「变压器」→Transformer）。仍有 31 条听音存疑未改照录，如 214 条 `so you can just tell chat or Claude hey`（疑 ChatGPT）、699 / 713 条句首多出的 `1`、712 条 `have travel`、835 条 `arguing the convex mirror`、1278 条 `it's instantly ashtray ashtray`。全片术语统一：token→词元、weights→权重、training→训练。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| token | /ˈtoʊkən/ | n. 词元；最小文本单位（此处指模型处理文本的最小单位，大致相当于一个词，有时是一个词的词根或一对词） | each of these corresponds to one **token** |
| context | /ˈkɑntɛkst/ | n. 上下文；语境（此处指对话里提供给模型的全部背景信息，是本讲主题词） | the importance of **context** in AI |
| prompt | /prɑmpt/ | n. 提示词（此处指你输入给模型、它据此预测下一个词元的那段文字） | prediction in response to your **prompts** |
| inference | /ˈɪnfərəns/ | n. 推理；推断（此处指训练结束、真正拿模型出结果的阶段） | and then you move to what we call **inference** |
| deploy | /dɪˈplɔɪ/ | v. 部署；投入使用（此处指在工作中把 AI 工具真正用起来，比 use 正式） | effectiveness of using and **deploying** AI tools in your |
| emphasize | /ˈɛmfəsaɪz/ | v. 强调；着重（此处指微调时要求模型放大某种回答倾向） | so just try to **emphasize** this |
| component | /kəmˈpoʊnənt/ | n. 组成部分；环节（此处指课程的任一组成部分） | or in any other **component** of this course |
| guidance | /ˈɡaɪdəns/ | n. 指导；指引（不可数，此处指这门课给学生的引导） | and giving the **guidance** that you need |
| prior | /ˈpraɪər/ | adj. 先前的；事先的（prior experience 指先前经验，此处说这门课不要求先修） | there is no **prior** experience with AI or |
| domain | /doʊˈmeɪn/ | n. 领域；专业范围（此处指学习者自己所在的专业领域） | in your **domain** without compromising the |
| hallmark | /ˈhɔlmɑrk/ | n. 标志性特征；核心标志（此处指人文教育最鲜明的那条特征） | **hallmark** of a humanities education |
| conviction | /kənˈvɪkʃən/ | n. 信念；坚定主张（此处指人对 AI 该被追捧还是被废除的立场） | to pursue those **convictions** |
| mandate | /ˈmændeɪt/ | n. 使命；硬性任务（此处指校方要求这门课面向所有学生的任务） | it's quite a **mandate** to be asked by the university to |
| premium | /ˈprimiəm/ | adj. 高级的；付费的（premium subscription 指付费高级订阅） | including a lot of **premium** subscriptions |
| employer | /ɪmˈplɔɪər/ | n. 雇主；用人单位（此处指求职时要在简历上向他们证明自己的能力） | job search to be able to show **employers** that you |
| workforce | /ˈwɜrkfɔrs/ | n. 劳动力市场；职场（the workforce 泛指在职人群） | that you're AI ready for the **workforce** |
| faculty | /ˈfækəlti/ | n. 全体教员（集合用法，此处指来这门课帮忙的各位老师） | we also are joined by many **faculty** |
| ill-defined | /ˌɪldɪˈfaɪnd/ | adj. 界定不清的；含混的（ill- 加过去分词构成的复合形容词） | and it seems a little bit **ill-defined** to you |
| inherently | /ɪnˈhɛrəntli/ | adv. 本质上；固有地（修饰形容词，表「天然如此」） | the term is **inherently** ill defined |
| realistic | /ˌriəˈlɪstɪk/ | adj. 逼真的；像真的（此处不是「现实的」，指生成让人分不清真假的文本和视频） | generating **realistic** text and video |
| highlight | /ˈhaɪlaɪt/ | v. 高亮标出；突出显示（此处指幻灯片上被标成蓝色的术语） | can you find all the text that's **highlighted** in blue |
| aggregate | /ˈæɡrɪɡeɪt/ | v. 汇集；汇总（此处指把散在各页的术语聚成一份；动词读 /-ɡeɪt/，名词读 /-ɡət/） | **aggregating** together all these terms |
| intuition | /ˌɪntuˈɪʃən/ | n. 直觉；直观理解（此处指对一个概念的大致感觉） | **intuition** about what we mean when we say a |
| implicitly | /ɪmˈplɪsɪtli/ | adv. 隐含地；不显式地（与 explicitly 相对） | one is **implicitly** capturing some of |
| construct | /kənˈstrʌkt/ | v. 构造；组成（此处指造出一个合乎语法的英文句子） | **construct** a grammatical English sentence |
| infeasible | /ɪnˈfizəbəl/ | adj. 不可行的（in- 加 feasible，比 impossible 书面） | would be **infeasible** |
| adaptable | /əˈdæptəbəl/ | adj. 可调整的；适应性强的（此处指网络结构能随任务伸缩） | **adaptable** network that is going to capture a |
| discern | /dɪˈsɜrn/ | v. 辨明；看清（书面语，此处指人根本分辨不出里面发生了什么） | but we may not even be able to **discern** |
| infer | /ɪnˈfɜr/ | v. 推断；推知（由证据往回推，区别于 imply） | **infer** which parts of the neurons of your |
| coherent | /koʊˈhɪrənt/ | adj. 连贯的；有条理的（此处指这些概念的组织未必构成人类看得懂的体系） | the organization of these may not be **coherent** |
| nonsensical | /nɑnˈsɛnsɪkəl/ | adj. 荒谬的；讲不通的（nonsense 加 -ical，比 crazy 书面） | and sometimes they're even more **nonsensical** than that |
| parameter | /pəˈræmɪtər/ | n. 参数（模型内部可调的数值，参数量用来衡量模型规模） | are also called **parameters** |
| sophistication | /səˌfɪstɪˈkeɪʃən/ | n. 精细程度；复杂程度（此处指所讨论概念的高级程度） | the **sophistication** of the concepts or the |
| synthesize | /ˈsɪnθəsaɪz/ | v. 综合；合成（此处指多层信息叠加出越来越复杂的东西） | so you have this ability to **synthesize** more and more |
| subjective | /səbˈdʒɛktɪv/ | adj. 主观的；无客观标准的（此处说「什么叫深」本来就没有客观标准） | so it's somewhat **subjective** term |
| concrete | /ˈkɑnkrit/ | adj. 具体的；实在的（concrete context 指具体实例，与抽象相对） | **concrete** context on it |
| sheer | /ʃɪr/ | adj. 纯粹的；完全的（by sheer luck 纯属运气，起强调作用） | and if by **sheer** luck it happens to land |
| generalize | /ˈdʒɛnərəlaɪz/ | v. 泛化；推广（此处指对没见过的输入照样管用） | this is a network that **generalizes** |
| anthropomorphize | /ˌænθrəpəˈmɔrfaɪz/ | v. 拟人化（把非人的 AI 当成有心思的人来谈） | **anthropomorphizes** AI |
| nuanced | /ˈnuɑnst/ | adj. 有细微差别的；措辞周到的（此处说制定规则时必须细致入微） | it has to be **nuanced** |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. make the best use of | /meɪk ðə bɛst jus əv/ | phr. 充分利用；用到最好（此处指这门课要教你怎么把手上的工具用得最好） | this will be a guide to how to **make the best use of** |
| phr. get in trouble with | /ɡɛt ɪn ˈtrʌbəl wɪð/ | phr. 因……惹上麻烦（此处指触犯学术诚信守则） | while also not **getting in trouble with** the honor code |
| phr. speaking of | /ˈspikɪŋ əv/ | phr. 说到……；提起……（用来把话题接到上一条） | and **speaking of** responsible use |
| phr. make sense to | /meɪk sɛns tu/ | phr. （对某人来说）讲得通、能理解（主语是事物：things don't quite make sense to you） | things don't quite **make sense to** you |
| phr. speak up | /spik ʌp/ | phr. 大声说出来；开口问（此处请听懂的学生打断老师提问） | please **speak up** and let us help you by breaking it |
| phr. moving target | /ˈmuvɪŋ ˈtɑrɡɪt/ | phr. 移动的靶子；一直没定论的对象（此处说「什么叫深」这些年来一直在变） | has been a **moving target** |
| phr. in practice | /ɪn ˈpræktɪs/ | phr. 在实践中；实际上（与 in theory 相对） | and **in practice** it has often meant a computer doing |
| phr. have a hard time with | /hæv ə hɑrd taɪm wɪð/ | phr. 在……上很吃力、很费劲（此处指人天生不擅长的那类题目） | a subject that people **had a hard time with** |
| phr. at random | /ət ˈrændəm/ | phr. 随机地；随便地（此处指随便挑一个起始词） | let's pick **at random** a very first word of the sentence |
| phr. in other words | /ɪn ˈʌðər wɜrdz/ | phr. 换句话说 | **in other words** |
| phr. come up with | /kʌm ʌp wɪð/ | phr. 想出；造出（此处指模型编出一个很复杂的东西） | to **come up with** some very complicated thing that all it |
| phr. etched in stone | /ɛtʃt ɪn stoʊn/ | phr. 板上钉钉；不可更改（此处指训练到某个阶段参数就定型了） | those lines are at that point **etched in stone** |
| phr. end up | /ɛnd ʌp/ | phr. 最终变得；结果是（后接形容词或 -ing） | into each node **end up** looking so incoherent to us |
| phr. pay attention to | /peɪ əˈtɛnʃən tu/ | phr. 注意到；关注（此处指模型该关注哪些词） | model to **pay attention to** really matters |
| phr. fall outside | /fɔl aʊtˈsaɪd/ | phr. 掉到……之外；落到范围之外（此处指 teacher 这个词被挤出上下文窗口） | now teacher has **fallen outside** of our context window |
| phr. better off | /ˈbɛtər ɔf/ | phr. 处境更好；更划算（be better off doing sth 最好还是做某事） | you'd probably be **better off** choosing |
| phr. have no choice but to | /hæv noʊ tʃɔɪs bʌt tu/ | phr. 别无选择，只能（后接动词原形） | you **have no choice but to** have a certain amount |
| phr. can't help but | /kænt hɛlp bʌt/ | phr. 忍不住；不由得（后接动词原形） | it **can't help but** subtly make us think of AI |
| phr. give rise to | /ɡɪv raɪz tu/ | phr. 引起；催生（此处指模型猜出来的答案反而在大脑里变成事实） | and that's what **gives rise to** hallucinations |
| phr. low hanging fruit | /loʊ ˈhæŋɪŋ frut/ | phr. 最容易得手的事；最省事的做法（此处指护栏里最容易实现的那一类） | most **low hanging fruit** form of guardrails |
| phr. on the ball | /ɑn ðə bɔl/ | phr. 机警；反应快；在状态（此处假设学生很敏锐） | if you're really **on the ball** |

## Sentences

1. **and I take that very seriously**
   - 译：而且我是非常当真的。
   - 要点：take sth seriously「认真对待某事」，程度副词 very 插在动词和宾语之间（split）来加重语气；that 指她接下的那份校内任务。

2. **that's what we understand to be AI**
   - 译：这就是我们所理解的 AI。
   - 要点：what 引导表语从句；understand A to be B「把 A 理解为 B」，一条句子里嵌两个高频结构，适合直接套用来下定义。

3. **that was backed by a large language model**
   - 译：那是靠一个大语言模型支撑的。
   - 要点：be backed by「由……支撑/支持」；过去分词短语作后置定语，是技术叙述里的常用被动结构。

4. **what it's actually doing is a weighted average**
   - 译：它实际做的，只是一个加权平均。
   - 要点：what 从句作主语 + is + 名词（伪分裂句式），把「它做的事」提到主语位当话题；actually 放在助动词后表纠正对方理解。

5. **it is true that that process is fully automated**
   - 译：没错，那个过程是完全自动的。
   - 要点：it is true that… 用来让步或确认；两个 that 相连——前一个是引导宾语从句的连词，后一个是限定词修饰 process，是听力里的典型难点。

6. **you shall know a word by the company it keeps**
   - 译：观其友，知其人——一个词的意思要看它跟哪些词一起出现。
   - 要点：shall 用于格言/法条体表「必然」；by the company it keeps 里 company 指「同伴」，it keeps 是省略关系代词的定语从句。

7. **resource that although large is finite**
   - 译：它是一种虽然很大、却仍然有限的资源。
   - 要点：although large is finite 是让步状语从句的省略（though [it is] large, [it is] finite），形容词 large 提前，书面感强。

8. **it is literally just a statistical tool**
   - 译：它其实就是一个统计工具。
   - 要点：literally 在此作加强语气「简直/其实就是」；X is just a Y 的句式适合把复杂系统「降维」成一句判断。

9. **hallucinations are one failure mode of AI**
   - 译：幻觉只是 AI 的一种失效模式。
   - 要点：one failure mode of sth：「X 是 Y 的一种失效模式」，讨论技术风险时的高频分类句；failure mode 是工程术语。

10. **you might want to also consider special cases**
   - 译：你可能还想考虑一些特殊情况。
   - 要点：might want to do 是给建议时最委婉的说法；also 插在 to 与动词之间（分裂不定式），口语里极常见。

11. **or could any good come from anthropomorphizing AI**
   - 译：或者说，把 AI 拟人化，难道能带来什么好处吗？
   - 要点：could any good come from doing sth：疑问句主语 any good 后置谓语 come，come from 后只接动名词，是反问句式。
