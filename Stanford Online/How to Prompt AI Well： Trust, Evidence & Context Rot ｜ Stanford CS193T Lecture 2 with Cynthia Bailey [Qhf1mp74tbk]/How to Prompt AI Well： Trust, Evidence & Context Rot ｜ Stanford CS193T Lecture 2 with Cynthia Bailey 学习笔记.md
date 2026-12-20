# How to Prompt AI Well： Trust, Evidence & Context Rot ｜ Stanford CS193T Lecture 2 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / How to Prompt AI Well： Trust, Evidence & Context Rot ｜ Stanford CS193T Lecture 2 with Cynthia Bailey（Qhf1mp74tbk）

**背景**：斯坦福 CS193T《Thinking with AI》第 2 讲，讲者 Cynthia Bailey。上一讲讲模型怎么工作，这一讲讲怎么把提示词写好：先把角色、目标、约束与验收标准说清，让人与模型之间的信任可控；再看系统提示词如何被厂商预先写好并层层注入，以及各家公开提示词与透明度议题；接着是 grounding——用真实文档或样例替换凭空猜测，并逐条核查引用；最后落到 context rot（上下文腐化）：对话越长、上下文越臃肿，模型反而只顾开头和最近几轮、对中段不上心，因此要做上下文窗口的卫生——及时开新对话、把成果压成可复用的提示词、选对模型与力度，别把该自己练的本事全交出去。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1481、中文槽 1482–2962，时间轴逐条逐字节一致；英文改 263 条、中文改 415 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语体；精修已改掉的误识这里已是改后形式（如 `Codd`→Claude、`LNM`/`L L m`→LLM、`Chropic`→Anthropic、`Jensen Wang`→Jensen Huang、`Openai`→OpenAI、`cloud code`→Claude Code、`trading`→training）。仍有 38 条听音存疑未改照录，如 5 条 `how to promote trust`（疑 prompt）、167/168 条跨条的 `the L` + `L m`（疑 LLM）、604 条已改而 990 条 `Codsonic 5`、1293 条 `cloud fable` 型号名不确定未动、1389/1390 条逐字重复。全片术语统一：token→词元、weights→权重、training→训练、system prompt→系统提示词、context rot→上下文腐化。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| prompt | /prɑmpt/ | n. 提示词；指令（此处指你亲手敲进去的那段文字，与系统预设的 system prompt 相对） | you have the **prompt** that you typed |
| context | /ˈkɑntɛkst/ | n. 上下文；语境（此处指模型每次生成时能看到的全部输入，本讲主题就是管好这块空间） | managing the **context** while you're prompting |
| grounding | /ˈɡraʊndɪŋ/ | n. 接地；给模型实据（此处指把真实文档或样例交给 AI，让输出有据可依，是本讲核心术语） | this is a technique called **grounding** |
| hallucination | /həˌlusəˈneɪʃən/ | n. 幻觉；凭空编造（此处指概率生成导致的事实错误，grounding 能降低风险但不能消除） | it can help reduce **hallucinations** |
| expertise | /ˌɛkspərˈtiz/ | n. 专业知识；专长（此处指给 AI 指派专家身份，只能改口吻，不能真的把知识注入权重） | assign an **expertise** role like this |
| delegate | /ˈdɛləɡeɪt/ | v. 分派；委托（delegate sth to sb 把事交给别人做；动词读 /ˈdɛləɡeɪt/，名词读 /ˈdɛləɡət/） | one thing you should never ever **delegate** to AI |
| leverage | /ˈlɛvərɪdʒ/ | v. 利用；借力（比 use 书面，强调借助某种强大能力，此处指借 AI 的统计力） | because then you're **leveraging** all this statistical |
| formidable | /ˈfɔrmɪdəbəl/ | adj. 极强的；令人敬畏的（此处为褒义，形容 AI 的统计能力强大得惊人） | and what it does is it leverages AI's **formidable** |
| mundane | /mʌnˈdeɪn/ | adj. 平淡琐碎的；日常的（此处指系统提示里那些鸡毛蒜皮的规定，与前面极端场景相对） | as well as more **mundane** things like how |
| daunting | /ˈdɑntɪŋ/ | adj. 令人发怵的；望而生畏的（此处说那份详细的需求清单看着就吓人） | but it can be pretty **daunting** |
| constraint | /kənˈstreɪnt/ | n. 限制条件；约束（此处指「不超过两页」这类硬性要求，要事先讲清） | how so any sort of **constraints** like it |
| intern | /ˈɪntɜrn/ | n. 实习生（此处把 AI 比作「聪明又热心的新实习生」，所以要像带新人那样交代清楚） | the AI is a smart but eager new **intern** in your office |
| adhere | /ədˈhɪr/ | v. 遵循；遵守（adhere to sth 必须带介词 to，此处指遵守编程语言的语法规则） | takes people a lot of practice to learn how to **adhere** |
| syntax | /ˈsɪntæks/ | n. 语法；句法（此处指 Python 这类编程语言的语法规则，与自然语言的口语提示相对） | to the **syntax** rules of say Python or C |
| excerpt | /ˈɛksɜrpt/ | n. 节选；片段（此处指她从 Claude 系统提示里摘出来的几句；名词读 /ˈɛksɜrpt/，动词读 /ɛkˈsɜrpt/） | **excerpts** that I think are funny |
| transparency | /trænsˈpɛrənsi/ | n. 透明度；公开披露（此处指 AI 公司主动说明模型怎么训练、怎么运行，是 responsible AI 的核心价值） | we're going to discuss **transparency** |
| eliminate | /ɪˈlɪməneɪt/ | v. 消除；彻底排除（此处强调幻觉只能减风险，不可能完全根除） | but it's not ever going to be fully **eliminated** |
| articulate | /ɑrˈtɪkjəleɪt/ | v. 明确表达出来（此处指那些你自己都没意识到、更说不出口的写作习惯；动词读 /ɑrˈtɪkjəleɪt/，形容词读 /ɑrˈtɪkjələt/） | writing that you may not think to **articulate** |
| elicit | /ɪˈlɪsɪt/ | v. 引出；诱出（此处指向模型提要求，好让它一次就交出你想要的成果） | that I could use in the future to **elicit** this |
| standalone | /ˈstændəloʊn/ | adj. 独立的；自成一体的（此处指一条不依赖前面聊天记录、单独贴进新对话就能用的提示词） | please write a detailed **standalone** prompt |
| distillation | /ˌdɪstəˈleɪʃən/ | n. 提炼；浓缩概括（此处指把一整段来回改稿的对话压缩成一条可复用的提示词） | **distillation** of what you had |
| mitigate | /ˈmɪtəɡeɪt/ | v. 缓解；减轻（此处指减小个人使用 AI 带来的环境影响） | and so this would be advice for **mitigating** that |
| negligible | /ˈnɛɡlədʒəbəl/ | adj. 微不足道的；可忽略不计的（此处说人们普遍以为单次提问的耗能小到不算什么） | is completely **negligible** |
| caution | /ˈkɔʃən/ | v. 告诫；提醒（caution sb about sth 提醒某人注意某事，此处指别去问模型那类它无法回答的问题） | so I just want to **caution** you |
| fundamentally | /ˌfʌndəˈmɛntəli/ | adv. 从根本上；本质上（修饰否定句，强调模型不是不肯说，而是真的拿不到那些信息） | the LLM **fundamentally** does not have access |
| probabilistic | /ˌprɑbəbəˈlɪstɪk/ | adj. 概率性的（此处指下一个词元是按概率挑出来的，不是查表得来的） | **probabilistic** next token prediction |
| bias | /ˈbaɪəs/ | n. 偏见；倾向性（此处用复数 biases，指模型从人类世界的数据里继承来的偏见） | still **biases** inherited from the human world |
| assertion | /əˈsɜrʃən/ | n. 断言；没有证据支撑的说法（此处与 evidence 对举：要证据，不要空口断言） | and my advice is to ask for evidence not **assertions** |
| specificity | /ˌspɛsəˈfɪsəti/ | n. 具体程度；精确度（此处说答案给得极具体，而被引的那篇文档里根本没这个细节） | that fact was known with that much **specificity** |
| scour | /ˈskaʊər/ | v. 仔细搜查；逐一翻查（此处指把每一条引用都点开、挨个核查一遍） | you need to click and **scour** every single one |
| randomness | /ˈrændəmnəs/ | n. 随机性（此处指温度不设为零，随机性就还在，引文就会走样） | its **randomness** is still going to be in there |
| observability | /əbˌzɜrvəˈbɪləti/ | n. 可观测性；可观察程度（此处指收集并解读系统运行证据的能力，是本讲的关键术语） | so **observability** is the capacity to collect and |
| transcript | /ˈtrænskrɪpt/ | n. 文字记录；对话实录（此处指模型的思考过程被摊开成文字，读起来很像对话实录） | but it will very much read like a **transcript** |
| concise | /kənˈsaɪs/ | adj. 简洁的；简明扼要的（此处指模型最后交出的那段收得很紧的答案，与前面一大段思考记录形成对比） | me with that very **concise** answer |
| dilute | /daɪˈlut/ | v. 稀释；削弱（此处指无关的旧记录把上下文里对当前问题的注意力冲淡了） | it simply **dilutes** the focus on your current need |
| outweigh | /ˌaʊtˈweɪ/ | v. 超过；比……分量更重（此处指越堆越厚的上下文记录把网络原本那份随机性盖了过去） | the weight of it **outweighs** more spontaneous |
| hygiene | /ˈhaɪdʒin/ | n. 卫生；（转义）维护习惯（context window hygiene 指有意识地保持上下文窗口整洁有序） | good context window **hygiene** |
| gravitate | /ˈɡrævəˌteɪt/ | v. 被吸引过去；自然趋向（gravitate to / toward sth，此处指模型自然滑向权重更大的那些路径） | it will naturally **gravitate** to those thicker lines |
| atrophy | /ˈætrəfi/ | n. 萎缩；退化（此处指技能因为全交给 AI 做而退化，与 use it or lose it 同一类说法） | **atrophy** by having the AI do everything so I do |
| vulnerable | /ˈvʌlnərəbəl/ | adj. 脆弱的；易受伤害的（此处指依赖帝国技术让人变得更容易失去本事） | Imperial tech and we've made ourselves **vulnerable** |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. spell out | /spɛl aʊt/ | phr. 逐条说清；明确交代（此处说要像带新人一样把目标和规范讲细） | and so on so you really have to **spell out** |
| phr. acceptance criteria | /əkˈsɛptəns kraɪˈtɪriə/ | phr. 验收标准（事先约定「做到什么程度算合格」；criteria 是 criterion 的复数，常与 acceptance 连用） | and a clear **acceptance criteria** or rubric |
| phr. make sense of | /meɪk sɛns əv/ | phr. 理解；弄懂（此处说系统提示写得很高层，但仍相信模型读得懂） | LLM is going to **make sense of** instructions that |
| phr. tear to shreds | /tɛr tə ʃrɛdz/ | phr. 批得体无完肤；撕成碎片（此处指稿子被彻底否掉；句中用被动 torn to shreds） | **torn to shreds** because it didn't meet these |
| phr. scope of work | /skoʊp əv wɜrk/ | phr. 工作范围；工作说明书（缩写 SOW，指项目要交付什么、边界在哪，商务与项目管理高频） | take your best shot at a full **scope of work** |
| phr. pass up | /pæs ʌp/ | phr. 放过；错过（pass up an opportunity 放过机会，比 miss 口语） | never **pass up** an opportunity to |
| phr. conform to | /kənˈfɔrm tu/ | phr. 遵循；符合（conform to a style / a rule，此处问写提示要不要迁就某种文体） | style that you should **conform to** |
| phr. on the part of | /ɑn ðə pɑrt əv/ | phr. 由……所做；在……方面（此处指披露该由开发模型的公司来做） | or **on the part of** companies that develop AI models |
| phr. to the point | /tu ðə pɔɪnt/ | phr. 直截了当；切中要点（very to the point 说话不绕弯，写提示也该如此） | very **to the point** |
| phr. vice versa | /vaɪs ˈvɜrsə/ | phr. 反过来也一样（此处强调该让工具适应人，不是人适应工具） | and not **vice versa** |
| phr. from scratch | /frʌm ˈskrætʃ/ | phr. 从零开始；从头再来（此处指下次从一条空白对话重新开始） | next time starting **from scratch** wouldn't work |
| phr. back and forth | /bæk ənd fɔrθ/ | phr. 来回；反复（此处指你和模型为改稿来回往返的那一串对话） | because you're missing all that **back and forth** |
| phr. as opposed to | /əz əˈpoʊzd tu/ | phr. 而不是；与……相对（此处说英伟达的芯片大量卖去做推理，而不是训练） | for use on inference **as opposed to** training |
| phr. around the clock | /əˌraʊnd ðə ˈklɑk/ | phr. 昼夜不停地；连轴转（此处指数据中心所有处理器全天候运行） | processor **around the clock** for two to four months |
| phr. reflect on | /rɪˈflɛkt ɑn/ | phr. 反思；回顾（reflect on sth，此处指让模型回顾自己刚才逐个词元预测的过程） | LLM to **reflect on** its own past |
| phr. in retrospect | /ɪn ˈrɛtrəspɛkt/ | phr. 回想起来；事后看来（此处指事情过后才想到当初该在提示词里加一句话） | so I had the thought **in retrospect** |
| phr. sanity check | /ˈsænəti tʃɛk/ | phr. 合理性检查；快速验算（此处指在提示词里要求报个总数，用来确认模型真读完了整份文件） | **sanity check** to make sure things are |
| phr. context rot | /ˈkɑntɛkst rɑt/ | phr. 上下文腐化（术语：对话越长、上下文越臃肿，模型表现反而退化的现象） | believe it or not **context rot** |
| phr. stuck in a rut | /stʌk ɪn ə rʌt/ | phr. 陷入老套；卡在一成不变的老路上（此处指聊天越久，模型越被旧记录困住） | on is because it is getting **stuck in a rut** |
| phr. lost in the middle | /lɔst ɪn ðə ˈmɪdəl/ | phr. 中段遗忘（指模型对上下文正中间的信息最不上心这一现象） | see it's like **lost in the middle** phenomenon |
| phr. path of least resistance | /pæθ əv list rɪˈzɪstəns/ | phr. 阻力最小的路；最省力的做法（此处指模型顺着最省力的那些权重路径走） | following the **path of least resistance** |

## Sentences

1. **what do you do when truth and trust really matter**
   - 译：当真相和信任真的攸关时，你该怎么办？
   - 要点：what do you do when… 是提出应对策略的常用问句；matter 在此是不及物动词「要紧、重要」，不是名词「事情」。

2. **I don't think you read the whole PDF Claude**
   - 译：我觉得你根本没读完整个 PDF，Claude。
   - 要点：否定转移：语义上否定的是从句（你读完了），否定词却放在 think 前面；呼语 Claude 放句末，是口语里追加称呼的说法。

3. **and the LLM knows no better than you do**
   - 译：而且模型并不比你更清楚。
   - 要点：know no better than sb 是「并不比某人更清楚」；句末的 do 代替 knows，避免重复动词（助动词替代）。

4. **then you can often get what you want on the first try**
   - 译：那你往往第一次就能拿到想要的结果。
   - 要点：get what you want 是「动词 + 宾语从句」；on the first try「第一次就成」用介词 on，不说 in the first try。

5. **and that would be a fine level of detail to start with**
   - 译：作为起点，这样的细节程度就已经够了。
   - 要点：a fine X to start with「作为起点的合适 X」，would 让判断显得委婉；to start with 指「作为开始」，不是「一开始就」。

6. **only to come back and have something very far off**
   - 译：结果等它回来，交出来的东西却离你要的差得老远。
   - 要点：only to do sth 表「结果却……」的意外结局，常接在主句之后追补；far off 作后置表语，指「偏离要求、离题」。

7. **what you're doing is changing the voice and expression**
   - 译：你做的其实是改变它的口吻和表达方式。
   - 要点：what 引导主语从句 + is + 动名词，构成伪分裂句，把动作提到主语位当话题；change 后直接跟名词表「改变」，不是「换成」。

8. **unnecessarily bulky context can have some downsides**
   - 译：不必要地臃肿的上下文也会带来一些坏处。
   - 要点：副词 unnecessarily 修饰形容词 bulky；have downsides / have upsides 是讨论利弊的高频搭配，分析得失时可直接套用。

9. **she said if I didn't define myself for myself**
   - 译：她说，如果我不亲手定义自己（就会被碾进别人的幻想里）。
   - 要点：引述原话用 she said + 直引语，时态不必后移；if 条件句里用反身代词 myself 把「自己定义自己」压在一个词上，条件先给、结果留到下一句。

10. **you will not know when you are losing skill to AI**
   - 译：你不会知道自己的本事正是在什么时候被 AI 悄悄吃掉的。
   - 要点：when 引导宾语从句作 know 的宾语，从句用陈述语序；not…when 断言的是「连察觉的机会都没有」，比 you don't notice 更强调盲区。

11. **our core mission is to care about how people think**
   - 译：我们的核心使命，就是关心人是怎么思考的。
   - 要点：X's core mission is to do sth 是讲机构宗旨的标准句式；care about 后接 how 引导的宾语从句，介词后的从句仍用陈述语序。
