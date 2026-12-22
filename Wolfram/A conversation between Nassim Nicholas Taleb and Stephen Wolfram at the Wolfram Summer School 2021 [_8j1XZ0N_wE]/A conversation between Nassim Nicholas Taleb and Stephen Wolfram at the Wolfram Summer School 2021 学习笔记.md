# A conversation between Nassim Nicholas Taleb and Stephen Wolfram at the Wolfram Summer School 2021 · 英语学习笔记

> 来源：Wolfram / A conversation between Nassim Nicholas Taleb and Stephen Wolfram at the Wolfram Summer School 2021（_8j1XZ0N_wE）

**背景**：这是 2021 年 Wolfram Summer School 上的一场公开对谈，约 3 小时 31 分。主持方 Stephen Wolfram 是 Mathematica / Wolfram Language 的创造者，近年主持「物理学项目」；嘉宾 Nassim Nicholas Taleb 是《黑天鹅》《反脆弱》《Skin in the Game》作者。两人先聊 Wolfram 的物理学项目能不能外推到经济学：Taleb 坚持现实世界是肥尾的、遍历性（ergodicity）会失效，用「吸收屏障」「切身利益」「单一计价物（numeraire）」讲金融与风险；Wolfram 则从计算不可约性、规则系统与计算式经济回应。中间还谈到医学与统计能不能照搬、同行评议与期刊、加密货币与比特币、以及「statistics 只是给科学披了一层外壳」。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–5758、中文槽 5759–11516，时间轴逐条逐字节一致；英文改 1718 条、中文改 1303 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」逐字照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语体（本笔记只在句中加粗目标词）；已修正的 ASR 误识如 nasim→Nassim、parietal→Pareto、genie→Gini、numerator→numeraire、tale→tail、antifragile→Antifragile。仍有 41 条英文槽整句为中文（如 1445–1447、5204–5216）与 207 条听音存疑未改，照录未改，详见报告第四 / 七节。

## 一、单词 Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| fluctuate | /ˈflʌktʃueɪt/ | v. 波动；上下起伏（此处指每次算出来的均值都不一样） | the mean **fluctuate** every time I get different numbers |
| exaggerate | /ɪɡˈzædʒəreɪt/ | v. 夸大；言过其实（此处质问对方为何总把风险说得那么夸张） | why do you **exaggerate** so much |
| depreciate | /dɪˈpriʃieɪt/ | v. 贬值（此处指货币会下跌，与 appreciate 升值相对） | and the currency will **depreciate** |
| coherent | /koʊˈhɪrənt/ | adj. 自洽的；连贯一致的（此处指一整套规则能否自圆其说） | because if bots do are not **coherent** |
| arbitrary | /ˈɑrbɪtrɛri/ | adj. 任意的；武断的（此处指规则或分类可以非常随意） | I think that's something can be much more **arbitrary** |
| underlying | /ˌʌndərˈlaɪɪŋ/ | adj. 底层的；潜在的（此处指现象背后有简单的基本过程） | there are simple **underlying** processes going on |
| constraint | /kənˈstreɪnt/ | n. 约束；限制条件（此处指求最大熵时没有任何约束） | so if I maximize entropy under no **constraint** |
| expertise | /ˌɛkspərˈtiz/ | n. 专业知识；专长（此处指只在某个局部领域里形成的专长） | and it becomes a local **expertise** |
| paradox | /ˈpærədɑks/ | n. 悖论（此处指「两国悖论」这个自造说法） | I call it the two country **paradoxes** |
| deficit | /ˈdɛfəsɪt/ | n. 赤字；逆差（此处指财政赤字越滚越大） | he said now that the **deficit** is reaching |
| amateur | /ˈæmətʃər/ | n. 业余爱好者（此处是与专家相对的「玩票的」） | **amateur** you want to play with things |
| intuition | /ˌɪntuˈɪʃən/ | n. 直觉；直观理解（此处指这就是那种直观解释） | that's the **intuition** |
| confine | /kənˈfaɪn/ | v. 限制；把……局限（confine oneself to … 把自己限定在……） | you're not **confining** yourself to a neighborhood |
| converge | /kənˈvɜrdʒ/ | v. 趋同；收敛（此处指数值最终趋于一致，与 diverge 相对） | so OK so that things **converge** |
| substitute | /ˈsʌbstɪtut/ | n. 替代品；代替物（此处指用一样东西当另一样的替代） | I can use one as **substitute** for |
| portfolio | /pɔrtˈfoʊlioʊ/ | n. 投资组合；作品集（此处指搭起来的一篮子资产） | say you built a **portfolio** |
| volatile | /ˈvɑlətl/ | adj. 波动大的；易变的（此处指波动太大，当不了货币） | it's too **volatile** to be a currency |
| compensate | /ˈkɑmpənsˌeɪt/ | v. 补偿；抵消（此处指通胀被利率抵掉） | so inflation **compensated** by interest rates |
| prevail | /prɪˈveɪl/ | v. 盛行；占上风（此处指复本位制曾长期通行） | like bimetallism has **prevailed** |
| irreversible | /ˌɪrɪˈvɜrsəbəl/ | adj. 不可逆的（此处问这个后果还能不能挽回） | is it **irreversible** |
| empirical | /ɪmˈpɪrɪkəl/ | adj. 经验的；实证的（此处指靠观察和数据得出结论的科学） | if you notice that there's **empirical** science |
| aggregate | /ˈæɡrəɡət/ | n. 总量；总体（此处指对「总体」而非个体下断言） | you're making claims about an **aggregate** |
| notion | /ˈnoʊʃən/ | n. 概念；观念（此处指「概率」这个观念本身） | there's a **notion** of probabilities involved |
| liability | /ˌlaɪəˈbɪləti/ | n. 负债；责任（此处指雇主得背的债务） | my employer gotta have **liabilities** |
| speculate | /ˈspɛkjəleɪt/ | v. 投机；推测（此处指拿它当投机的场所） | repository of value or place to **speculate** and so on |
| obscure | /əbˈskjʊr/ | adj. 不知名的；晦涩的（此处指在不知名的东西之间转账） | being able to transfer money between **obscure** |
| supersede | /ˌsupərˈsid/ | v. 取代；胜过（此处指新东西取代旧科学） | **supersedes** science |
| instinct | /ˈɪnstɪŋkt/ | n. 本能；直觉（此处指我们求生的本能是对的） | and we have the right **instinct** to survive |
| veneer | /vəˈnɪr/ | n. 外层；虚饰（此处指统计给某样东西披上一层「科学」的外壳） | statistics provides a **veneer** of science |
| simplistic | /sɪmˈplɪstɪk/ | adj. 过于简单化的（比 simple 带贬义；此处批评拼凑的方式太粗糙） | particularly **simplistic** way of combining things |
| mortality | /mɔrˈtæləti/ | n. 死亡率（mortality rate 死亡率；此处指更低的死亡率） | successful and have a lower **mortality** rate |
| practitioner | /prækˈtɪʃənər/ | n. 从业者；实践者（此处指真正动手做事的人） | better **practitioners** end up doing |
| suspect | /ˈsʌspɛkt/ | adj. 可疑的；靠不住的（此处作形容词，说这个结论很站不住脚） | the conclusion is deeply **suspect** |
| bizarre | /bɪˈzɑr/ | adj. 离奇的；古怪的（此处指这门生意很奇怪） | is a very **bizarre** business |
| rigorous | /ˈrɪɡərəs/ | adj. 严谨的；严格的（此处指用统计做事的严格方式） | very **rigorous** way to work with statistics |
| manipulate | /məˈnɪpjəleɪt/ | v. 操纵；摆布（此处指如何操纵人） | how to **manipulate** people |
| overestimate | /ˌoʊvərˈɛstəmeɪt/ | v. 高估（此处指年轻医生高估罕见病的概率） | young doctors tend to **overestimate** rare diseases |
| intrinsic | /ɪnˈtrɪnzɪk/ | adj. 内在的；固有的（此处问价格是不是物品固有的） | is price something that is **intrinsic** to the item |
| vague | /veɪɡ/ | adj. 模糊的；含糊的（此处指把这些词当模糊的准则来用） | and you use them as a **vague** guideline alright |
| tendency | /ˈtɛndənsi/ | n. 倾向；趋势（have a tendency to do 倾向于做某事） | and so you have a **tendency** to overestimate |

## 二、词组 Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. in the long run | /ɪn ðə lɔŋ rʌn/ | phr. 从长远看；归根结底（此处说这个结论长期仍成立） | and why in fact **in the long run** it tends to hold |
| phr. fall apart | /fɔl əˈpɑrt/ | phr. 崩溃；散架（此处指微积分一引入（新假设）就不成立了） | the calculus **falls apart** under introducing |
| phr. end up with | /ɛnd ʌp wɪð/ | phr. 最终得到（此处指最后就落成一个高斯分布） | you **end up with** a Gaussian |
| phr. hold on to | /hoʊld ɑn tu/ | phr. 抓住不放；死抱（此处指有人死拿着某样东西不撒手） | because you have some idiot **holding on to** |
| phr. for what it's worth | /fɔr wʌt ɪts wɜrθ/ | phr. 不管有没有用；说句仅供参考的话（口语插入语，用来弱化自己的意见） | **for what it's worth** |
| phr. in the aggregate | /ɪn ði ˈæɡrəɡət/ | phr. 从总体上看（此处指整体上它们表现出某种规律） | but **in the aggregate** they have certain behavior |
| phr. work out | /wɜrk aʊt/ | phr. 进展顺利；结果不错（此处指整体会很顺） | because overall it's going to **work out** very well |
| phr. take issue with | /teɪk ˈɪʃu wɪð/ | phr. 对……持异议（比 disagree 客气、更书面；此处说我略有不同看法） | I would slightly **take issue with** |
| phr. at the end of the day | /ət ði ɛnd əv ðə deɪ/ | phr. 归根结底（口语总结语） | **at the end of the day** |
| phr. put someone on the spot | /pʊt ˈsʌmwʌn ɑn ðə spɑt/ | phr. 让某人当场为难（此处即「你把我问住了」） | because you **put me on the spot** |
| phr. as opposed to | /əz əˈpoʊzd tu/ | phr. 而不是；与……相对（此处把（个人）和公司作对比） | **as opposed to** a company |
| phr. come up with | /kʌm ʌp wɪð/ | phr. 想出；编出（此处指编出一个故事） | and then **come up with** a story |
| phr. with respect to | /wɪð rɪˈspɛkt tu/ | phr. 关于；就……而言（正式书面语；此处指「你关于比特币的论述」） | your argument **with respect to** Bitcoin is |
| phr. rule out | /rul aʊt/ | phr. 排除（可能性）（此处指排除人类身高是肥尾分布） | **rule out** that human height is fat-tailed |
| phr. have a feel for | /hæv ə fil fɔr/ | phr. 对……有感觉、心里有数（后接从句或名词） | you don't **have a feel for** what you're doing |
| phr. play out | /pleɪ aʊt/ | phr. （事情）照预期发展、见分晓（此处指预测没兑现） | by saying all your projections didn't **play out** you see |
| phr. so-called | /ˈsoʊ kɔld/ | phr. 所谓的（引述他人自称时用，含怀疑语气；字幕作 so called） | alright they have a **so called** empirical approach |
| phr. bail out | /beɪl aʊt/ | phr. 出钱纾困；救市（此处指有纳税人替它兜底） | knowing they can be **bailed out** by the taxpayer |
| phr. order of magnitude | /ˈɔrdər əv ˈmæɡnəˌtud/ | phr. 数量级（此处指差出一个数量级） | but if it's an **order of magnitude** different |
| phr. pick someone's brain | /pɪk ˈsʌmwʌnz breɪn/ | phr. 向某人请教；讨教（此处说下次再向你讨教） | we'll I'll **pick your brain** next time |
| phr. skin in the game | /skɪn ɪn ðə ɡeɪm/ | phr. 切身利益；共担风险（本片核心说法，也是 Taleb 的书名） | because hedge funds have **skin in the game** |

## 三、经典句子 Sentences

1. **the problem is we don't live in that world**
   - 译：问题在于，我们并不生活在那个世界里。
   - 要点：`the problem is (that) ...` 表语从句，口语里 that 常省；提出反驳时最顺手的开头之一，后面直接跟一个完整句。

2. **just as we know more today than we did 10 years ago**
   - 译：正如我们今天知道的比十年前更多一样。
   - 要点：用助动词 `did` 代替前文动词短语（know more），比较句里避免重复的标准做法；`just as` 引出类比。

3. **you should always be open to some revision**
   - 译：你应该始终乐于接受修正。
   - 要点：`be open to sth`「愿意接受」，这里的 to 是介词，后接名词或动名词；句中 `some` 不是「一些」的实义，而是把语气放软的缓和词。

4. **bitcoin is the first and not the best technology**
   - 译：比特币只是第一个，而不是最好的技术。
   - 要点：`the first and not the best` 用并列结构给「先到≠最好」下判断；任何评价「先行者」的句子都能套这个对比框架。

5. **science is merely a veneer of science**
   - 译：那不过是披着科学外衣的「科学」。
   - 要点：`merely` 把语气克制地压低（「仅仅」），比 only 书面；`a veneer of sth` 指薄薄一层外表，批评表面光鲜最常用。

6. **it's easy to get tons and tons of data**
   - 译：要拿到海量数据是很容易的。
   - 要点：`It's + 形容词 + to do` 的写作万能句型；`tons and tons of` 用重叠量词强调「海量」，比 a lot of 口语有力。

7. **even socialists don't know how to do it that way**
   - 译：就连社会主义者也不知道该怎么那样做。
   - 要点：`even` + 否定 表让步强调（「连……都不」）；`know how to do sth`；句末 `that way` 是方式状语，不用加 in。

8. **medicine is a fundamentally non repeatable field**
   - 译：医学本质上是一个不可重复的领域。
   - 要点：副词 `fundamentally` 插在 be 与形容词之间，给整句判断加分量；前缀 non- 造出对比形容词，讨论学科属性时好用。

9. **it took me about 10 years to read the 22 pages**
   - 译：我花了大约十年才读完那 22 页。
   - 要点：`It took sb + 时间 + to do sth`「某人花多久做某事」；讲个人经历时可直接套用。

10. **it's not like an axiomatic theory**
    - 译：它可不像一套公理化的理论。
    - 要点：`it's not like + 名词/句子` 是口语里的否定比较，意为「并不像……那样（那样自明）」；书面里换成 unlike 也行。

11. **in physics you can go from general to the particular**
    - 译：在物理学里，你可以从一般推导到个别。
    - 要点：`go from A to B` 表「从……走到……」；`general` / `particular` 此处作名词，是学术论述里最常用的「一般 / 个别」对举。
