# How AI Agents Work： Connectors, MCP & Agent Safety ｜ Stanford CS193T Lecture 5 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / How AI Agents Work： Connectors, MCP & Agent Safety ｜ Stanford CS193T Lecture 5 with Cynthia Bailey（ho00IesajkY）

**背景**：斯坦福 CS193T《Thinking with AI》第 5 讲，讲者 Cynthia Bailey。先讲连接器：它是一组访问权限，让 Claude、ChatGPT、Gemini 能读取邮件、日历与文件并替你操作，背后通过 MCP 接入；模型内部并没有新东西，仍是一个 token 接一个 token 地预测，只是偶尔吐出结构化 JSON 触发工具调用。接着给出智能体的七部分解剖、analyze-act-observe 循环、人在环中与停止条件，以及「大象与金鱼」工作流：先用长对话聊出 4–6 页工作范围，再让没有记忆的金鱼只读该文档提澄清问题，直到不再有疑问。最后戴上悲观安全帽：问「最坏能坏到什么地步、又是谁的权限让它发生」，引出最小权限、人工复核与提示注入。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1108、中文槽 1109–2216，第 k 条与第 k+1108 条时间轴逐字节一致；英文改 157 条、中文改 293 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语断句习惯（ASR 常把一句话切成两三条，所以引文都是单条原样的片段，不做跨条拼接）。精修已改掉的误识这里已是改后形式（英文：`Claud`→`Claude`、`constructor`→`connector`、`Connection manager`→`connector manager`、`attended`→`intended`、`Davis`→`Dave`、`this … days`→`these days`、`1:01`→`101`、`thesuite`→`the suite`、`T s Eliot`→`T.S. Eliot`；中文：agents 的「特工／代理」统一为「智能体」、`克劳德`→`Claude`、`法学硕士`→`LLM`、`双子座`→`Gemini`、LLM/MCP 等保留英文）。仍有 54 条字幕听音存疑未改照录，如 256 `coder`、564 `Dave Resner`、740 `I really have any questions`（疑缺否定词）、967 `in France`、911/913 听众插话片段。全片术语统一：connector→连接器、context→上下文、prompt injection→提示注入、human in the loop→人在环中、least privilege→最小权限、elephant and the goldfish→大象与金鱼。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| anticipate | /ænˈtɪsəpeɪt/ | v. 预料；期待（此处用被动 is much anticipated，指讲座内容大家期待已久） | is much **anticipated** when we really dig into agents |
| distinction | /dɪˈstɪŋkʃən/ | n. 区别；界线（此处指生成式 AI 与智能体式 AI 之间的分野） | **distinction** between generative AI |
| essence | /ˈɛsəns/ | n. 本质；核心（此处指这一区别的关键所在） | so this is really the **essence** of a |
| foresee | /fɔrˈsi/ | v. 预见；事先想到（此处指事先设想执行中会有哪些动作） | what actions do you **foresee** as part of the plan |
| applicable | /ˈæplɪkəbəl/ | adj. 适用的；可套用的（此处指这套思路能套用到别的业务场景） | outlines here could be **applicable** to any business |
| persist | /pərˈsɪst/ | v. 持续存在；保持不变（此处指记忆跨多次会话保留下来） | perhaps **persisting** across sessions |
| indefinitely | /ɪnˈdɛfənətli/ | adv. 无限期地；一直持续（此处指每周反复用、不设终止时间） | be reusing every week **indefinitely** |
| autonomous | /ɔˈtɑnəməs/ | adj. 自主的；自行运转的（此处指智能体自行替我们采取的行动） | those and take more **autonomous** actions on our behalf |
| preference | /ˈprɛfərəns/ | n. 偏好；习惯性倾向（此处指过去订餐攒下的时间、口味偏好） | memory could be past scheduling **preferences** |
| outcome | /ˈaʊtkʌm/ | n. 结果；最终结局（此处指此前几次调用这个智能体的结果） | used and what were the **outcomes** then |
| availability | /əˌveɪləˈbɪləti/ | n. 空闲时间；可用性（此处指先查团队成员什么时候有空） | it needs to first check **availability** |
| hallucinate | /həˈluːsəneɪt/ | v. 产生幻觉；凭空编造（此处指模型把函数名编成不存在的 check weather） | what if it **hallucinated** it as check weather |
| governance | /ˈɡʌvərnəns/ | n. 治理（此处指 AI 政策与 AI 治理这一专业领域） | a special term in AI policy and AI **governance** |
| extent | /ɪkˈstɛnt/ | n. 程度；范围（此处指「人」在回路里还是在回路外的程度） | and see how actually it's the **extent** of human |
| enormous | /ɪˈnɔrməs/ | adj. 巨大的（此处指 Google 那种体量的代码库） | there is an **enormous** code base |
| philosophy | /fəˈlɑsəfi/ | n. 理念；总体思路（此处指这套做法背后的想法，不是「哲学」学科） | but I really think the **philosophy** that he |
| inject | /ɪnˈdʒɛkt/ | v. 注入；插入（此处指启用连接器后往上下文窗口里塞进去的说明文本） | **injected** into your context window is some instructions |
| emit | /ɪˈmɪt/ | v. 输出；发出（此处指模型逐个 token 吐出 JSON 动作请求） | **emit** these JSON action requests that will then |
| dispatch | /dɪˈspætʃ/ | v. 派发；把…发送出去（此处指把解析出的调用真正发给对应连接器） | and then **dispatch** the actual call to |
| compress | /kəmˈprɛs/ | v. 压缩；精简（此处指把六步流程合并缩短） | you can **compress** this workflow |
| truncate | /ˈtrʌŋkeɪt/ | v. 截断；把…裁短（此处指把上下文窗口的内容只留几条来示意） | I've **truncated** it to just a few things of the |
| moderate | /ˈmɑdəreɪt/ | v. 使缓和；调节（此处指把回信语气调和得没那么冲；形容词 moderate 读 /ˈmɑdərət/） | **moderating** the tone of my response |
| anatomy | /əˈnætəmi/ | n. 解剖；结构剖析（此处指逐层拆解 connectors 的构成） | so let's talk about the **anatomy** of connectors |
| realization | /ˌriːələˈzeɪʃən/ | n. 认识；领悟（此处指事后才回过味来的那种领悟） | a **realization** after the fact of how much I've |
| cautionary | /ˈkɔːʃəneri/ | adj. 告诫性的；警示的（此处指用来提醒风险的那类情形） | and then close with some **cautionary** scenarios of |
| discipline | /ˈdɪsəplən/ | n. 学科；专业领域（此处指不同学科／行业，不是「纪律」） | different professions and different **disciplines** in |
| distinguished | /dɪˈstɪŋɡwɪʃt/ | adj. 杰出的；显赫的（此处是头衔 distinguished engineer，资深／杰出工程师） | is a **distinguished** engineer at Google |
| scope | /skoʊp/ | n. 范围；工作范围（此处指要交给智能体执行的任务边界） | important to get the detailed **scope** of work right |
| analogy | /əˈnælədʒi/ | n. 类比，比喻（此处指用「大象记性好」来打比方） | that's the **analogy** that Dave is |
| rubric | /ˈrubrɪk/ | n. 评分标准，评分细则（此处指给最终成果打分的量规） | **rubric** for how you would grade the final project so |
| thorough | /ˈθɜroʊ/ | adj. 详尽的，周密的（此处指需求文档要写得足够周全） | this document be so **thorough** so clear |
| clarify | /ˈklærəfaɪ/ | v. 澄清，进一步说明（此处指智能体不再需要回头问你澄清问题） | have any need for any further **clarifying** |
| whatsoever | /ˌwʌtsoʊˈɛvər/ | adv. 任何，丝毫（与否定词连用加强语气，此处指金鱼完全没有长期记忆） | to lack any long term memory **whatsoever** |
| limitation | /ˌlɪmɪˈteɪʃən/ | n. 局限，短板（此处指「金鱼」没有记忆这个缺陷） | **limitation** becomes actually a benefit for the use |
| exclusively | /ɪkˈsklusɪvli/ | adv. 唯一地，仅仅（此处指金鱼只能依赖那份文档，别无其他信息） | **exclusively** on the detailed scope of work document |
| nitpick | /ˈnɪtpɪk/ | n. 吹毛求疵的小毛病（此处指金鱼挑的刺细到不算问题） | but they are such **nitpicks** that |
| pessimistic | /ˌpɛsəˈmɪstɪk/ | adj. 悲观的（此处指刻意用最坏假设去想后果） | and I want you to really put a **pessimistic** |
| permission | /pərˈmɪʃən/ | n. 权限，许可（此处指给智能体的读、写、删授权） | **permissions** would be associated with those two |
| glean | /ɡlin/ | v. 搜集，打探（此处指上网搜这家公司的信息） | **glean** facts about the company |
| mitigation | /ˌmɪtɪˈɡeɪʃən/ | n. 缓解措施，补救办法（此处指人工复核这类降低风险的做法） | also a human in the loop **mitigation** |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. dig into | /dɪɡ ˈɪntu/ | phr. 深入探究；下功夫钻研（此处指认真讲智能体） | is much anticipated when we really **dig into** agents |
| phr. on one's behalf | /ɑn wʌnz bɪˈhæf/ | phr. 代表某人；替某人（此处指 AI 代你操作） | or take actions **on your behalf** within those tools |
| phr. come up with | /kʌm ˈʌp wɪð/ | phr. 想出；提出（此处指想出几种修改版本） | **come up with** some revisions |
| phr. under the hood | /ˈʌndər ðə ˈhʊd/ | phr. 在引擎盖下→底层；内部机制（此处指看模型内部在干什么） | when we look **under the hood** of |
| phr. in contrast to | /ɪn ˈkɑntræst tu/ | phr. 与…形成对照；比起（此处指跟生成式 AI 对比） | **in contrast to** generative AI than it really is |
| phr. function as | /ˈfʌŋkʃən æz/ | phr. 起…的作用；充当（此处指这段结构化文本相当于一次工具调用） | and that **functions as** a call to these tools |
| phr. make sense | /meɪk ˈsɛns/ | phr. 讲得通；有道理；值得做（此处指「先去查天气」这一步是合理的） | that it might **make sense** in order to |
| phr. make of | /meɪk əv/ | phr. 理解；领会（常与 what 连用：what to make of sth） | you wouldn't know what to **make of** it |
| phr. in terms of | /ɪn ˈtɜrmz əv/ | phr. 就…而言；在…方面（此处指「跟以前的工作说明书相比新在哪」） | **in terms of** difference between what we've |
| phr. run into trouble | /rʌn ˈɪntu ˈtrʌbəl/ | phr. 遇到麻烦；出岔子（此处指约了三次都没成） | and they all **run into trouble** |
| phr. go according to plan | /ɡoʊ əˈkɔrdɪŋ tu ˈplæn/ | phr. 按计划进行；照原计划走 | and that things are still **going according to plan** |
| phr. slot into | /ˈslɑt ˈɪntu/ | phr. 嵌入；安插进（此处指这次改动如何嵌进现有代码库） | **slot into** and potentially change or |
| phr. scope of work | /skoʊp əv wɜrk/ | phr. 工作范围；任务范围说明书（此处指交给智能体的那份详尽范围书） | page long detailed **scope of work** and that scope of work |
| phr. fire off | /ˈfaɪər ɔf/ | phr. 一口气发出（指令、消息）（此处指一次把几个智能体都放出去跑） | you could just **fire off** those agents and they would |
| phr. human in the loop | /ˈhyumən ɪn ðə lup/ | phr. 人在回路中；关键环节由人来把关（此处指人隔几轮就插手检查） | as a **human in the loop** at least every few |
| phr. dial up | /ˈdaɪəl ʌp/ | phr. 调高，加码（程度、戏剧性）（此处指把安全话题的调门调高） | agent safety and I just decided to just **dial up** the |
| phr. out of control | /aʊt əv kənˈtroʊl/ | phr. 失控（超出创造者的掌控） | going **out of control** of its creator |
| phr. free up | /ˈfri ʌp/ | phr. 腾出（磁盘空间、时间） | if I would like to **free up** some space on my laptop |
| phr. go overboard | /ɡoʊ ˌoʊvərˈbɔrd/ | phr. 做过头，走极端（此处指智能体删文件删到失控） | cause it's **gone overboard** |
| phr. red flag | /ˈrɛd ˌflæɡ/ | phr. 危险信号，警示标志（此处指判断 AI 风险时最该警惕的信号） | what is always a **red flag** for risk with AI yeah |
| phr. watch out for | /wɑtʃ aʊt fɔr/ | phr. 当心，留意（此处指在领英上碰到这种 AI 机器人） | so I guess **watch out for** that on LinkedIn |

## Sentences

1. **or take actions on your behalf within those tools**
   - 译：或者代表你在这些工具里执行操作。
   - 要点：on one's behalf 作状语，等于 on behalf of you，「代表／替你」；within those tools 用 within 而不是 in，强调「在某工具的范围内」。动作用 take actions（动宾搭配），与前面的 pull data 共用同一个 can。

2. **reserve for yourself the action of hitting send**
   - 译：把「按下发送」这个动作留给你自己来做。
   - 要点：reserve sth for sb 的双宾语用法：这里 for yourself 被提到长宾语 the action of hitting send 之前（重成分后置），常规语序是 reserve the action of hitting send for yourself；此处的 reserve 是「留给」不是「预订」。the action of + 动名词把动作名词化。

3. **string and scalar parameters should be specified as is**
   - 译：字符串和标量参数应当原样指定。
   - 要点：should be + 过去分词构成被动（parameters 是被指定的对象）；as is 是固定状语词组「原封不动、照原样」，常置句末（send it as is），不要当成 as + be 动词的省略从句。

4. **but all it's going to do is skim it**
   - 译：但它要做的只是把它快速扫一眼。
   - 要点：all + 主语 + be + 不定式 结构中，主语部分含 do 时，be 后的不定式通常省 to：all it's going to do is skim it。写成 is to skim it 反而不自然。

5. **what if it hallucinated it as check weather**
   - 译：要是它把函数名幻觉成了 check weather 怎么办？
   - 要点：what if 后面接陈述语序，不倒装、不加 do（What if it rains?）；hallucinate A as B 是「把 A 幻觉成 B」的搭配，这里第二个 it 指函数名，B 就是模型编出来的 check weather。

6. **so there's a huge amount of context to process**
   - 译：所以有巨量的上下文要处理。
   - 要点：a huge amount of 修饰不可数名词 context，作 there be 的主语，谓语用单数 there's；to process 是不定式后置定语，主动形式表被动义（要被处理的上下文）。

7. **then that is understood as failing the goldfish test**
   - 译：那就会被认定成「没通过金鱼测试」。
   - 要点：be understood as + 动名词 表「被理解为／被判定为……」，介词 as 后面接 -ing 形式而不是 to do；that 指代前面金鱼提出反问的那种情况。

8. **but the point is well taken**
   - 译：不过这个意见提得好，我接受。
   - 要点：the point is well taken 是固定说法，用来回应别人的质疑，相当于「你说到点子上了／这个提醒我收下」，不是「重点被拿走」。

9. **and the other person would think it came from you**
   - 译：而对方会以为这是你发出来的。
   - 要点：would 在此表「在这种假设情形下会」，不是过去将来；think 后省略 that 的宾语从句，从句动词用 came 与 think 呼应，come from 意为「来自某人」。

10. **they are being spammed on LinkedIn by AI bots**
   - 译：他们在领英上正被 AI 机器人刷屏骚扰。
   - 要点：现在进行时的被动 be being + 过去分词，强调「正在被……」；by 引出施动者。spam 由名词活用为动词「向……狂发垃圾信息」。

11. **I wonder how wrong this can really go**
   - 译：我很想知道，这事到底能错到什么地步。
   - 要点：how + 形容词 + can go 表「能变得多……」；I wonder 后接宾语从句用陈述语序（how wrong this can really go，不倒装）。
