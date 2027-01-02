# Comments on the ＂Bitcoin Black Paper＂ (Why Bitcoin is Worth Exactly 0) · 英语学习笔记

> 来源：N N Taleb's Probability Questions / Comments on the ＂Bitcoin Black Paper＂ (Why Bitcoin is Worth Exactly 0)（XeG0FzPxSh4）

**背景**：演讲者先用现金流折现框架说明自己如何评估证券，再引入“吸收屏障”与失效概率，讨论没有现金流、且失效后没有残值的资产。他把这套推理应用到比特币，并以黄金、面包店和风险管理作类比。以下只整理演讲者在视频中的论证与表达；其中关于比特币价值、货币属性及失效风险的判断均是他的主张，不构成市场建议。后半段转向风险模型和个人日常闲谈。

**字幕说明**：字幕源为该视频的 VideoLingo 输出；原生流程使用 Qwen3-ASR 1.7B 识别、ForcedAligner 0.6B 对齐，并由 Qwen3-4B-Instruct 翻译。此处学习素材取英文字幕槽，并结合上下文精修。引文按指定字幕逐条摘录；疑似识别错误照录，不据此断言原声内容。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| security | /sɪˈkjʊrəti/ | n. 证券（此处指按现金流估值的金融资产） | **security** pricing |
| currency | /ˈkɝənsi/ | n. 货币（此处指交换媒介） | A **currency** is something that |
| variance | /ˈvɛriəns/ | n. 方差（此处指商品价值波动程度） | minimum **variance** |
| cash flow | /ˈkæʃ floʊ/ | n. 现金流（此处指资产带来的收入） | You got **cash flow**. |
| expectation | /ˌɛkspɛkˈteɪʃən/ | n. 期望值（此处指未来价格数学期望） | the **expectation** of the price at period T plus two. |
| discount | /dɪsˈkaʊnt/ | v. 折现（此处指换算未来金额） | equal to **discounting**. |
| premium | /ˈprimiəm/ | n. 溢价（此处指补偿风险部分） | include risk **premium** |
| dividend | /ˈdɪvɪˌdɛnd/ | n. 股息（此处泛指资产收益） | pays you a **dividend** later |
| liquidation | /ˌlɪkwɪˈdeɪʃən/ | n. 清算（此处指变现或终止处理） | going to be **liquidation** cost. |
| rational | /ˈræʃənəl/ | adj. 理性的（此处指依据定价模型判断） | other **rational** people value it |
| stochastic | /stəˈkæstɪk/ | adj. 随机的（此处指含随机变化） | This may be **stochastic**. |
| bubble | /ˈbʌbəl/ | n. 泡沫（此处指脱离现金流支撑的定价） | rational **bubble** model |
| barrier | /ˈbæriɚ/ | n. 屏障（此处指触及后无法返回的状态） | absorbing **barrier** |
| elementary | /ˌɛləˈmɛntəri/ | adj. 基础的（此处指演讲者认为易懂的原理） | very, very **elementary** |
| complicated | /ˈkɑmpləˌkeɪtɪd/ | adj. 复杂的（此处指分析难度增加） | a little more **complicated** |
| dependent | /dɪˈpɛndənt/ | adj. 取决于……的（此处指受此前路径影响） | path **dependent** |
| consumption | /kənˈsʌmpʃən/ | n. 消费（此处指黄金的使用价值） | pay for **consumption**? |
| degradational | /ˌdɛɡrəˈdeɪʃənəl/ | adj. 会劣化的（此处指随时间损耗） | **degradational** properties |
| mechanism | /ˈmɛkəˌnɪzəm/ | n. 机制（此处指提供信息的过程） | some **mechanism**. |
| conditional | /kənˈdɪʃənəl/ | adj. 以……为条件的（此处指基于当期信息） | **conditional** on information period T. |
| probability | /ˌprɑbəˈbɪləti/ | n. 概率（此处指事件发生可能性） | a **probability** of failure. |
| infinitesimal | /ˌɪnfɪnəˈtɛsəməl/ | adj. 极微小的（此处指单期失效概率趋近于零） | it's **infinitesimal** |
| robust | /roʊˈbʌst/ | adj. 强健的（此处指不易失效） | how **robust** |
| conceivable | /kənˈsivəbəl/ | adj. 可以设想的（此处指可考虑的时间范围） | **conceivable** time horizon |
| horizon | /həˈraɪzən/ | n. 范围（此处指分析时间跨度） | time **horizon** |
| operator | /ˈɑpəˌreɪtɚ/ | n. 算子（此处指期望运算） | expectation **operator** here |
| transition | /trænˈzɪʃən/ | n. 转移（此处指状态变化） | a **transition** probability of zero. |
| naive | /naɪˈiv/ | adj. 简化的（此处指基础未细化模型） | a **naive** Markov model |
| factor | /ˈfæktɚ/ | n. 因子（此处指折现乘数） | discount **factor** |
| residual | /rɪˈzɪdʒuəl/ | adj. 剩余的（此处指失效后保留价值） | no **residual** value |
| plateau | /plæˈtoʊ/ | n. 平台期（此处指增长停滞阶段） | reach a **plateau**. |
| hazard | /ˈhæzɚd/ | n. 风险率（此处指一段时间内失效风险） | a **hazard** model |
| reliability | /rɪˌlaɪəˈbɪləti/ | n. 可靠性（此处指持续正常工作的能力） | **reliability** analysis |
| absurdly | /əbˈsɝdli/ | adv. 荒谬地（此处表达演讲者对未采用的评价） | and **absurdly** |
| existence | /ɪɡˈzɪstəns/ | n. 存在（此处指企业整个存续状态） | entire **existence** hinges |
| incentive | /ɪnˈsɛntɪv/ | n. 激励（此处指维持系统的动力） | no more **incentive** to maintain that system. |
| infallible | /ɪnˈfæləbəl/ | adj. 不会出错的（此处指绝对可靠） | it's **infallible**, I say, |
| fallibility | /ˌfælɪˈbɪləti/ | n. 易错性（此处指系统存在失效可能） | things have **fallibility** somewhere. |
| accumulate | /əˈkjumjəˌleɪt/ | v. 累积（此处指小概率风险叠加） | it **accumulates** |
| resume | /rɪˈzum/ | v. 继续（此处指重新开始某事） | gonna **resume** some of Twitter fights. |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. make a case | /meɪk ə keɪs/ | phr. 提出论据（此处指在论文中提出论证） | we **made a case** in a paper |
| phr. turn out to be | /tɝn aʊt tə bi/ | phr. 结果是（此处指最终成为） | may **turn out to be** a currency. |
| phr. spring organically | /sprɪŋ ɔrˈɡænɪkli/ | phr. 自发形成（此处指货币自然出现） | currencies **spring organically** is via uses. |
| phr. be expressed in | /bi ɪkˈsprɛst ɪn/ | phr. 用……表示（此处指以货币计价） | when **expressed in it** |
| phr. at the end of the period | /æt ði ɛnd əv ðə ˈpɪriəd/ | phr. 在期末（此处指未来估值时点） | **at the end of the period**. |
| phr. discount rate | /ˈdɪskaʊnt reɪt/ | phr. 折现率（此处指折算未来现金流的利率） | the **discount rate** may include risk premium |
| phr. cash flow | /ˈkæʃ floʊ/ | phr. 现金流（此处指资产收入） | You got **cash flow**. |
| phr. end up with | /ɛnd ʌp wɪð/ | phr. 最终得到（此处指推导结果） | you **end up with** the following. |
| phr. sell something for | /sɛl ˈsʌmθɪŋ fɔr/ | phr. 以……价格卖出（此处指把资产转卖给他人） | you can **sell it for** to someone else. |
| phr. go back down | /ɡoʊ bæk daʊn/ | phr. 回落（此处指价格下降） | it **goes back down** |
| phr. on top of that | /ɑn tɑp əv ðæt/ | phr. 在此基础上（此处指增加条件） | is **on top of that** an absorbing barrier |
| phr. a little more complicated | /ə ˈlɪtəl mɔr ˈkɑmpləˌkeɪtɪd/ | phr. 稍微复杂一些（此处指分析难度增加） | a **little more complicated** |
| phr. leave it in the ground | /liv ɪt ɪn ðə ɡraʊnd/ | phr. 留在地下（此处指黄金可长期留存） | You **leave it in the ground.** |
| phr. pay a penny | /peɪ ə ˈpɛni/ | phr. 付一分钱（此处指愿为持有黄金付费） | Would I **pay a penny** to hold this gold chain? |
| phr. let me continue | /lɛt mi kənˈtɪnju/ | phr. 让我继续（此处用于接着讲解） | so **let me continue** now with absorbing barrier |
| phr. go to probability one | /ɡoʊ tə ˌprɑbəˈbɪləti wʌn/ | phr. 趋近概率为一（此处指事件几乎必然发生） | going to **go to probability one** of something failing. |
| phr. time to failure | /taɪm tə ˈfeɪljɚ/ | phr. 失效时间（此处指直到故障所需时间） | stopping time as the **time to failure** |
| phr. come back | /kʌm bæk/ | phr. 恢复（此处指失效后不再恢复） | not going to **come back**. |
| phr. as far as I know | /æz fɑr æz aɪ noʊ/ | phr. 据我所知（此处限定认知范围） | **as far as I know** |
| phr. over time | /ˈoʊvɚ taɪm/ | phr. 随着时间推移（此处指风险累积） | **Over time**, it accumulates |
| phr. wait in line | /weɪt ɪn laɪn/ | phr. 排队等候（此处指在边境排队） | I'm **waiting in line** at borders |

## Sentences

1. **And usually, the way currencies spring organically is via uses.**
   - 译：通常，货币通过实际用途自发形成。
   - 要点：`the way ... is ...` 概括某事发生的方式，`via` 引出途径。
2. **A currency is something that**
   - 译：货币是一种……的东西。
   - 要点：`something that ...` 用关系从句补充不定代词；字幕未完，照录。
3. **Now you got to think again: how will**
   - 译：现在你得再想一想：……会怎样？
   - 要点：口语 `got to` 表示必须，冒号后引出问题；原句未完。
4. **That person would buy using the same model.**
   - 译：那个人也会用同一套模型来购买。
   - 要点：`would + 动词` 描述假设结果，`using ...` 作方式状语。
5. **So if an item has a price of infinity**
   - 译：所以，如果某件东西价格无穷大……
   - 要点：`if` 引导条件从句；字幕未完，不补写后半句。
6. **The minute it reaches a plateau of growth**
   - 译：它一达到增长平台期……
   - 要点：`the minute` 可表示“一……就……”，后接从句。
7. **You just don't know where it is.**
   - 译：你只是不知道问题会出在哪里。
   - 要点：`where` 引导间接疑问从句，使用陈述语序。
8. **Whatever you want to say about Bitcoin**
   - 译：无论你想怎样谈论比特币……
   - 要点：`whatever` 引导让步或自由关系结构；字幕接续下文。
9. **So you got to have an infinite chain of idiot at infinity to keep buying it**
   - 译：所以你得有一条无限长的傻瓜链，才能让他们一直买下去。
   - 要点：`have ... to keep doing` 表示需要某条件来持续做某事；原字幕形式照录。
10. **But typically, we always**
   - 译：但通常，我们总是……
   - 要点：`typically` 表示一般规律；字幕未完，不补写后文。
11. **It's always fun because people see me smile.**
   - 译：这总是很有趣，因为人们会看到我在笑。
   - 要点：`see + 宾语 + 动词原形` 表示看到某人做某事，`because` 引出原因。
