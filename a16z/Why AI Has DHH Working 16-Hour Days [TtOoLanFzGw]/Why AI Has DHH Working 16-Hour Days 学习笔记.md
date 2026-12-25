# Why AI Has DHH Working 16-Hour Days · 英语学习笔记

> 来源：a16z / Why AI Has DHH Working 16-Hour Days（TtOoLanFzGw）

**背景**：a16z 播客请来 David Heinemeier Hansson（DHH，37signals 创始人、Ruby on Rails 作者），与 a16z 普通合伙人 Martin Casado、Anish Acharya 对谈（主持人 Erik Torenberg）。他解释为什么要做 Omarchy——一个「智能体优先」的 Linux 发行版：命令行、配置文件、详细报错这些当年让 Linux 难上手的东西，如今反而让它格外适合 AI agent；代码一旦变得极便宜，延续数十年的平台锁定就守不住。如果代码俯拾皆是，什么还值钱？他的答案是品味、手艺，和死磕最后 2% 的那股劲。话题还包括第三个移动平台为何总夭折、开放模型与前沿实验室、大公司吞掉价值链，以及匿名黑客与 90 年代 demo 文化的回归。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块单文件：共 2940 条，英文 1–1470、中文 1471–2940，中文编号 = 英文编号 + 1470）。英文按语音切成很短的片段，单条常只是半句话，本笔记「原文句子」一律照抄某一条的原样切割与大小写，不跨条拼接、不补标点；中文槽为逐条直译，仅用于核对理解，本笔记不引用。精修共改英文 175 条、中文 337 条，逐条明细与「待人工听音」清单见视频目录的 `new-sub 字幕精修报告.md`。已知误识照录（未改，讲解处点出）：第 489 条 `a mute` 疑为 `moat`（护城河）、第 673 条 `ASCII test` 疑为 `acid test`、第 628 条 `Luna` 疑为 `Llama`、第 11 条 `beta 4`（疑为某个系统版本）；第 450 条英文槽混入汉字「索尔」（疑为模型名）、第 787 条混入「Ch耶稣」（疑为 Christ）；共 42 条英文、40 条中文列在待人工听音。

## 一、单词 Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| delusional | /dɪˈluʒənəl/ | adj. 自欺的、妄想的（此处指还以为代码有护城河的人是自欺） | moat in source code are **delusional** |
| inscrutable | /ɪnˈskrutəbəl/ | adj. 难以看懂的、莫名其妙的（此处指 Linux 的报错信息让人摸不着头脑） | and it's got **inscrutable** error messages |
| remarkable | /rɪˈmɑrkəbəl/ | adj. 惊人的、非凡的（此处指用 agent 改系统能做到的事很惊人） | it's really **remarkable** what you can do |
| unfit | /ʌnˈfɪt/ | adj. 不适合的、不能胜任的（此处指 macOS 和 Windows 都不适合 agent 时代） | macos and Windows are just **unfit** for the age of agents |
| malleable | /ˈmæliəbəl/ | adj. 可塑的、可被随意改动的（此处指整个系统都能自己改） | entire operating system is **malleable** |
| revenue | /ˈrɛvənu/ | n. 营收、收入（此处指两家公司从别人生意里抽走的 30%） | **revenue** from everyone else's business between them |
| advocate | /ˈædvəkeɪt/ | v. 公开拥护、为……发声（此处指他多年来替苹果说话） | had been **advocating** for apple for decades |
| scarcely | /ˈskɛrsli/ | adv. 几乎不、简直不（此处指「我简直不敢相信这会成真」） | **scarcely** believe would be possible |
| precipice | /ˈprɛsɪpɪs/ | n. 悬崖边缘、险境（此处指 AI 正站在同一个悬崖边上） | and I think we are at that **precipice** with AI right now |
| traction | /ˈtrækʃən/ | n. （产品获得的）势头、市场响应（原义"牵引力"） | seeing the **traction** we've gained with this |
| obligation | /ˌɑbləˈɡeɪʃən/ | n. 义务、责任（此处指"我们有责任往前推"） | so we have this **obligation** to push in |
| sophisticated | /səˈfɪstəˌkeɪtɪd/ | adj. 精密的、水平极高的（此处指 demo 作品复杂精妙） | some of the most **sophisticated** |
| mutate | /ˈmjuˌteɪt/ | v. 变异、实时变形（此处指软件边用边改、实时变化） | everything is just going to **mutate** live |
| prophecy | /ˈprɑfəsi/ | n. 预言（此处指「Linux 桌面元年」流传 25 年的说法） | to finally make the **prophecy** come true after 25 years |
| ecosystem | /ˈikoʊˌsɪstəm/ | n. 生态系统（此处指苹果整套软硬件与开发者生态） | and then just stayed in that **ecosystem** right up |
| flop | /flɑp/ | n. 失败之作、大败笔（此处指苹果靠抽 30% 过得太舒服，就算推出一个惨败的产品也无所谓） | you can launch a huge **flop** |
| motivate | /ˈmoʊtəˌveɪt/ | v. 促使、驱动（此处指促使大批人转向 Linux） | **motivate** droves of people to switch to Linux |
| accelerate | /əkˈsɛləˌreɪt/ | v. 加速（此处指用 agent 加快 Omarchy 自身的开发） | and we're using that to **accelerate** the |
| bullish | /ˈbʊlɪʃ/ | adj. 看好的、乐观的（此处指他非常看好 agent 时代） | so I'm extremely **bullish** on the idea that |
| remap | /ˌriˈmæp/ | v. 重新映射、改键位（此处指改快捷键） | if you want to **remap** the hot keys to go |
| deficit | /ˈdɛfəsɪt/ | n. 短板、亏缺（此处指 Linux 历史上的三大缺陷） | so all these historic **deficits** for |
| duopoly | /duˈɑpəli/ | n. 双头垄断（此处指苹果与谷歌两家把持移动市场） | we've had a **duopoly** |
| replicate | /ˈrɛplɪˌkeɪt/ | v. 复制、复刻（此处指一个人两周内复刻出 Lightroom） | **replicated** all of Lightroom |
| steer | /stɪr/ | v. 操控、引导（此处指会驱动这些 agent 的人） | anyone who can **steer** these agents can |
| intricacy | /ˈɪntrɪkəsi/ | n. 复杂之处、繁琐细节（此处指 Photoshop 那些要学很久的门道） | **intricacies** of Photoshop |
| phenomenal | /fəˈnɑmənəl/ | adj. 极好的、了不起的（此处指 agent 会做得非常出色） | and the agent's gonna do a **phenomenal** job |
| eradicate | /ɪˈrædɪˌkeɪt/ | v. 消灭、根除（此处指整类应用会被替代掉） | **eradicate** entire classes of applications |
| craftsman | /ˈkræftsmən/ | n. 匠人、手艺精湛的人（此处指对方一直是手工打磨的代表） | cause I've always viewed you as such a **craftsman** |
| ergonomics | /ˌɝkəˈnɑmɪks/ | n. 人体工学、使用体验（此处指软件用起来的手感） | your **ergonomics** are so good |
| tweak | /twik/ | n. 微调、小改动（此处指游戏里对单位数值的小调整） | it's like these minor **tweaks** |
| perfectionism | /pərˈfɛkʃənɪzəm/ | n. 完美主义（此处指他把追求完美的劲头全灌进软件里） | more of my **perfectionism** into the software |
| craftsmanship | /ˈkræftsmənʃɪp/ | n. 工匠精神；精湛手艺（此处指一点点打磨细节的手艺劲） | that **craftsmanship** of let's just |
| gratifying | /ˈɡrætəˌfaɪɪŋ/ | adj. 令人满足的、最有成就感的（此处指 vibe coding 项目做到前 80% 时那种满足感） | get to the most **gratifying** for some maybe even |
| coordination | /koʊˌɔrdəˈneɪʃən/ | n. 协调、统筹（此处指调度一支 AI 队伍的内部协调成本） | with no **coordination** cost |
| saturated | /ˈsætʃəˌreɪtɪd/ | adj. 饱和的、用到极限的（此处指自己能推进的产能已经用满） | I am **saturated** in terms |
| savor | /ˈseɪvər/ | v. 细细品味、珍惜（此处指珍惜人类还对流程有加成的那一瞬间） | so I'm **savoring** this moment where the human |
| embody | /ɪmˈbɑdi/ | v. 具象化、使成形（此处指让 AI 买零件给自己造出身体） | buy all of the stuff it needs to **embody** itself |
| eavesdrop | /ˈivzˌdrɑp/ | v. 窃听、偷听（此处指政府想监听所有通信） | how are we going to **eavesdrop** on everything |
| perverse | /pərˈvɜrs/ | adj. 违背常理的、扭曲的（此处指这种"只多赚一点"的逻辑很变态） | and to me that's **perverse** |
| dystopian | /dɪsˈtoʊpiən/ | adj. 反乌托邦的、令人不安的（此处指一家吃掉 99% 价值的格局） | that is **dystopian** when you capture |

## 二、词组 Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. muddy the waters | /ˈmʌdi ðə ˈwɔtərz/ | phr. 把局面搅浑、使更难分辨（此处指这类争论把生态问题弄得更模糊） | **muddying the waters** of their ecosystems versus AI |
| phr. off the rails | /ɔf ðə reɪlz/ | phr. 失控、走偏（此处指苹果偏离了正轨） | until apple drove **off the rails** and got |
| phr. die on the vine | /daɪ ɑn ðə ˈvaɪn/ | phr. 半路夭折、还没长成就死掉（此处指 Windows Phone 因为缺应用而失败） | so that **died on the vine** |
| phr. come up with | /kʌm ʌp wɪð/ | phr. 想出、做出来（此处指总会有人把缺的应用做出来） | someone is going to **come up with** it |
| phr. take off | /teɪk ɔf/ | phr. 突然火起来、起飞（此处指 Omarchy 一下爆红） | thing that's now **taking off** like crazy |
| phr. soak in | /soʊk ɪn/ | phr. 沉浸其中、慢慢体会（此处指真用上五分钟体会到那种感觉） | if they've really **soaked in** it for five minutes |
| phr. over the course of | /ˈoʊvər ðə kɔrs əv/ | phr. 在……的一段时间里（此处指在大约两周里） | **over the course of** like two weeks |
| phr. divorced from | /dɪˈvɔrst frəm/ | phr. 与……脱节、不相干（此处指这些改动与代码行数无关） | that are kind of **divorced from** the lines of code |
| phr. unheard of | /ʌnˈhɝd əv/ | phr. 前所未有的、闻所未闻（此处指以前绝不可能发生） | that's completely **unheard of** |
| phr. get good at | /ɡɛt ɡʊd æt/ | phr. 练到精通、擅长（此处指要花好几年才练熟） | in some cases years **getting good at** |
| phr. plow into | /plaʊ ˈɪntu/ | phr. 大把投进、砸进（此处指资金全部砸给开发者） | where all the money just **plowed into** developers |
| phr. a blink of an eye | /ə blɪŋk əv ən aɪ/ | phr. 一眨眼的工夫、极短的时间（此处指人类对流程还有加成的时间只剩一眨眼） | for maybe **a blink of an eye** is still |
| phr. subscribe to | /səbˈskraɪb tu/ | phr. 认同、接受（某种观点） | I don't **subscribe to** that at all |
| phr. leave sb to their own devices | /liv ˈsʌmbədi tə ðɛr oʊn dɪˈvaɪsɪz/ | phr. 任由某人自行其是、不加管束 | **left to their own devices** |
| phr. a feature not a bug | /ə ˈfitʃər nɑt ə bʌɡ/ | phr. 是特性而非缺陷（本该如此，不是毛病） | and in fact I think it's **a feature not a bug** |
| phr. delusions of grandeur | /dɪˈluʒənz əv ˈɡrændʒər/ | phr. 妄自尊大、自命不凡的狂想 | course you're gonna get **delusions of grandeur** |
| phr. lean into | /lin ˈɪntu/ | phr. 主动投身进去、往……上靠（此处指"他们不喜欢的那派人反倒先做起来了"） | people they didn't like **leaned into** this first |
| phr. build up | /bɪld ʌp/ | phr. 逐步建立起、积累出（此处指 macos 花了二十年攒出的位置） | decades **building up** this position with macos |
| phr. within the realm of the possible | /wɪˈðɪn ðə rɛlm əv ðə ˈpɑsəbəl/ | phr. 在可能的范围之内、不算离谱 | 10% a year is **within the realm of the possible** |
| phr. at the forefront of | /ət ðə ˈfɔrfrʌnt əv/ | phr. 处在……的最前沿 | suddenly **at the forefront of** everything |
| phr. gobble up | /ˈɡɑbəl ʌp/ | phr. 大口吞掉、被大企业吞并（此处指前沿的活儿被大公司吃掉） | forward just got **gobbled up** by the big companies |

## 三、经典句子 Sentences

1. **you don't even have to innovate**
   - 译：你甚至都不用创新。
   - 要点：`don't even have to` 的层次是「连……都不必」，`even` 插在否定助动词之后、实义动词之前；`have to` 的否定是「不必」而不是「不能」。
2. **when was the last time I opened a word processor**
   - 译：我上一次打开文字处理软件是什么时候？
   - 要点：`When was the last time + 过去式` 是反问式「早就不做了」的结构，比 `I never ...` 更有画面感。
3. **and we can move forward at this lightning pace**
   - 译：我们还能以这种闪电般的速度往前推。
   - 要点：速度用介词 at（at a … pace / at this rate），lightning 作定语修饰 pace；move forward 是不及物的"推进"。
4. **and I just find that personally completely intolerable**
   - 译：我个人觉得这事完全无法忍受。
   - 要点：find + 宾语 + 形容词作宾补；personally、completely 两个副词的语序（主观副词在前、程度副词贴近形容词）可照搬。
5. **it is either open source or bust**
   - 译：要么开源，要么免谈。
   - 要点：either A or B 表二者必居其一；or bust 是口语固定结尾（"别的都不要"），直接跟在名词或目标词后面。
6. **because that's just how capitalism works**
   - 译：因为资本主义就是这么运作的。
   - 要点：that's just how + 从句，how 引导表语从句，是解释"事情本就如此"的高频口语句型。
7. **I think that is a bad path to go down**
   - 译：我觉得那是条很糟糕的路。
   - 要点：不定式 to go down 后置修饰 path（a path to go down），不是句子谓语；go down a path 用"走下去"的意象表示选择某条路线，表态框架是 I think that is …
8. **we gotta lean forward into it**
   - 译：我们得主动往这件事里迎上去。
   - 要点：gotta 是 have got to 的口语缩略，后面直接跟动词原形；lean forward into sth 借"身体前倾"的意象表示主动迎上去，比 accept / embrace 更有画面。
9. **but there is only one way forward**
   - 译：但往前走只有一条路。
   - 要点：way 后面直接跟副词 forward（不是 way of doing），there is only one way forward 是"唯一出路"的固定说法；句首 but 承接前面的让步。
10. **we're returning it to the hacker culture**
   - 译：我们正在把它还给黑客文化。
   - 要点：return sth to sb/sth 双宾结构；现在进行时表示正在发生的趋势；it 回指上文的那些被大公司垄断的领域。
11. **computers should be a little mysterious**
   - 译：电脑本该带点神秘感。
   - 要点：这里的 should 表"事物本该有的样子"（应然主张），不是"必须做"；a little 直接修饰形容词表"有一点"，语气比 very 轻。

