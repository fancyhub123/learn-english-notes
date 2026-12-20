# AI Memory, RAG & Prompt Injection Explained ｜ Stanford CS193T Lecture 3 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / AI Memory, RAG & Prompt Injection Explained ｜ Stanford CS193T Lecture 3 with Cynthia Bailey（8Ok6ZYILp2Q）

**背景**：斯坦福 CS193T《Thinking with AI》第 3 讲，讲者 Cynthia Bailey。这一讲先看「上下文窗口里到底塞了什么」：ChatGPT、Claude、Gemini 各自的记忆、自定义偏好与工作区，什么时候被保存、什么时候被重新注入；再把整个窗口看成一条连续的 token 流，讲系统提示与用户提示的边界，并摘出各家公开系统提示里那些「别谄媚、别滥用加粗」的条款；接着是 RAG——把外部文档检索进上下文，好处与风险同在，一份坏文档就足以带偏回答；最后落到 prompt injection：网页正文里藏一句指令就能劫持工具，以及 skills、Gems 这类把成段指令打包分发的新形态。结论是：上下文就是新的攻击面，厂商与用户都得盯紧。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1192、中文槽 1193–2384，第 k 条与第 k+1192 条时间轴逐字节一致；英文改 264 条、中文改 313 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语断句习惯（ASR 常把一句话切成两三条，所以引文都是单条原样的片段，不做跨条拼接）。精修已改掉的误识这里已是改后形式（如 `sick offense`→sycophancy、`Claud`/`cloud`/`Clyde`→Claude、`L L m`→LLM、`Cod skill`→Claude skill、`rack`→rag、`notebook Elm`→NotebookLM、`pollyv`→PollEv）；仍有 42 条英文、30 条中文听音存疑未改照录，如 883 条句首残留的 `00:00`、317/318 条 `GPT 5.6 / GPT 6.0` 型号数字、810 条句首的 `8`、1123/1128 条专名 `Logan`/`Odin`、398/399 条跨条的 `s- you / know`。全片术语统一：token→词元、weights→权重、sycophancy→谄媚、prompt injection→提示注入、context window→上下文窗口、rag 一律小写不译「抹布」、Claude/Gemini/NotebookLM 等产品名保留英文。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| mechanism | /ˈmɛkənɪzəm/ | n. 机制，办法（此处指各 AI 工具里用来记住用户偏好的那套机制） | so all major AI tools have some **mechanism** |
| preference | /ˈprɛfərəns/ | n. 偏好，个人喜好（此处指你希望 AI 固定采用的回答风格） | for recording your **preferences** across |
| enthusiastic | /ɪnˌθuziˈæstɪk/ | adj. 热情的，热心的（此处指回答语气要多热情） | like say how **enthusiastic** and |
| essentially | /ɪˈsɛnʃəli/ | adv. 本质上，实际上（此处指这个框里的内容实际上成了系统提示的一部分） | what will **essentially** become part of the system prompt |
| intentional | /ɪnˈtɛnʃənəl/ | adj. 故意的，有意的（此处指那段系统提示像是在故意针对 OpenAI） | something other than **intentional** |
| hypocritical | /ˌhɪpəˈkrɪtɪkəl/ | adj. 虚伪的，双标的（此处指一边自己用加粗、一边叫别人别用格式） | so it's not being **hypocritical** here |
| prose | /proʊz/ | n. 散文，成段文字（此处指用完整句子写成段落、不用列表） | should write in **prose** and paragraphs without lists |
| periodically | /ˌpɪriˈɑdɪkəli/ | adv. 周期性地，每隔一段时间（此处指每三次回答就来一次） | so just **periodically** |
| reiterate | /riˈɪtəreɪt/ | v. 重申，反复说明（此处指不用每次都把这些偏好重讲一遍） | **reiterate** them every time you prompt |
| glean | /ɡlin/ | v. 一点点收集，搜集（信息）（此处指工具从聊天里自动抓取关于你的信息） | have some form where they automatically **glean** |
| incorporate | /ɪnˈkɔrpəreɪt/ | v. 纳入，并入（此处指把记住的信息放进上下文里） | and will **incorporate** that into the context |
| vendor | /ˈvɛndər/ | n. 供应商，厂商（此处指提供这些 AI 产品的各家厂商） | and depending on the **vendor** |
| contiguous | /kənˈtɪɡjuəs/ | adj. 连续的，连成一片的（此处指整个上下文其实是一长串连续的 token） | one big long **contiguous** piece of |
| divulge | /dɪˈvʌldʒ/ | v. 泄露，透露（此处指下一代模型把训练数据里的私人信息说出来） | **divulged** by the OpenAI's next model is exceedingly low |
| sway | /sweɪ/ | v. 影响，左右（判断/结果）；使动摇（此处指坏信息会不成比例地影响结果） | it could disproportionately **sway** and |
| chameleon | /kəˈmiliən/ | n. 变色龙（此处比喻一遇新资料就改口的模型） | Adaptable **chameleon** or stubborn sloth |
| stubborn | /ˈstʌbərn/ | adj. 固执的，不肯让步的（此处指模型拒绝改口、死守训练数据里的说法） | can come up is called the **stubborn** sloth |
| override | /ˌoʊvərˈraɪd/ | v. 推翻，压过，无视（此处指用户拿 RAG 里的东西硬压过模型原本的说法） | you are trying hard to **override** what is out there on |
| inadvertently | /ˌɪnədˈvɜrtəntli/ | adv. 无意中，不经意地（此处指不小心把一份坏文档混进了资料库） | **inadvertently** included in your data |
| resilience | /rɪˈzɪljəns/ | n. 抵抗力，韧性（此处指模型对资料库里坏信息的抵抗力） | that would be some **resilience** to what I |
| consolidate | /kənˈsɑlɪdeɪt/ | v. 集中，聚合，巩固（此处指权力集中到少数几家模型公司手里） | power **consolidates** in just a few |
| inevitably | /ɪˈnɛvɪtəbli/ | adv. 不可避免地，必然（此处指公司的立场会不由自主地被固化进工具里） | and their viewpoints **inevitably** become |
| robust | /roʊˈbʌst/ | adj. 扎实的，稳健的，经得起推敲的（此处指一份写得到位的详细工作范围） | coming up with a really **robust** detailed scope of |
| omission | /oʊˈmɪʃən/ | n. 遗漏，缺席（此处指这份清单里故意没列 OpenAI） | you'll notice the **omission** of OpenAI |
| rigid | /ˈrɪdʒɪd/ | adj. 死板的，毫不通融的（此处指斯坦福对校名 logo 用法的规定极其严格） | extraordinarily **rigid** and detailed |
| caveat | /ˈkæviɑt/ | n. 提醒，告诫，注意事项（此处指得照惯例加一句「来源不明的 skill 要当心」） | have to tack on the standard **caveat** to be very |
| candid | /ˈkændɪd/ | adj. 坦率的，直言不讳的（此处指故意说是替别人问的，反而能换到更不客气的意见） | a little bit more **candid** advice on this |
| arise | /əˈraɪz/ | v. 出现，发生（此处指这类讨论中可能出现的安全问题） | security issue that can **arise** in this discussion |
| havoc | /ˈhævək/ | n. 大破坏，混乱（此处指恶意软件给电脑造成的严重破坏） | prevent malware from causing a lot of **havoc** |
| excessive | /ɪkˈsɛsɪv/ | adj. 过度的，过多的（此处指系统提示禁止滥用粗体） | no **excessive** bold of things |
| breadth | /brɛdθ/ | n. 广度，范围（此处指提示注入能造成的危害范围之广） | safety features shows the **breadth** of |
| facilitate | /fəˈsɪləˌteɪt/ | v. 助长，为……提供便利（此处指给自伤行为提供便利） | people or **facilitates** self harm |
| provoke | /prəˈvoʊk/ | v. 挑动，激起（此处指诱使模型做它本被设计来抗拒的事） | figure out how can they **provoke** it to do things |
| blurry | /ˈblɜri/ | adj. 模糊的，不清楚的（此处指系统提示与用户提示的界限） | there may be **blurry** boundaries between |
| vulnerability | /ˌvʌlnərəˈbɪləti/ | n. 漏洞，薄弱点（此处指模型联网检索时被利用的漏洞） | so this is a **vulnerability** |
| retrieve | /rɪˈtriv/ | v. 取回，检索（此处指把网页文档取进上下文窗口） | once you **retrieve** a document |
| exploit | /ˈɛksplɔɪt/ | n. 漏洞利用手法，攻击（此处指借邮件连接实施的攻击） | it can't do that **exploit** |
| malicious | /məˈlɪʃəs/ | adj. 恶意的（此处指技能里被夹带的恶意指令） | could be **malicious** behavior |
| combat | /kəmˈbæt/ | v. 对抗，打击（此处指厂商主动防范提示注入） | try to actively **combat** that |
| rudimentary | /ˌrudəˈmɛntəri/ | adj. 初步的，最基础的（此处指把文档直接丢进对话的简易做法） | you are doing a **rudimentary** form of rag |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. dial back | /ˈdaɪəl bæk/ | phr. 调低，收敛（此处指把 emoji 的用量调少） | if you want to **dial back** the amount of |
| phr. lean into | /ˈlin ˈɪntu/ | phr. 主动往…靠，拥抱（此处指故意多来点 AI 味的那套风格） | and actually **lean into** some of the AI style so |
| phr. switch over to | /ˈswɪtʃ ˈoʊvər tu/ | phr. 切换到，转而改用（此处指从 ChatGPT 换到别的产品） | and but now you want to **switch over to** |
| phr. squeeze into | /ˈskwiz ˈɪntu/ | phr. 挤进，硬塞进（此处指系统提示被硬塞进上下文窗口） | above your own prompt and **squeezed into** that context |
| phr. on your behalf | /ɑn jʊr bɪˈhæf/ | phr. 代表你，替你（此处指工具替你发起网页搜索） | by the tool **on your behalf** during the session |
| phr. in terms of | /ɪn ˈtɜrmz əv/ | phr. 在…方面，就…而言（此处指这张图在细节上画得过于具体） | little over specific **in terms of** exactly what is |
| phr. in response to | /ɪn rɪˈspɑns tu/ | phr. 针对…，为回应…（此处指针对上面那个隐私担忧） | **in response to** that concern |
| phr. come back to | /ˈkʌm ˈbæk tu/ | phr. 回头再讲，再回到（某个话题）（此处指稍后再解释这意味着什么） | and we'll **come back to** what that means in a little bit |
| phr. all too eager to | /ɔl tu ˈiɡər tu/ | phr. 太急于（做某事），巴不得（all too + adj. 表示「实在过于……」，此处指模型太急着相信资料库里的坏信息） | the system is **all too eager to** believe it |
| phr. two sides of the same coin | /tu ˈsaɪdz əv ðə seɪm kɔɪn/ | phr. 同一件事的两面，一体两面（此处指「变色龙」和「树懒」两种毛病其实是一回事的两端） | yeah they're really **two sides of the same coin** right |
| phr. poison pill | /ˈpɔɪzən pɪl/ | phr. 毒丸；有害的东西（此处指混进资料库里那份坏文档） | this one kind of **poison pill** that you |
| phr. bake into | /beɪk ˈɪntu/ | phr. 固化进，被写死进（此处指公司的立场不知不觉被固化进大家天天用的工具里） | **baked into** these tools that we all use |
| phr. keep track of | /kip træk əv/ | phr. 记住并跟踪，把……记在账上（此处指平台替你保存那一大串复杂指令） | **keeping track of** your complex instructions |
| phr. adhere to | /ədˈhɪr tu/ | phr. 遵守，遵循（规则、标准）（此处指新做的物料要符合那一整套校名标识规范） | materials that **adhere to** all these rules |
| phr. free rein | /fri reɪn/ | phr. 放手，自由发挥的余地（此处指不给例句，让模型自己放开想更多点子；rein 是缰绳，别写成 reign） | have a little bit more **free rein** to come |
| phr. that said | /ðæt sɛd/ | phr. 话虽如此（此处用来承接上文并转折补充） | **that said** remember that output tokens includes |
| phr. put in place | /pʊt ɪn ˈpleɪs/ | phr. 设立并落实（此处指系统提示里设下的安全防护） | guards **put in place** in the system prompt |
| phr. call attention to | /kɔl əˈtɛnʃən tu/ | phr. 提醒注意，引起对……的注意（此处指点出两种提示的边界问题） | once I **called attention to** the fact that |
| phr. go off the rails | /ɡoʊ ɔf ðə ˈreɪlz/ | phr. 失控，偏离正轨（此处指场景开始失控的地方） | the place where that scenario really **goes off the rails** |
| phr. at worst | /æt wɜrst/ | phr. 往最坏处说，最坏情况下（此处指危害最多也就是回复文本出问题） | the harm is limited to **at worst** the response text |
| phr. come into play | /kʌm ˈɪntu ˈpleɪ/ | phr. 开始起作用，派上用场（此处指 RAG 主要在什么时候登场） | drink from or is rag mostly **come into play** |

## Sentences

1. **then you have a number of options available to you**
   - 译：然后你会有一批可以用的选项。
   - 要点：a number of 后接复数名词，表示「相当多的」；available to you 是形容词短语后置作宾语 options 的定语，中文里要说成「给你用的选项」。

2. **and it may alter how it responds to you later on**
   - 译：而且它可能会改变它之后回应你的方式。
   - 要点：alter 后面可以直接跟 how 引导的宾语从句（how it responds to you = 它回应你的方式），中文要拆成「…的方式」；later on 放句尾表示「以后、之后」。

3. **that will vary based on the product that you're using**
   - 译：这一点会随你所用产品的不同而不同。
   - 要点：vary based on… 表示「随…而不同」，based on 是分词式介词；that you're using 用现在进行时表当事人当下在用，不是此刻正在进行的动作。

4. **it's hard to say it's ever going to be zero**
   - 译：很难说它会降到零。
   - 要点：it's hard to say 后直接跟 (that) 宾语从句，that 可以省略；ever 除用于否定、疑问、条件句外，也能在肯定句里表示「有朝一日真的会」。

5. **you do want to think about the quality of your sources**
   - 译：你确实得考虑一下资料来源的质量。
   - 要点：肯定句里用 do + 动词原形（you do want to…）表示强调，用来回应「反正空间无限、随便塞」的预设；去掉 do 就只是平铺直叙。

6. **that is a tendency and not a guarantee**
   - 译：那是一种倾向，而不是保证。
   - 要点：A and not B 用 and not 直接否掉后一项，比 A but not B 更利落书面，适合用来给结论划边界（倾向 ≠ 保证）。

7. **this is what I want you to accept as truth**
   - 译：这就是我要你当作事实接受下来的东西。
   - 要点：This is what + 从句把宾语提出来当话题；accept A as B（把 A 当作 B）是固定搭配，as 后面接名词或形容词。

8. **you could save that configuration for the future**
   - 译：你可以把那套配置存下来，以后还能接着用。
   - 要点：save sth for the future 存起来留待将来用；could 在这里是「可以」的建议语气，不是过去式。

9. **I'm not allowed to search the web**
   - 译：我不被允许上网搜索。
   - 要点：be allowed to do sth 的否定式表示「不被允许做某事」；用被动语态不说出是谁允许，正是描述工具权限受限时的自然说法。

10. **the danger of prompt injection gets much worse**
   - 译：提示注入的危险会变得更严重得多。
   - 要点：get + 比较级 表示「变得……」，much 修饰比较级 worse；the danger of + 名词 用 of 引出危险所指的对象。

11. **I've known about it for some years now**
   - 译：这件事我已经知道好几年了。
   - 要点：现在完成时 + for some years now 表示从过去持续到现在；know about sth 是「对某事有所了解」，不等于 know sb「认识某人」。
