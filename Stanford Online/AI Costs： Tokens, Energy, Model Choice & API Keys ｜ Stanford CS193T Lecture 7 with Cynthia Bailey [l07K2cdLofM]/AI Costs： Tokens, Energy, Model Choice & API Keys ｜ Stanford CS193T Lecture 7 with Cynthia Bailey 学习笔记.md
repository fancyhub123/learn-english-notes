# AI Costs： Tokens, Energy, Model Choice & API Keys ｜ Stanford CS193T Lecture 7 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / AI Costs： Tokens, Energy, Model Choice & API Keys ｜ Stanford CS193T Lecture 7 with Cynthia Bailey（l07K2cdLofM）

**背景**：这是斯坦福 CS193T《Thinking with AI》第 7 讲，讲者 Cynthia Bailey。她先逐行解读一份真实的 Claude Code 用量报告：总成本、API 时长、挂钟时长、输入与输出 token，并说明缓存如何复用注意力计算、让缓存读取最高省约 90%。接着讲 AI 的耗电与耗水（Google 自报的中位 Gemini 文本提示约 0.26 毫升水、0.24 瓦时电；图像约为文本的 20–40 倍、视频 1,000–3,000 倍、推理模式约 30 倍），再讲模型选择：延迟会在多步智能体工作流里层层叠加，更大不一定更好。最后是 API 密钥的计费与泄露演示，并以 2026 年中期选举中 AI 数据中心成为议题收尾。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–880、中文槽 881–1760，第 k 条与第 k+880 条时间轴逐字节一致；英文改 173 条、中文改 328 条，逐条依据见视频目录内 `new-sub 字幕精修报告.md`）。下表「原文句子」照抄精修后的英文槽，保留原字幕全小写、句末无标点的口语断句习惯（ASR 常把一句切成两三条，引文都是单条原样片段，不做跨条拼接）。精修已改掉的误识这里已是改后形式：`cash`→cache、`Cloud Code`／`clocode`→Claude Code、`Claude Highq`／`IQ`→Claude Haiku、`epok AI`→Epoch AI、`Q amp a`→Q&A；中文侧统一 token→词元（原「代币」「令牌」）、models→模型（原「型号」）、agent→智能体（原「代理／特工」）、transformer→transformer（原「变压器」）。仍有 27 行听音存疑未改照录，如英文 632 `do a little soapy water`、638 `that kind of uh is care is not`、663 `review goldfish`、823 `elect- uh elections`、302–303 句式重叠、460／467 `Soul Luna Astrid` 与 `GPT6 Astra` 型号拼写不一致、482 `Steele's`；中文 1556 保留海盗语示例片段「ARR the sky be」。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| ambitious | /æmˈbɪʃəs/ | adj. 有雄心的；目标宏大的（此处指期末项目比平时的小练习规模更大） | so if you're doing something more **ambitious** for your |
| consume | /kənˈsum/ | v. 消耗（此处指模型运行时消耗掉的资源） | look at the resources they **consume** |
| encounter | /ɪnˈkaʊntər/ | v. 遇到；碰上（此处指数据中心的请求排队时可能碰上的延迟） | you might **encounter** some delay due to that in the |
| elapse | /ɪˈlæps/ | v. （时间）流逝；过去（此处指从开始会话到现在已经过去的时间） | time that has **elapsed** since you began the session |
| differentiate | /ˌdɪfəˈrɛnʃieɪt/ | v. 区分；区别开（此处指与 CPU 时间等计时方式的区别） | and is **differentiated** from something like CPU time |
| enable | /ɪˈneɪbəl/ | v. 启用；使可用（此处指你在设置里打开的那些工具连接器） | connectors that you have **enabled** |
| squeeze | /skwiz/ | v. 压缩；往下削减（此处指把每条提示要处理的文本量压下来） | in order to **squeeze** down the amount of |
| mechanism | /ˈmɛkənɪzəm/ | n. 机制（此处指 Transformer 里的注意力机制） | but calculating the attention **mechanism** |
| inject | /ɪnˈdʒɛkt/ | v. 注入；塞进去（此处指 skill 的文本被塞进上下文窗口） | related to that skill have been **injected** into |
| incur | /ɪnˈkɜr/ | v. 招致；承担（此处指即使不用那个 skill，也照样会产生这笔额外开销） | you're still **incurring** that overhead cost |
| curate | /ˈkjʊreɪt/ | v. 精心挑选、细心打理（此处指盯住上下文窗口里都放了什么） | making sure you **curate** that carefully |
| thoughtful | /ˈθɔtfəl/ | adj. 深思熟虑的；考虑周到的（此处指挑模型时要多想一步） | **thoughtful** about which models you pick for which tasks |
| abstract | /ˈæbstrækt/ | adj. 抽象的；摸不着的（此处指 token 这种计量看不见实物、有点抽象） | tokens is a little bit **abstract** |
| robust | /roʊˈbʌst/ | adj. 扎实的；有力的（此处指数据不公开，没法把这种讨论做得太扎实） | it's hard to have too **robust** a discussion about |
| extrapolate | /ɪkˈstræpəleɪt/ | v. 外推；据已知推未知（此处指从开源模型的数字推及其它模型） | **extrapolate** and assume the same |
| visibility | /ˌvɪzəˈbɪləti/ | n. 可见性；能见度（此处指外部研究者看不到商用模型内部的训练细节） | researchers don't have **visibility** |
| unfold | /ʌnˈfoʊld/ | v. 展开；逐步显现（此处指推理链在你等答案时一条条显示出来） | that is **unfolding** while |
| unburden | /ˌʌnˈbɜrdən/ | v. 卸下（负担）；倾诉（此处 unburden yourself of sth 指把某些内容从上下文窗口里清出去） | sometimes you want to **unburden** yourself |
| latency | /ˈleɪtənsi/ | n. 延迟；响应时延（此处指结果在模型内部算出来所花的时间） | this is something that we call **latency** |
| metric | /ˈmɛtrɪk/ | n. 指标；度量值（此处指 API 返回的 total duration 这类数值） | this total duration API **metric** that we saw |
| vendor | /ˈvɛndər/ | n. 供应商；厂商（此处指 OpenAI、Anthropic 这类模型提供方） | if you go to one of the big **vendors** like |
| deploy | /dɪˈplɔɪ/ | v. 部署；投入使用（此处指你要上线的东西是一个多智能体工作流） | what you're **deploying** is something that |
| architecture | /ˈɑrkəˌtɛktʃər/ | n. 架构；体系结构（此处指这个助教工具内部各智能体的流程设计） | this is the actual **architecture** of the Wayfinder tool |
| citation | /saɪˈteɪʃən/ | n. 引用；引文出处（此处指回答里给出的课程材料出处） | and it includes **citations** to course materials |
| blatant | /ˈbleɪtənt/ | adj. 赤裸裸的；毫不掩饰的（此处指学生直接开口就要答案） | that checks for very **blatant** asks for the answer |
| weigh | /weɪ/ | v. 权衡；掂量（此处指在能力、规模、成本之间做取舍） | so you have to **weigh** do I want a |
| compliance | /kəmˈplaɪəns/ | n. 合规；遵守规定（此处指研究项目要符合学校与法规要求） | can I make sure I'm in **compliance** on that |
| hallucinate | /həˈlusəneɪt/ | v. 编造；产生幻觉（此处指模型编出不真实的信息，即「幻觉」） | **hallucinate** wrong information |
| nuance | /ˈnuɑns/ | n. 细微差别；微妙之处（此处指需要仔细辨析的地方） | there's not a lot of **nuance** |
| credential | /krəˈdɛnʃəl/ | n. 凭证；登录凭据（此处指账号密码、密钥这类登录凭证） | essentially login **credentials** to an account |
| unworkable | /ʌnˈwɜrkəbəl/ | adj. 行不通的；不可持续实施的（此处指「老师自己掏钱供全班免费用」这个方案一旦撑不住） | if this one became **unworkable** |
| elaborate | /ɪˈlæbərət/ | adj. 精巧复杂的；精心搭建的（此处指老师为课程做的这套 AI Tutor 聊天机器人系统；动词义「详细说明」读 /ɪˈlæbəreɪt/） | and then you enter that into this **elaborate** system |
| absorb | /əbˈzɔrb/ | v. 承担；吸收（成本）（此处指想做工具的人自己扛不下全部费用） | but can't afford to **absorb** the whole cost themselves |
| pitfall | /ˈpɪtfɔl/ | n. 隐患；陷阱（此处指把 API 密钥直接写进网页这类常见安全失误） | a common security **pitfall** that happens |
| integration | /ˌɪntɪˈɡreɪʃən/ | n. 集成；接入（此处指给网站接上 AI 功能） | website have an AI **integration** |
| contentious | /kənˈtɛnʃəs/ | adj. 有争议的；引发争执的（此处指这个巨型数据中心项目在当地争得很凶） | and this was **contentious** both because |
| dispute | /dɪˈspjut/ | v. 反对；对……提出异议（此处指许多居民强烈反对这个项目；名词义读 /ˈdɪspjut/） | very strongly **disputed** by many residents leading to a |
| ballot | /ˈbælət/ | n. 选票；投票表决（此处 ballot measure 指交选民表决的提案） | there were forty one **ballot** measures in ten |
| harness | /ˈhɑrnəs/ | v. 利用；驾驭（情绪、资源）（此处指政客想把选民对数据中心的情绪引到自己的竞选里） | that they could **harness** for their campaigns |
| regulatory | /ˈrɛɡjələtɔri/ | adj. 监管的；法规方面的（此处指他因监管与税的问题把公司从加州搬去德州） | California to Texas over **regulatory** issues and tax |

## Phrases

| 词组 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. ramp up | /ræmp ʌp/ | phr. 扩大；逐步加码（此处指把项目的规模和体量往上做） | to as you **ramp up** the size and scale of your project |
| phr. in light of | /ɪn ˈlaɪt əv/ | phr. 鉴于；考虑到（此处指因为一周前发生的事而临时加了这页幻灯片） | recently **in light of** events one week ago |
| phr. over the course of | /ˈoʊvər ðə kɔrs əv/ | phr. 在……期间；在……过程中（此处指整个会话累计下来） | means **over the course of** this whole session |
| phr. get back to | /ɡɛt ˈbæk tu/ | phr. 回复；答复（此处指模型商量完再回你话） | amongst themselves before they **get back to** you |
| phr. account for | /əˈkaʊnt fər/ | phr. 计入；把……算进来（此处指把插件和 skill 列表占的 token 也算进输入） | **accounting for** plugin and skill listing footprint |
| phr. a piece of advice | /ə ˈpis əv ədˈvaɪs/ | phr. 一条建议（此处指老师给出的一条条忠告；advice 不可数，要计数必须用 a piece of） | these would be some **pieces of advice** |
| phr. carbon footprint | /ˈkɑrbən ˈfʊtprɪnt/ | phr. 碳足迹（此处指一次提问摊到的碳排放） | but water and electricity and **carbon footprint** |
| phr. take something for what it's worth | /teɪk ˈsʌmθɪŋ fər wʌt ɪts ˈwɜrθ/ | phr. 姑且信之；听多少算多少（此处指谷歌自报的数字，仅供参考） | so **take that for what it's worth** |
| phr. put something in context | /pʊt ˈsʌmθɪŋ ɪn ˈkɑntɛkst/ | phr. 放到具体情境里说明；给个参照（此处指拿「看 9 秒电视」来对比） | to **put this in context** |
| phr. open source | /ˈoʊpən ˈsɔrs/ | phr. 开源的（此处指能跑在自己服务器上的模型，可用来推算用量） | same model comparisons for **open source** models |
| phr. set aside | /ˌsɛt əˈsaɪd/ | phr. 搁置一边；先不考虑（此处指暂时把环境与费用上的顾虑放在一边） | even with those concerns **set aside** |
| phr. spit out | /ˈspɪt aʊt/ | phr. 脱口说出；一下子吐出（此处指助教张口就把答案给出去） | the tutor from just **spitting out** the answer |
| phr. compare to | /kəmˈpɛr tu/ | phr. 与……相比（此处指把小一号的模型和大模型拿来比） | how does that **compare to** GPT6 Astra |
| phr. room for | /ˈrum fər/ | phr. 有……的余地（此处指几乎没有什么可以自行解释的空间） | there's not a lot of **room for** interpretation |
| phr. be intended to | /bi ɪnˈtɛndɪd tu/ | phr. 旨在；专为……而设计（此处指 API key 是给程序用、而不是给人用的） | **intended to** be used by a computer program |
| phr. act as | /ˈækt æz/ | phr. 充当；以……的身份行事（此处指让程序以你的身份去调用模型） | so it allows the computer program to **act as** you |
| phr. in terms of | /ɪn ˈtɜrmz əv/ | phr. 从……角度；在……方面（此处指计费方式这一方面给了两个选择） | that it provides two options **in terms of** |
| phr. grapple with | /ˈɡræpəl wɪð/ | phr. 努力应对；设法处理（此处指作者作为授课老师不得不亲自面对的难题） | actually had to **grapple with** |
| phr. knock yourself out | /nɑk jərˈsɛlf aʊt/ | phr. 放开用；尽情去做吧（此处指老师让学生尽管放开用，口语说法） | and then you can just **knock yourself out** |
| phr. tuck away | /tʌk əˈweɪ/ | phr. 藏好；收在看不见的地方（此处指密钥要放到公众视野之外） | properly **tucked away** outside of public view |
| phr. at stake | /æt steɪk/ | phr. 处于关键地位；成为要争的焦点（此处指这类受关注的议题确实在选战中牵扯选票） | high profile issues that was **at stake** |

## Sentences

1. **that is what is being reused in the cache**
   - 译：这就是缓存中被反复复用的那部分
   - 要点：`what` 引导表语从句（相当于 the thing that）；`is being + 过去分词` 是现在进行时的被动语态，强调"此刻正在被复用"，讲技术流程时非常好用。

2. **it depends a great deal on what kind of prompts**
   - 译：这在很大程度上取决于是什么样的提示词
   - 要点：`depend on` 后接由 what 引导的宾语从句，从句用陈述语序（what kind of 直接接名词，谓语在口语里常省略）；`a great deal` 作程度状语修饰 depend，比 very much 书面。

3. **this is how long you spend waiting**
   - 译：这就是你花在等待上的时间
   - 要点：`how long` 引导表语从句（相当于 the amount of time that…）；`spend + 时间 + doing`，spend 接时间时动作必须用动名词 waiting，不能用不定式；说"等多久"就是 spend time waiting for sth。

4. **even if we believe those self reported numbers**
   - 译：即使我们相信这些（谷歌）自己报出来的数字
   - 要点：`even if` 引出让步条件从句表「即使……」，其主句在相邻那条 `so it just goes up from there`；`even if` 承认假设、`even though` 承认事实，别混用。`self-reported` 是"名词+过去分词"式复合形容词作定语。

5. **which would you choose for each of these agents**
   - 译：这几个角色你会分别选哪个模型？
   - 要点：在已知范围内挑选用 which 而不是 what；`each of + 复数名词` 表示「……中的每一个」，谓语按单数处理。

6. **don't put it on a sticky note in a public place**
   - 译：别把它写在便利贴上、搁在公共场合。
   - 要点：否定祈使句 `don't + 动词原形`；`put sth on sth` 表示「把……写在/放在……上」；地点用 in（in a public place 指空间内部）。

7. **as much interaction as they want with these models**
   - 译：想跟这些模型互动多少次就互动多少次。
   - 要点：`as much + 不可数名词 + as + 主语 + want` 表示「想要多少就给多少」，是 as…as 套在不可数名词上的用法；interaction 不可数，搭配介词 with。

8. **because then not only are you incurring costs**
   - 译：因为这样一来，你不仅是在产生费用……
   - 要点：`not only` 置于句首时主句要部分倒装：助动词提前成 `not only are you incurring…`（平铺说法是 `you are not only incurring…`）；`incur costs` 是固定搭配「产生／承担费用」。

9. **it makes the API key visible to the public**
   - 译：它把 API 密钥弄成了谁都看得见的。
   - 要点：`make + 宾语 + 形容词`（形容词作宾补，不加 `to be`）：`makes the key visible`；`visible to sb` 的介词固定用 `to`（不是 `for`），被动形式 `be made visible to…` 同理。

10. **will never make that mistake of leaking your API key**
   - 译：就绝不会再犯把 API 密钥泄露出去这种错。
   - 要点：`make the mistake of doing sth`「犯……的错」：`of` 是介词，后面必须用动名词（`leak` → `leaking`）；同类结构 `have the habit of doing`、`the risk of doing` 都是「名词 + of + doing」。

11. **so maybe we need to look at putting them in space**
   - 译：所以也许我们得考虑把它们放到太空去了。
   - 要点：`look at doing sth` = 「考虑／着手做某事」，`at` 是介词，后面只能接动名词（`putting`，不能写 `look at to put`）；对比 `look to do sth`（指望／打算做）、`look at sth`（看着某物）。
