# Vibe Coding, AI Risk & AI Evaluation ｜ Stanford CS193T Lecture 6 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / Vibe Coding, AI Risk & AI Evaluation ｜ Stanford CS193T Lecture 6 with Cynthia Bailey（0Uk4uLjuEeY）

**背景**：斯坦福 CS193T《Thinking with AI》第 6 讲，讲者 Cynthia Bailey。先讲 vibe coding：这个词一度背着「不严谨、bug 一堆」的包袱，如今正沉淀成专业软件工程的做法。接着用「大象与金鱼」复盘三步：和大象聊出含测试范围的详尽工作范围，交给一条全新金鱼氛围编程，再换一条金鱼戴上最严厉工程经理的帽子审代码。下半场讲部署后阶段：分布漂移、用户行为变化、幸存者偏差与反事实，并介绍 NIST 的 AI 风险管理框架与斯坦福数据分级政策。最后讲评估：LLM 当裁判、基准榜单、ground truth 难求，以及 Citizen 与 Twitter 智能裁剪两案。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1300、中文槽 1301–2600，第 k 条与第 k+1300 条时间轴逐字节一致；英文改 214 条、中文改 376 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语断句习惯（ASR 常把一句话切成两三条，所以引文都是单条原样的片段，不做跨条拼接）。精修已改掉的误识这里已是改后形式：`tie dye coding`／`dye coding`／`VBA coding`／`Viking`／`vycod`→vibe coding（vibe code）、`claudecode`→claude code、`Openai`→OpenAI、`L L m`／`LMM`→LLM、`thenist`／`ornist`→NIST、`Air MF`→AI RMF、`Duis`→DUIs、`2 tall`→too tall、`sewed`→showed；中文侧把「扎染编码／染料编码／氛围编码」统一为「氛围编程」、「克劳德」→Claude、「法学硕士」→LLM、「拥抱脸」→Hugging Face、「群摄像头」→Flock 摄像头、「酒鬼」→酒驾、「地面实况」→标准答案（真值）。仍有若干听音存疑未改照录，如英文 54 `agential engineering`（疑 agentic engineering）、525 `profired`（疑 who was fired）、677 `of not tutorials`、955 行首残留的 `ASR it`、1042/1045 `those 100 responses` 与 `illusion`（疑 thousand／hallucination）、1135 `The New Jim Crow New Jim Code`（两书名疑混接）、1088/1089 型号名 `ChatGPT 6.0`／`Claude Fable`；中文 1310 仍留「从嗯到检查标准」。全片术语统一：vibe coding→氛围编程、goldfish／elephant→金鱼／大象、prompt injection→提示注入、ground truth→标准答案、distribution shift→分布漂移、survivorship bias→幸存者偏差、counterfactual→反事实、NIST AI RMF→NIST AI 风险管理框架、map／measure／manage→映射／测量／管理。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| predictable | /prɪˈdɪktəbəl/ | adj. 可预见的；意料之中的（此处指这套做法会带来的、早就能想到的坏处） | and so **predictable** downsides of that being |
| widespread | /ˈwaɪdˌsprɛd/ | adj. 普遍的；广泛传播的（此处指这套做法在软件工程行业里越来越流行） | and so it is now becoming more **widespread** |
| distinguish | /dɪˈstɪŋɡwɪʃ/ | v. 区分；区别开（此处指把严肃的专业做法和随意的玩法区分开） | and to **distinguish** this more |
| thorough | /ˈθɜroʊ/ | adj. 彻底的；周密的（此处指测试范围要写得足够细） | very **thorough** scope of tests |
| constraint | /kənˈstreɪnt/ | n. 限制条件；约束（此处指大代码库对写法提出的种种限制） | **constraints** and reasons things have to be |
| mitigate | /ˈmɪtəˌɡeɪt/ | v. 减轻；降低（风险、危害）（此处指部署前把各种风险压下去） | sure that all these risks are **mitigated** |
| vulnerable | /ˈvʌlnərəbəl/ | adj. 脆弱的；易被攻破的（此处指人情绪疲惫、容易被多收钱的时刻） | and so that's a **vulnerable** moment where they can |
| adapt | /əˈdæpt/ | v. 适应；随之调整（此处指冻结在时间里的模型没法跟着环境变） | may not be able to **adapt** to that |
| arise | /əˈraɪz/ | v. 出现；产生（此处指部署之后可能冒出的新故障） | and new failures could **arise** |
| inherent | /ɪnˈhɪrənt/ | adj. 内在的；固有的（此处指这类武器系统本身自带、无法消除的风险） | is just an **inherent** risk that cannot ever be |
| extensive | /ɪkˈstɛnsɪv/ | adj. 大量的；广泛的（此处指拿历年作业做的海量测试） | and we did **extensive** testing on it on years of previous |
| severe | /səˈvɪr/ | adj. 严厉的；苛刻的（此处指让 AI 摆出最严厉的代码审查架势） | its most **severe** professional code review |
| skeptical | /ˈskɛptɪkəl/ | adj. 持怀疑态度的（此处指刻意让 AI 对这份代码多挑刺） | **skeptical** of the work it's reviewing |
| qualified | /ˈkwɑləˌfaɪd/ | adj. 有资格的；够格的（此处指觉得自己没资格对技术选项发表意见） | and you won't feel **qualified** to weigh in on the |
| compliance | /kəmˈplaɪəns/ | n. 合规；遵守规定（此处指是否守了斯坦福定的数据规则） | but are you in **compliance** with what Stanford has said |
| biased | /ˈbaɪəst/ | adj. 有偏见的；（模型）存在偏倚的（此处指工具输出是否对某些群体不公） | is the AI tool **biased** |
| robust | /roʊˈbʌst/ | adj. 热烈的；扎实的（此处指现场讨论很热闹、很有内容） | that was a very **robust** discussion I overheard |
| manifest | /ˈmænəˌfɛst/ | v. 显现；表现为（此处指有毒行为真的在运行中冒出来） | have any toxic behaviors **manifest** or go wrong |
| distribution | /ˌdɪstrəˈbyuʃən/ | n. 分布；概率分布（此处指模型对下一个词各种可能性的概率分布） | **distribution** of probabilities for different outcomes |
| optimal | /ˈɑptəməl/ | adj. 最优的；最理想的（此处指只看局部会显得不太合理的决定） | **optimal** decisions but make sense in the |
| inspection | /ɪnˈspɛkʃən/ | n. 检查；审阅（此处指工程师对着代码做的人工目视审阅） | so in addition to just a code **inspection** visually |
| iteration | /ˌɪtəˈreɪʃən/ | n. 迭代；反复打磨的一轮（此处指你跟 AI 来回推倒重来的多次修改） | invested in through this multiple **iterations** process |
| recurring | /rɪˈkɜrɪŋ/ | adj. 反复发生的；周期性的（此处指你隔一阵就要重复做的任务） | for some tasks that you do on a **recurring** basis |
| spectrum | /ˈspɛktrəm/ | n. 谱系；范围（此处指从玩闹到严肃的一整条光谱） | anything on the **spectrum** from lighthearted |
| baggage | /ˈbæɡɪdʒ/ | n. 包袱；负面联想（此处指这个词沾上的贬义色彩，不是「行李」） | the term picked up some negative **baggage** |
| affectionate | /əˈfɛkʃənət/ | adj. 亲昵的；带感情的（此处指用这个词是半开玩笑的亲切用法） | kind of **affectionate** way to refer to |
| imprint | /ɪmˈprɪnt/ | v. 印刻；让…牢牢记住（此处指讲者想让学生记牢的思维模型） | would like to **imprint** on you |
| brevity | /ˈbrɛvəti/ | n. 简短；简洁（此处指提示词能写得多短） | simplicity and **brevity** of prompting to achieve some |
| whimsical | /ˈwɪmzɪkəl/ | adj. 异想天开的；随性的（此处指允许用带玩心的实验式做法） | a **whimsical** experimental approach to tutorial this week |
| privy | /ˈprɪvi/ | adj. 知情的；了解的（常作 be privy to，此处指新的金鱼看不到之前那段对话） | was not **privy** to this conversation that you had |
| coalesce | /ˌkoʊəˈlɛs/ | v. 汇聚；成形（此处指成熟的做法正逐渐凝聚成型） | starting to **coalesce** and so |
| benign | /bɪˈnaɪn/ | adj. 善意的；无害的（此处指用户行为的变化可能是没有恶意的） | in a **benign** way |
| scramble | /ˈskræmbəl/ | v. 仓促行动；手忙脚乱地赶（此处指临时凑人手做 AI 打分工具） | and so we **scrambled** to put together an AI |
| enrollment | /ɛnˈroʊlmənt/ | n. 注册人数；选课人数（此处指这门课多出两百人的注册量） | we had an **enrollment** that was |
| flaw | /flɔ/ | n. 缺陷；漏洞（此处指那套测试设计里埋着的问题） | had this **flaw** that once students know AI |
| cohort | /ˈkoʊhɔrt/ | n. 群体；同一批次的人（此处指被统一划进某组的那批员工） | performance would likely be for that **cohort** that was |
| visibility | /ˌvɪzəˈbɪləti/ | n. 可见度；了解（此处指能看到这批人后续表现的程度） | have a little more **visibility** into whether |
| nuance | /ˈnuɑns/ | n. 细微差别（此处指一段话的对错很难靠关键词判断） | there's a lot of **nuance** and a lot of context there |
| tolerant | /ˈtɑlərənt/ | adj. 能容忍的；容许的（此处指这套思路承认一定风险会一直存在） | and **tolerant** of a certain amount of risk |
| decommission | /ˌdikəˈmɪʃən/ | v. 退役；停用报废（此处指产品下线后对数据的处置） | **decommissioning** of your AI product |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. on a recurring basis | /ɑn ə rɪˈkɜrɪŋ ˈbeɪsɪs/ | phr. 定期地；反复地（此处指隔一段时间就要重复做的任务） | for some tasks that you do **on a recurring basis** |
| phr. write oneself out of a job | /raɪt wʌnˈsɛlf aʊt əv ə ˈdʒɑb/ | phr. 把自己从这份活儿里写出去→做好一个工具，以后就不必再找模型（此处是讲者的比喻） | the AI has kind of **written itself out of a job** for you |
| phr. weigh in on | /weɪ ɪn ɑn/ | phr. 对…发表意见；插话表态（此处指智能体问你技术选项，你却没底气） | things that the agents are asking you to **weigh in on** |
| phr. in the loop | /ɪn ðə lup/ | phr. 在圈内；保持参与和知情（此处指人还能留在审查这一环里） | but keep you **in the loop** of review |
| phr. put together | /ˈpʊt təˈɡɛðər/ | phr. 拼凑出；临时组建（此处指赶着做出一套 AI 打分工具） | we scrambled to **put together** an AI |
| phr. in the field | /ɪn ðə fild/ | phr. 在实地；在真实部署环境中（此处指武器系统上了战场还在继续学习） | where the AI can continue its learning **in the field** |
| phr. let go of | /ˈlɛt ɡoʊ əv/ | phr. 放走；辞掉（某人）（此处指公司想提前解雇表现不佳的员工） | they would like to be able to **let go of** |
| phr. hold back | /ˈhoʊld bæk/ | phr. 留出；扣下不发（此处指把一半历史数据留着做部署后测试） | you've **held back** half |
| phr. come up with | /kʌm ˈʌp wɪð/ | phr. 想出；提出（办法、设计）（此处指统计学家想出的补救实验设计） | statistics has **come up with** ways that you can |
| phr. in no way | /ɪn noʊ weɪ/ | phr. 绝不；丝毫（不）（此处指那句玩笑完全不代表 NIST 的思路） | that this quote **in no way** reflects the |
| phr. pin down | /ˈpɪn daʊn/ | phr. 把…精确界定；钉死（此处指没法像定一磅金属块那样把 AI 的风险定死） | and there's just no way to **pin down** AI in that way |
| phr. in line with | /ɪn ˈlaɪn wɪð/ | phr. 与…一致；符合（此处指强调部署后阶段与 RMF 的整体理念一致） | is **in line with** this philosophy of whole |
| phr. go out of business | /ɡoʊ aʊt əv ˈbɪznəs/ | phr. 倒闭；停业（此处指那家公司已经关门走人） | business that had gone **out of business** |
| phr. in compliance with | /ɪn kəmˈplaɪəns wɪð/ | phr. 符合（规定）；与…合规（此处指是否符合斯坦福的数据规则） | are you **in compliance with** what Stanford has said |
| phr. cherry-pick | /ˈtʃɛri ˌpɪk/ | phr. 挑拣；只挑自己想要的（此处指从一大堆政策文件里挑几条出来讲） | **cherry picking** just a few cherries from a |
| phr. get away with | /ɡɛt əˈweɪ wɪð/ | phr. 侥幸做成（不好的事）；得逞（此处指趁机向用户多收钱） | **get away with** charging you more |
| phr. have access to | /hæv ˈæksɛs tu/ | phr. 能访问；有权使用（此处指公司用的 AI 拿得到你的信用记录） | because AI that the company uses **has access to** your |
| phr. rely on | /rɪˈlaɪ ɑn/ | phr. 依靠；依赖（此处指我们拿来当标准答案的那些公开数据集） | many datasets that we **rely on** as the right answer |
| phr. end up | /ɛnd ˈʌp/ | phr. 最终（落到某种结果）（此处指很多犯罪根本没被警方发现或处理） | **end up** being detected by police or punished by |
| phr. set up | /sɛt ˈʌp/ | phr. 设立；设置（此处指警方在某个街区常设酒驾检查点） | where police **set up** DUI checkpoints all the time |
| phr. go viral | /ɡoʊ ˈvaɪrəl/ | phr. 疯传；在网上爆火（此处指那条推文传遍全网） | and then what ensued after this tweet **went viral** was a |

## Sentences

1. **have AI write itself out of a process**
   - 译：让 AI 把自己从这道流程里「写」出去。
   - 要点：have + 宾语 + 不带 to 的不定式（write）表「让某物做某事」；itself 回指 AI，out of a process 是「从流程里出来」，和下文 out of a job 是同一套比喻。

2. **the AI has kind of written itself out of a job for you**
   - 译：AI 差不多算是替你把这份活儿自己写没了。
   - 要点：现在完成时 has written 强调「已经造成的结果」；write oneself out of a job 是讲者自造的比喻「把自己写到不再被需要」；kind of 在这是缓和语气的副词「有点儿」，不是「种类」。

3. **but that's only half the story right**
   - 译：但这只是一半的情况，对吧。
   - 要点：that's only half the story 是固定说法「事情只讲了一半／还有另一面」；句末 right 是口语确认（＝对吧），不是形容词。

4. **and what it lacks is what we call the counterfactual**
   - 译：而它缺的，就是我们所说的「反事实」。
   - 要点：what it lacks 是主语从句，what we call X 是表语从句，两头都是 what 引导的名词性从句；call A B 的 B 是宾语补足语（把它叫作 B）。

5. **and there's just no way to pin down AI in that way**
   - 译：而根本没法用那种方式把 AI 精确定死。
   - 要点：there's no way to do sth 表「没办法做某事」；pin down 是短语动词「把…精确界定」，in that way 指前文那种像给一磅金属块定标准一样的做法。

6. **you're not going to do something about it**
   - 译：你不打算对它做点什么。
   - 要点：be going to 在口语里表「打算、将会」，否定是 you're not going to；do something about sth 是「对…采取措施」的固定搭配，about 引出要处理的问题。

7. **it just collects dust in a drawer somewhere**
   - 译：它就那么在抽屉里积灰。
   - 要点：collect dust（＝gather dust）是「闲置落灰、没人用」的比喻说法，主语 it 指那份没人读的政策文件；somewhere 放句末表「在某个地方」的模糊指代。

8. **that's not the time to start thinking about that**
   - 译：那不是才开始考虑这件事的时候。
   - 要点：that's not the time to do sth「不是做某事的时候」；不定式 to start thinking about 作 time 的后置定语；句中两个 that 各有所指（前一个指时刻、后一个指这件事），靠重音区分。

9. **so we had to get all shredded**
   - 译：所以我们只好把那些东西全拿去碎掉。
   - 要点：have to 表「不得不」；get + 过去分词（get sth done）表「把某物被处理掉」，口语里常代替 be + 过去分词；all 在此作宾语的同位语「全部」，shred 指用碎纸机粉碎。

10. **whereas evals are really measuring the product itself**
    - 译：而评估实际上测的是产品本身。
    - 要点：whereas 引出对比，上一句讲的是业务侧的产品指标，这一句转到模型层面；itself 作同位语强调「产品本身」，与业务数据形成对照。

11. **could I get away with a mini size model**
    - 译：我能不能用一个迷你尺寸的模型凑合过去？
    - 要点：get away with sth 是「做了某事而没出问题／侥幸过关」，此处指用更小更便宜的模型也能满足需求；Could I... 是委婉的请求／自问句式。
