# Staying Sharp： How to Use AI for Learning ｜ Stanford CS193T Lecture 8 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / Staying Sharp： How to Use AI for Learning ｜ Stanford CS193T Lecture 8 with Cynthia Bailey（RMt6D0oxBDg）

**背景**：这是斯坦福 CS193T《Thinking with AI》的第 8 讲，讲者 Cynthia Bailey 是斯坦福计算机系高级讲师，也曾在美国参议院做过 AI 政策研究员。本讲只回答一个问题：你用 AI 的方式，到底是在帮你学，还是在悄悄替你学？她先梳理 AI 在学习里能扮演的角色（概念讲解者、练习题生成器、评分者、无障碍辅助），提出判断标准——好的 AI 用法应该让你在一件事上花更多时间、更费劲、挣扎得更多，就像一位好的私人教练。接着她介绍布鲁姆分类法（Bloom's Taxonomy）、迁移（transfer）、有成效的挣扎（productive struggle）和期望失败（expectation failure），示范怎么给 AI 写提示词让它来挑战你；最后落到三件可操作的事：记一份 AI 依赖日志、划定自己的「不可外包区」、把 AI 使用像营养成分表一样具体地披露出去。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1170、中文槽 1171–2340，时间轴逐条一致；英文改 139 条、中文改 272 条）。表中「原文句子」一律照抄精修后的英文槽，保持原字幕全小写、句末不打标点的口语体；原字幕为自动字幕，仍有 15 条听音存疑未改（如 74 条 `my list is completely comprehensive` 疑漏 not、893 条 `we used Codd` 疑为 Claude、1043 条 `copilot in order to copyright`），照录原文并在括注处指出；另有 3 条整条只有语气词（510 / 819 / 1147）按精修规则保留原样。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| transfer | /ˈtrænsfɜr/ | n. 迁移；举一反三的能力（此处指把一种情境里学到的本领用到另一种情境上） | the next one is **transfer** |
| struggle | /ˈstrʌɡəl/ | v. 费力琢磨；苦撑（此处指用 AI 也要让自己更费劲，而不是更省事） | work harder and **struggle** more |
| maximize | /ˈmæksəmaɪz/ | v. 使最大化（此处指让学习效果最大化） | to **maximize** your learning |
| preserve | /prɪˈzɜrv/ | v. 保住；保留（此处指别让 AI 磨掉你原本的表达） | and then we'll talk about how to **preserve** your voice |
| reflect | /rɪˈflɛkt/ | v. 反思；认真倒回去想（此处指想想当年为什么要考试） | really **reflect** on why were exams given |
| discipline | /ˈdɪsəplɪn/ | n. 学科；学术领域（此处指你刚踏进的那个领域） | as a new person stepping into a **discipline** |
| beneficial | /ˌbɛnəˈfɪʃəl/ | adj. 有益的；有好处的（此处指这种 AI 用法对学习有多大帮助） | you think they fall in a spectrum of how **beneficial** |
| comprehensive | /ˌkɑmprɪˈhɛnsɪv/ | adj. 全面的；包罗无遗的（此处略带自嘲：我这份清单可「全」了） | my list is completely **comprehensive** |
| mastery | /ˈmæstəri/ | n. 精通；掌握程度（此处指对一个主题掌握到什么水平） | a level of **mastery** of the topic where you are qualified |
| qualified | /ˈkwɑləfaɪd/ | adj. 有资格的；够格的（此处指自己是否真配得上这个岗位） | challenge whether I'm really **qualified** for this role |
| absorb | /əbˈzɔrb/ | v. 吸收（此处指大脑刚被激发、正好吸收新信息） | and the brain is at that point primed to **absorb** |
| refine | /rɪˈfaɪn/ | v. 打磨；精进（此处指设计感要每天练） | my design sense needs to be **refined** every single day |
| guideline | /ˈɡaɪdlaɪn/ | n. 准则；指导原则（此处指她给出的一条披露准则） | so here's a **guideline** |
| spectrum | /ˈspɛktrəm/ | n. 谱系；连续范围（此处指从有益到有害的一整条光谱） | you think they fall in a **spectrum** of how beneficial |
| accessibility | /əkˌsɛsəˈbɪləti/ | n. 无障碍；可及性（此处指让有特殊需求的学生也用得上） | and then another is an **accessibility** aid for students |
| prompt | /prɑmpt/ | n. 提示词（此处指系统提示词 system prompts，即喂给模型的内部指令） | disclosed what those system **prompts** are |
| cognitive | /ˈkɑɡnətɪv/ | adj. 认知的（此处指 cognitive science 认知科学） | the founder of **cognitive** science |
| spur | /spɜr/ | v. 促使；激励（此处指促使你采取行动、改变自己） | unless it **spurs** you to take action and change yourself |
| accountability | /əˌkaʊntəˈbɪləti/ | n. 责任；问责（此处指师生双方都得主动担责） | both sides need to take more active **accountability** for |
| disclose | /dɪˈskloʊz/ | v. 披露；公开说明（此处指主动交代自己用了 AI） | **disclose** your AI use |
| outsource | /ˈaʊtsɔrs/ | v. 外包；交给别人做（此处指把不重要的活交给 AI） | maybe I can **outsource** other things to AI |
| atrophy | /ˈætrəfi/ | v. 退化；萎缩（此处指放任某项能力慢慢生锈） | maybe I can let other things **atrophy** |
| inhibit | /ɪnˈhɪbɪt/ | v. 抑制；妨碍（此处指恐慌与恐惧会抑制学习） | like panic and fear both **inhibit** learning |
| confront | /kənˈfrʌnt/ | v. 正视；面对（此处指承认自己不擅长某件事） | it's hard to **confront** the fact |
| inescapable | /ˌɪnɪˈskeɪpəbəl/ | adj. 躲不掉的；不可回避的（此处指必须投进去的时间） | it requires an **inescapable** investment of time |
| tricky | /ˈtrɪki/ | adj. 棘手的；更难办的（此处指下一步更难） | and then the next step is **trickier** |
| expertise | /ˌɛkspərˈtiz/ | n. 专业技能；专长（此处指已经积累起来的专业能力） | for someone who already has built **expertise** |
| novice | /ˈnɑvɪs/ | n. 新手（此处与 experts 专家相对） | and do your ratings differ for **novices** versus experts |
| reciprocity | /ˌrɛsəˈprɑsəti/ | n. 互惠；对等（此处指师生彼此坦诚的对等原则；原句 as matter of 漏了冠词 a，照录） | I think just as matter of good courtesy and **reciprocity** |
| bias | /ˈbaɪəs/ | n. 偏差；偏见（此处指模型在种族、性别等方面的倾向） | relate to potential for **bias** in terms of race gender |
| proponent | /prəˈpoʊnənt/ | n. 支持者；主张者（此处指主张把这些信息写进模型卡的人） | **proponents** of model cards argue should be included |
| replicate | /ˈrɛplɪkeɪt/ | v. 复现；重现（此处指别人能重复做出一模一样的条件） | **replicate** those exact conditions |
| ethical | /ˈɛθɪkəl/ | adj. 伦理的；道德层面的（此处指用大模型做情感分析涉及的伦理问题） | you should talk about **ethical** considerations |
| manuscript | /ˈmænjəskrɪpt/ | n. 稿件；手稿（此处指要交给期刊的论文稿） | copy edit the **manuscript** |
| periodically | /ˌpɪriˈɑdɪkli/ | adv. 定期地；时不时（此处指定期回头翻看自己的依赖日志） | and then you want to **periodically** review |
| delegate | /ˈdɛləɡeɪt/ | v. 委托；交出去（此处指把哪些事交给 AI 做） | things that you will not **delegate** to AI |
| sophisticated | /səˈfɪstəkeɪtɪd/ | adj. 高阶的；精深的（此处指布鲁姆分类法里更高级的认知层级） | really pushing into those more **sophisticated** levels |
| circumvent | /ˌsɜrkəmˈvɛnt/ | v. 绕过；规避（此处指绕开学习本身） | egregiously **circumventing** learning |
| obligation | /ˌɑbləˈɡeɪʃən/ | n. 义务感；责任感（此处指报了班就觉得必须去的那种感觉） | sense of **obligation** right |
| revisit | /riˈvɪzɪt/ | v. 回头再谈；重温（此处指把之前的话题再过一遍） | that we needed to **revisit** it |

## Phrases

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. stay sharp | /steɪ ʃɑrp/ | phr. 保持敏锐；保持头脑灵光（此处是本次讲座的主题：如何保持敏锐） | today we are talking about **staying sharp** |
| phr. learning curve | /ˈlɜrnɪŋ kɜrv/ | phr. 学习曲线；上手要跨的坎（此处指入门最难的坎之一） | that's one of the biggest **learning curves** is figuring |
| phr. sign up for | /saɪn ʌp fɔr/ | phr. 报名参加（此处指报名学校的运动课） | a lot of people find that **signing up for** one |
| phr. spin one's wheels | /ˈspɪn wʌnz wilz/ | phr. 空转；白费力气地打转（此处指怎么想都想不通的那个阶段） | **spinning your wheels** is often necessary |
| phr. push through | /ˈpʊʃ θru/ | phr. 硬撑过去；熬过（此处指熬过做不好的那段时间） | rather than **push through** that |
| phr. go back to basics | /ɡoʊ ˈbæk tə ˈbeɪsɪks/ | phr. 回到基本功（此处指回到笔试、口试这类最基础的做法） | **go back to basics** |
| phr. go all in | /ɡoʊ ˈɔl ɪn/ | phr. 全力以赴；全押上（此处指把这块能力练到底） | and I need to just **go all in** on exercising that muscle |
| phr. keep in mind | /kip ɪn maɪnd/ | phr. 记住；记在心里（此处指这一点值得一直记着） | it's just worth **keeping in mind** |
| phr. resist the temptation | /rɪˈzɪst ðə tɛmpˈteɪʃən/ | phr. 抵住诱惑；忍住冲动（此处指忍不住想引一句小说） | I couldn't **resist the temptation** |
| phr. in the first place | /ɪn ðə fɜrst pleɪs/ | phr. 一开始；当初（此处指当初本就不该做那件事） | good idea to do that thing **in the first place** |
| phr. take full responsibility | /teɪk fʊl rɪˌspɑnsəˈbɪləti/ | phr. 承担全部责任（此处指作者对全文内容负全责） | the authors **take full responsibility** |
| phr. level playing field | /ˈlɛvəl ˈpleɪɪŋ fild/ | phr. 人人平等的局面；公平的赛场（此处指大家都按同一套规矩披露） | **level playing field** that everyone is disclosing things |
| phr. through no fault of your own | /θru noʊ fɔlt əv jʊr oʊn/ | phr. 并非自己的过错；怪不得你（此处指延期不是你的问题） | **through no fault of your own** because you were |
| phr. a bit of a stretch | /ə ˈbɪt əv ə ˈstrɛtʃ/ | phr. 有点牵强；说过头了（此处指自己也清楚那段站不住） | I knew that part was **a bit of a stretch** |
| phr. moving target | /ˈmuvɪŋ ˈtɑrɡət/ | phr. 移动的靶子；不断变化的标准（此处指「负责任地用 AI」的标准会随经验变化） | that responsible use of AI is a **moving target** |
| phr. call attention to | /kɔl əˈtɛnʃən tu/ | phr. 引起（别人）对……的注意（此处指让大家都盯着你一个人） | **calling attention to** something if you're |
| phr. build trust | /bɪld trʌst/ | phr. 建立信任（此处指让学生相信老师是为他们好） | which is to **build trust** that as instructors |
| phr. at the risk of | /æt ðə rɪsk əv/ | phr. 冒着……的风险（此处指自嘲地先说清别人可能的观感） | and **at the risk of** just putting this on a |
| phr. in the spirit of | /ɪn ðə ˈspɪrɪt əv/ | phr. 本着……的精神（此处指本着披露的精神先自报家门） | and **in the spirit of** disclosure |
| phr. gut check | /ɡʌt tʃɛk/ | phr. 直觉检验；凭良心的一问（此处指「换我我会不会心虚」这种自查） | a good little **gut check** about whether it's a |
| phr. level up | /ˈlɛvəl ʌp/ | phr. 提升一个档次；升级（此处指把这门课学得更深） | taking this quarter I'd like to **level up** this class a |

## Sentences

1. **he said well it's not enough to name the topic**
   - 译：他说，光把主题点出来是不够的。
   - 要点：it's not enough to do sth 是评价某事不够用的固定句式：it 是形式主语，真主语是后面的不定式；表「还差什么」时后面接 to do 或 to say。

2. **and where you need to be is the apply level**
   - 译：而你需要达到的位置，是「应用」那一层。
   - 要点：pseudo-cleft（伪分裂句）where you need to be is + 名词：把「你需要达到的位置」提到主语位当话题，be 后再给答案，比 you need to be at the apply level 更强调落点；同构 what matters most is…、where we disagree is…。

3. **and it's up to you to figure out how to prepare for it**
   - 译：要靠你自己去琢磨该怎么为它做准备。
   - 要点：it's up to sb to do sth = 由某人决定/负责做某事，it 为形式主语；figure out 后可跟疑问词 + 不定式（how to prepare for it），how to 后直接跟动词原形，不要再加主语。

4. **artifacts you create were never the point**
   - 译：你产出的那些成果物，从来都不是重点。
   - 要点：the point 指「要点、重点」，be not the point / That's not the point 常用来指出对方抓错了重点；artifacts you create 是省略关系词的定语从句（= the artifacts that you create），口语里 that 常省。

5. **build the skill of seeing beyond the surface**
   - 译：练出能穿透表层、看到背后的那份能力。
   - 要点：the skill of doing sth 用 of + 动名词说明「什么技能」，介词后用 -ing；see beyond the surface「看到表象之后的东西」，beyond 表「超出、在……之外」，是很好用的类比说法。

6. **sucking at something is the first step**
   - 译：把某件事做得很烂，正是第一步。
   - 要点：动名词短语作主语（sucking at something）谓语用单数 is；suck at (doing) sth 是口语里「很不擅长」的说法，比 be bad at 更随意。

7. **it requires an inescapable investment of time**
   - 译：它需要一段你躲不掉的投入。
   - 要点：require + 名词：an investment of time「一段时间投入」，注意 invest 的名词是 investment，表花费时间不说 a time；inescapable = in-（不）+ escape（逃）+ -able（能……的）。

8. **and so don't rob yourself of that time**
   - 译：所以别把这段时间从自己手里抢走。
   - 要点：rob sb of sth 是固定搭配（介词只能是 of，不能换成 from）：rob yourself of that time 就是「剥夺自己的时间」；否定祈使句里宾语 yourself 不能省。

9. **it's a little bit more like a nutrition label**
   - 译：它更像是一张营养成分表。
   - 要点：a little bit 修饰比较级 more like；more like + 名词表示「更像……（而不是……）」，常用来把前文的比喻换成更贴切的说法。

10. **it does not mean that we have to follow the same rules**
   - 译：这并不意味着我们就得照搬同一套规矩。
   - 要点：It does not mean that… 是澄清「不等于」的常用句式，does 在此加强否定；mean 后接 that 从句，从句里 follow the same rules 用复数泛指。

11. **impact on learners is different than impact on experts**
   - 译：这对学习者的影响，和它对专家的影响是不一样的。
   - 要点：名词 impact 后接 on + 对象（impact on learners），前后对称比较两次；different than 是美式说法（英式多用 different from），比较对象是名词短语时两者都可用。
