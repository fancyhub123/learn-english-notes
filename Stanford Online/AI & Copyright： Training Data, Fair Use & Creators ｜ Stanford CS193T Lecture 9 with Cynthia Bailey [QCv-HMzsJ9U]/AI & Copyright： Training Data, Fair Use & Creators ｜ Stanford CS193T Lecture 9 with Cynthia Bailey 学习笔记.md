# AI & Copyright： Training Data, Fair Use & Creators ｜ Stanford CS193T Lecture 9 with Cynthia Bailey · 英语学习笔记

> 来源：Stanford Online / AI & Copyright： Training Data, Fair Use & Creators ｜ Stanford CS193T Lecture 9 with Cynthia Bailey（QCv-HMzsJ9U）

**背景**：斯坦福 CS193T《Thinking with AI》第 9 讲（本季度最后一讲），讲者 Cynthia Bailey 是斯坦福计算机系高级讲师，2023–24 年在美国参议院任 AI 政策研究员。她从数学家 David Harold Blackwell 的贡献与遭遇讲起，并指出 AI 会把训练数据里的歧视一并放大；随后谈版权为何写在宪法、细节却在国会立法，合理使用如何为训练数据辩护，AI 生成内容能否受版权保护，以及创作者提出的三个 C：consent、credit、compensation；再以新闻业讲公开权与深度伪造、DEFIANCE Act 与 NO FAKES Act，随后讲指数增长与规划难题，最后介绍斯坦福的人工智能课程。

**字幕说明**：字幕为用户提供的 `new-sub.srt`，经 `new-sub.refined.srt` 精修（B1 分块：英文槽 1–1424、中文槽 1425–2848，时间轴逐条一致；英文改 323 条、中文改 309 条）。表中「原文句子」一律照抄精修后的英文槽，保持原字幕口语体（小写、句末多无标点）。精修后仍有 39 条待人工听音未改（英文 23 条 / 中文 16 条），如第 3 条 `and I'm look forward to getting started`（疑漏 -ing）、第 169 条 `alms`（疑 algorithms/LLMs）、第 719–720 条 `our ChatGPT are over` / `ours is out valuable`、第 725 条 `paid with fans`、第 1414 条 `agents and Viking courses`，一律照录原文并在讲解处指出。

## Words

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| exponential | /ˌɛkspəˈnɛnʃəl/ | adj. 指数级的；成倍递增的（此处指「增长率自身也在增长」的那种增长） | and what **exponential** growth means so |
| consensus | /kənˈsɛnsəs/ | n. 共识；一致看法（此处指 2024 年大家普遍认为 AI 不会做算术） | that was the **consensus** in 2024 |
| quantify | /ˈkwɑntəfaɪ/ | v. 量化；用数字衡量（此处指硬件性能可以直接折算成一个数字） | it was very straightforward to **quantify** |
| undermine | /ˌʌndərˈmaɪn/ | v. 削弱；动摇（此处指 AI 摘要动摇了支撑内容创作的收费模式） | but does **undermine** this whole |
| compensation | /ˌkɑmpənˈseɪʃən/ | n. 报酬；补偿（此处指创作者要求从训练数据的收益里分到一份） | without any **compensation** |
| consent | /kənˈsɛnt/ | n. 同意；许可（此处指作品能否进训练数据须经作者同意） | so those three C's are **consent** |
| transparency | /trænsˈpærənsi/ | n. 透明度；公开程度（此处指训练数据用了什么、能否被外界查到；原句末尾 is if 处为误识，照录） | there isn't that kind of **transparency** is if |
| stakeholder | /ˈsteɪkhoʊldər/ | n. 利益相关方（此处指版权问题上受影响的各方，包括创作者与 AI 公司） | so we should turn to the **stakeholders** |
| cumbersome | /ˈkʌmbərsəm/ | adj. 麻烦的；费时费力的（此处指挨个去要授权在操作上太难） | it's simply too **cumbersome** to go around asking |
| eligible | /ˈɛlɪdʒəbəl/ | adj. 有资格的；符合补偿条件的（此处指被整本用过、能拿到和解款的书） | it's about 3,000 per **eligible** book |
| lawsuit | /ˈlɔsut/ | n. 诉讼；官司（此处指针对 AI 公司使用版权作品的一批诉讼） | related **lawsuits** against AI companies |
| proprietary | /prəˈpraɪətɛri/ | adj. 专有的；不公开的（此处指 Anthropic、OpenAI、Google 那类闭源模型） | **proprietary** models from Anthropic |
| statute | /ˈstætʃut/ | n. 成文法；法规（此处指版权的具体条款由国会立法规定，不写在宪法里） | but the details of it are in **statute** |
| scope | /skoʊp/ | n. 范围；适用范围（此处指版权保护能覆盖到哪儿） | including its **scope** and its enforcement |
| enforcement | /ɛnˈfɔrsmənt/ | n. 执行；执法（此处指版权法怎么落地实施） | including its scope and its **enforcement** |
| amendment | /əˈmɛndmənt/ | n. 修正案；改动（此处指改版权法不必修宪） | it would not take a constitutional **amendment** |
| controversy | /ˈkɑntrəvɜrsi/ | n. 争议；风波（此处指英伟达 CEO 的新闻引出的那场争议） | some **controversy** has arisen around this |
| commodity | /kəˈmɑdəti/ | n. 商品；可交易之物（此处指被当成极值钱的商品来交易的芯片） | singularly valuable **commodity** and Nvidia named |
| withdraw | /wɪðˈdrɔ/ | v. 撤回；收回（此处指系主任收回了对他的支持；原句是过去式 withdrew） | the department chair **withdrew** his |
| rescind | /rɪˈsɪnd/ | v. 撤销；取消（此处指伯克利 1942 年撤销了对他的聘用；原句是 rescinded） | and then his offer was **rescinded** |
| discrimination | /dɪˌskrɪməˈneɪʃən/ | n. 歧视（此处指他赴任途中要应对的种族歧视与住房歧视） | significant danger and **discrimination** |
| grapple | /ˈɡræpəl/ | v. 苦苦应对；挣扎着处理（此处指一路西行赴任还得应付危险与歧视；原句是 grappling） | take the job entailed **grappling** with |
| prestigious | /prɛˈstɪdʒəs/ | adj. 有声望的；极体面的（此处指伯克利的教职极为体面） | most **prestigious** |
| intuition | /ˌɪntuˈɪʃən/ | n. 直觉；本能判断（此处指人们以为版权只保护花了大心血的作品） | as I think our **intuition** is that if you're |
| misconception | /ˌmɪskənˈsɛpʃən/ | n. 误解；错误看法（此处指「.gov 站上的内容都能随便用」这种想法） | that is in fact a sort of common **misconception** |
| merit | /ˈmɛrɪt/ | v. 值得；配得上（此处指提示词写得再精巧也不足以换来版权保护） | **merit** the awarding of a copyright Protection |
| sustain | /səˈsteɪn/ | v. 维持；支撑（此处指这类有用的作品靠什么继续活下去） | is how do we **sustain** those when AI may |
| disrupt | /dɪsˈrʌpt/ | v. 打乱；冲击（此处指 AI 冲击了它们的商业模式） | **disrupt** the business model for them |
| endure | /ɪnˈdʊr/ | v. 承受；忍受（此处指摄影记者常常要承担人身风险） | photojournalists often **endure** serious personal |
| underscore | /ˌʌndərˈskɔr/ | v. 强调；加重一笔（此处指她举这个数字来给风险再敲一下；原句 put an 前有误识，照录） | to kind of **underscore** put an |
| vitality | /vaɪˈtæləti/ | n. 生命力；活力（此处指新闻业能不能继续有生气地运转下去） | ongoing **vitality** of news and journalism |
| hallucination | /həˌlusəˈneɪʃən/ | n. 幻觉；模型凭空编造（此处指模型输出里捏造出来的内容） | getting **hallucinations** in our output |
| endorse | /ɪnˈdɔrs/ | v. 赞同；无条件认可（此处指她说自己并非不加批判地赞成靠点击量养新闻） | I also don't mean to uncritically **endorse** the |
| malicious | /məˈlɪʃəs/ | adj. 恶意的（此处指纯粹为了羞辱对方、没有任何牟利目的） | just purely out of **malicious** desire to |
| advocate | /ˈædvəkeɪt/ | v. 呼吁；公开主张（此处指她本人作为受害者之一在国会为 DEFIANCE 法案发声；原句是 advocating；作名词读 /ˈædvəkət/） | I'm **advocating** for the DEFIANCE |
| understate | /ˌʌndərˈsteɪt/ | v. 低估；把……说得太轻（此处指「很快」一词严重低估了指数增长；原句 it doesn't that 处有重复误识，照录） | but it doesn't that dramatically **understates** |
| contract | /ˈkɑntrækt/ | n. 合同；合约（此处指政府要外包给广告公司的那份合同；作动词时读 /kənˈtrækt/） | wants this **contract** to make this ad that will tell |
| allocate | /ˈæləkeɪt/ | v. 拨款；划拨（此处指国会为拍公益广告划经费；原句 my appropriate funds 疑为误识，照录） | **allocate** my appropriate funds to go out and |
| indistinguishable | /ˌɪndɪˈstɪŋɡwɪʃəbəl/ | adj. 难以区分的；看不出差别的（此处指 2025 年的造假视频已和真实视频分不出来） | basically **indistinguishable** from actual video |
| magnitude | /ˈmæɡnəˌtud/ | n. 幅度；量级（此处指同样大小的变化再来一次） | **magnitude** of change happen again |

## Phrases

| 单词 | 美式音标 | 中文释义 | 原文句子 |
| --- | --- | --- | --- |
| phr. on point | /ɑn ˈpɔɪnt/ | phr. 切中要害；恰到好处（此处指她觉得这段引文特别应景） | was especially **on point** |
| phr. in the mix | /ɪn ðə ˈmɪks/ | phr. 还在其中；仍是局中的一部分（此处指马尔可夫链仍是现代 AI 的组成部分） | is still very much **in the mix** |
| phr. play into | /ˈpleɪ ˈɪntu/ | phr. 助长；在其中起了作用（此处指 AI 反过来加剧了种族歧视；原句是 plays） | and how AI actually **plays into** |
| phr. stand on the shoulders of giants | /ˈstænd ɑn ðə ˈʃoʊldərz əv ˈdʒaɪənts/ | phr. 站在巨人的肩膀上（此处指 AI 的成果借了前人的积累；原句是 standing） | so speaking of **standing on the shoulders of giants** |
| phr. push back | /ˈpʊʃ ˈbæk/ | phr. 反驳；抵制（此处指 AI 公司对创作者的诉求作出反驳；原句是 pushing） | and the AI companies are **pushing back** |
| phr. put forward | /ˈpʊt ˈfɔrwərd/ | phr. 提出（说法、论点）（此处指 Nick Clegg 提出的那套说辞；原句是 puts） | how true is that argument that Nick Clegg **puts forward** |
| phr. vacuum up | /ˈvækjum ˈʌp/ | phr. 一股脑吸走；大量攫取（此处指作品被不知情地卷走拿去训练；原句是 vacuumed） | **vacuumed up** without their knowledge |
| phr. leave the door open | /ˈliv ðə ˈdɔr ˈoʊpən/ | phr. 留有余地；不下定论（此处指版权局公告为灰色地带留了口子） | **leave the door open** somewhat to the possibility of |
| phr. tie in with | /ˈtaɪ ˈɪn wɪð/ | phr. 与……挂钩；和……连在一起（此处指「署名」这一诉求与透明原则相连；原句是 ties） | and this **ties in with** this idea of transparency that |
| phr. in light of | /ɪn ˈlaɪt əv/ | phr. 鉴于；考虑到（此处指考虑到他们上万亿的 IPO 估值） | although **in light of** their trillion |
| phr. throw one's hat in the ring | /ˈθroʊ wʌnz ˈhæt ɪn ðə ˈrɪŋ/ | phr. 宣布参选；入局一试（此处指加入那一百五十来起诉讼的队伍） | you would like to **throw your hat in the ring** |
| phr. opt in or opt out | /ˈɑpt ɪn ɔr ˈɑpt aʊt/ | phr. 选择加入或选择退出（此处指是否让作品进训练数据该由创作者自己选） | you should have the right to **opt in or opt out** of |
| phr. get a cut | /ˈɡɛt ə ˈkʌt/ | phr. 分到一份；抽成（此处指自己出了力却拿不到一分收益；原句是 getting） | profiting without them **getting a cut** of that and |
| phr. get across | /ˈɡɛt əˈkrɔs/ | phr. 把意思传达清楚（此处指她只想讲明白这只是指数增长的一个例子） | I'm just trying to **get across** that this |
| phr. let alone | /ˈlɛt əˈloʊn/ | phr. 更别说；何况（此处指整间屋子的计算机还不如我的手表，更别提手机了） | **let alone** my phone |
| phr. in the line of duty | /ɪn ðə ˈlaɪn əv ˈduti/ | phr. 在执行任务中；因公殉职（此处指每年平均约 80 名记者在工作岗位上丧生） | killed **in the line of duty** with the work that they do |
| phr. bring to bear | /ˈbrɪŋ tə ˈbɛr/ | phr. 动用；拿出（资源、本领）来办成一件事（此处指他们动用一整套本事去辨认线索） | that's the kind of resources they **bring to bear** |
| phr. lean into | /ˈlin ˈɪntu/ | phr. 更多地偏向；把重心放到（此处指不往政策与法律、而往技术方向学；原句是 leaning） | if you instead of **leaning into** the policy and |
| phr. wrap up | /ˈræp ˈʌp/ | phr. 结束；收尾（此处指有门课正要结课） | there is a class that is just **wrapping up** |
| phr. wipe out | /ˈwaɪp ˈaʊt/ | phr. 抹掉；彻底取代（此处指岗位被 AI 顶掉而消失） | still exists and isn't **wiped out** by AI |
| phr. stare in the face of | /ˈstɛr ɪn ðə ˈfeɪs əv/ | phr. 直面；正面看清（此处指正面看清这种能力增长到底是什么样） | **stare in the face of** what this |

## Sentences

1. **we have made it to our final lecture of the quarter**
   - 译：我们终于走到本季度的最后一讲了。
   - 要点：make it to + 地点/事件 = 好不容易赶到、终于走到，比 arrive at 多了「熬过来了」的意味；现在完成时 have made it 把这一路走来的结果落在当下。

2. **giants on whose shoulders we stand any time we use AI**
   - 译：这些巨人，就是每次我们用 AI 时都站在他们肩上的前人。
   - 要点：介词 + whose 引导定语从句，on whose shoulders 把介词提到关系词前，是正式书面的语序（口语多说 the giants whose shoulders we stand on）；any time 直接当连词，等于 whenever。

3. **vast majority of those cases are still pending**
   - 译：这些案子绝大多数目前仍悬而未决。
   - 要点：the vast majority of + 复数名词作主语，谓语用复数 are；pending 是形容词「待判的、未决的」，常与 remain / still be 连用。原句开头省了 the，照录。

4. **would not count as a copyright violation**
   - 译：不会被算作侵犯版权。
   - 要点：count as + 名词 = 「算作、被视为」，同类说法有 serve as、qualify as；此处 count 不表「数数」；情态动词 would 表推演得出的结论，不是过去将来时。

5. **it's simply too cumbersome to go around asking**
   - 译：要挨个去问，实在是太折腾了。
   - 要点：too + 形容词 + to do 表「太……以至于做不到」；go around doing sth 是「四处逐个去做某事」，常带抱怨语气（go around asking everyone for permission）。

6. **almost biologically not wired to understand**
   - 译：几乎像是天生就没被接上那根线去理解它。
   - 要点：be wired to do sth 本义「线路被接成……」，引申为「天生就会、被设定成会」，常配 biologically、hardwired；否定式 be not wired to understand = 天生理解不了。

7. **the rate of growth itself is growing**
   - 译：增长率本身也在增长。
   - 要点：反身代词 itself 紧跟名词后作同位强调，把 the rate of growth 拎出来说「连速率自己都在涨」；is growing 用进行时表正在发生的趋势；of growth 是名词修饰语（a rate of growth），不是所属关系。

8. **what does it mean if exponential growth holds**
   - 译：如果指数增长一直成立下去，那意味着什么？
   - 要点：if 条件从句在这里用一般现在时 holds 指将来（主句用 does it mean 提问）；hold 在此为不及物用法「成立、仍然有效」，不是「握住」；it 是形式主语，真正的内容在 if 从句里。

9. **the finger thing is not gonna be a thing anymore**
   - 译：到那时，「手指」这回事就不再算个事了。
   - 要点：a thing 是口语里的名词用法「一件算事的事、时髦的事」，not be a thing anymore = 不再算回事、不再流行；gonna 是 going to 的口语写法，照录原文。

10. **I have committed myself to just falling in love**
    - 译：我给自己定下目标，就是重新去爱上……
    - 要点：commit oneself to (doing) sth 里 to 是介词，后面只能接名词或动名词 falling，不能接动词原形；just 在此表「就是、干脆」。

11. **have the prereqs it couldn't hurt to give it a try**
    - 译：就算没修过先修课，试一下也不会有什么损失。
    - 要点：it couldn't hurt to do sth = 「做某事没坏处、不妨试试」，是劝人轻松开口的说法；前半 have the prereqs 接的是上一条 1419 的 or you don't（= or you don't have the prereqs，先修课），跨条断句所致，照录原文。
