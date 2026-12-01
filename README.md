# chime-linux
把 macOS 上的神经拼音输入法 Chime 移植到 Linux， 做成 fcitx5 插件：Rust 引擎 + C++ 前端，本地离线推理，可选 GPU 候选重排

Chime 使用与设置手册
Linux / fcitx5 版 · 本地离线推理 · 无需联网

目录
这是什么
安装
第一次使用
日常输入
设置：两个层次
神经重排开与关
设置面板 chime-settings
诊断与故障排查
卸载
文件清单
已知限制
1. 这是什么
Chime 原本是 macOS 上的神经拼音输入法（tyrchen/chime）， 用小型 Transformer 直接做拼音→汉字的端到端解码，而不是"词库匹配 + 语言模型打分"。 本项目把它移植到 Linux，做成 fcitx5 插件：引擎用 Rust 重写编译成本地库， 通过 C FFI 被 C++ 编写的 fcitx5 前端调用。

它能做什么

能力	说明
整句输入	一次敲完 woshiyong，直接给"我使用 / 我是用 / 我试用"等整句候选
上下文感知	自动读光标左侧 64 个字符作为上下文，重排候选（需要开启神经重排）
中英混输	候选里自动夹带英文词，大写开头直接出英文
自动纠错	英文拼写错误自动纠正，退格一次可撤销
模糊音	zh/z、ch/c、sh/s、an/ang、en/eng、in/ing、ian/iang、uan/uang 可开关
中文标点	组字状态下 , . ; : ? ' 自动转全角，3.14 12:30 这类数字自动豁免
本地断开	全程不联网，模型和词库都在本地
它不做什么

不提供云候选、不做账号同步。
语音输入未移植（上游 macOS 的语音功能在 Linux 版被裁掉）。
不是双拼小鹤/自然码的完整替代——scheme 配置项存在，但默认全拼方案打磨得最充分。
2. 安装
2.1 环境要求
项目	要求
系统	Ubuntu 24.04 / 26.04 或同级发行版，x86_64
输入法框架	fcitx5 ≥ 5.1（Wayland、X11 都可以）
显卡	神经重排开启时需要 NVIDIA GPU + 驱动 + CUDA 13 运行库；关闭时只需 CPU
依赖库	libfcitx5core7 libfcitx5config6 libfcitx5utils2 libjson-c5 python3-gi gir1.2-gtk-3.0
磁盘	约 400 MB（模型 170 MB + 库 47 MB + 解压余量）
说明：libchime_ffi.so 编译时链接了 CUDA 运行库，所以即使关掉神经重排， 机器上也需要存在 libcublas.so.13 等库，否则插件加载失败。这是当前版本的硬约束。

2.2 用 deb 包安装（推荐）

cd 02-安装包
sudo apt install ./chime_0.1.0_amd64.deb
apt 会自动装齐依赖。安装过程最后会以你的用户身份自动跑一次 chime-setup， 它会建数据目录、挂模型软链、把 Chime 注册进输入法组，并重启 fcitx5。

如果安装时没有用 sudo（比如在文件管理器里双击），请手动补一步：


chime-setup          # 普通用户身份，不要加 sudo
2.3 用便携包安装
不想让 dpkg 记录这个包，或者想装到别的目录时用这个：


cd 02-安装包
tar xzf chime-0.1.0-amd64-portable.tar.gz
cd chime-0.1.0
./install.sh         # 内部会 sudo 复制文件，然后自动跑 chime-setup
2.4 从源码编译
需要 Rust 工具链、CMake、fcitx5 开发包、CUDA 13。


sudo apt install build-essential cmake libfcitx5core-dev libfcitx5config-dev \
                 libfcitx5utils-dev libjson-c-dev patchelf

# 1) Rust 引擎（约 6–10 分钟，视机器）
cd chime-linux/chime
cargo build --release -p chime-ffi --no-default-features

# 2) fcitx5 前端
cd ../fcitx5
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# 3) 打成 deb 再装（打包脚本会顺手修好库的 RPATH）
cd ../../packaging
./build-deb.sh
sudo apt install ../chime-release/02-安装包/chime_0.1.0_amd64.deb
别用 fcitx5/install.sh 手工装：它不会把 libchime_ffi.so 一起放到插件目录， 插件的 RUNPATH 会指回构建目录，换个路径或清掉 target/ 就加载失败。 packaging/build-deb.sh 会用 patchelf 把 RUNPATH 改成 $ORIGIN 并让两个库同目录。

3. 第一次使用
3.1 确认已激活
装完 chime-setup 后，新开的输入框默认就是中文（ActiveByDefault=True）。 想确认：


fcitx5-remote -n     # 应该输出 chime
fcitx5-remote        # 2 = 中文态，1 = 英文态
如果输出的是别的输入法：


fcitx5-remote -s chime
3.2 切换中英文
Ctrl + Space —— 在输入法组里轮换。组里有几个输入法就要按几次才转一圈， 这是 fcitx5 的固有行为，不是 Chime 的 bug。

只想在"中文 Chime / 英文键盘"两态之间快切，有两条路：

单独按一下左 Shift：fcitx5 的 AltTrigger 临时切英文，松开输入框恢复中文。
把组里其他输入法移出去：fcitx5-configtool → 输入法页 → 只保留"键盘-英语"和"Chime"。
想用 Super+Space 在输入法组之间切换，那是另一层逻辑，可在同一界面配置。

3.3 验证能用
新建一个文本框，敲 nihao，出现候选后按空格。 应该上屏"你好"。如果没反应，跳到第 8 节。

4. 日常输入
敲 nihao 时的候选窗，序号 1–5 与数字键一一对应

上图是实际运行截图：敲 nihao，候选窗给出 5 个整句候选， 左边的 1–5 就是可以直接按的数字键。

4.1 键位表
以下为 fcitx5 前端实际转发给引擎的键（源码 fcitx5/src/chimeengine.cpp 为准）：

按键	组字状态下的行为
a–z	输入拼音字母
空格	上屏高亮候选；组字中才生效，空输入框里空格仍是空格
1–9	选第 1–9 个候选
0	选第 10 个候选
退格	删一个拼音字母（不通删已上屏的字）
回车	确认当前候选上屏
Esc	取消整段输入，不留痕迹
↑ ↓	在候选间移动高亮
← →	在候选间移动高亮
PageUp PageDown	候选翻页
Tab	交给引擎处理（通常用于在候选间跳转）
' , . ; : ?	组字中作为分隔或上屏，并转全角
不在上表里的键一律透传给应用程序——包括 Ctrl/Alt/Super 组合键， 这也是为什么 VS Code、终端里的快捷键不受影响。

4.2 中英混输
候选条里会自动混入英文词，直接数字选即可。
以大写字母开头（Hello、Mac）会直接按英文出词，不进入拼音候选。
英文拼写错误会自动纠正；纠正后用一次退格可还原成你原本敲的串。
4.3 中文标点
组字状态下敲 , . ; : ? '，候选上屏时自动转全角。 数字场景豁免：3.14、12:30、1,000 不会变成 3。14。

非组字状态（直接敲标点，没有拼音候选）走的是 fcitx5 自己的标点处理， 不受 Chime 控制。想全局全角，装 fcitx5-module-punctuation 并在 fcitx5-configtool → 附加组件 → 标点 里设置。

4.4 模糊音
默认开启 zh/z、ch/c、sh/s、an/ang、en/eng、in/ing、ian/iang、uan/uang， 关闭 n/l、f/h、r/l。改法见下一节。

5. 设置：两个层次
理解这一点能省掉很多困惑——有两套配置，管的事不一样。

A. fcitx5 插件层	B. 引擎层
文件	~/.config/fcitx5/conf/chime.conf	~/.local/share/chime/config.toml
管什么	神经重排开/关	输入行为：模糊音、标点、每页候选数、纠错……
怎么改	chime-settings（图形）或 chime-neural（命令）	直接编辑文本文件
生效方式	立即生效，无需重启	重启 fcitx5 生效
5.1 插件层：只有一个开关

# ~/.config/fcitx5/conf/chime.conf
EnableNeuralRerank=True
True = 用 GPU 跑 Stage-2 重排，候选更贴合上下文，常驻约 1 GB 显存。 False = 纯 CPU 词库路径，0 显存，速度更快，长句准确率下降。

推荐用法：


chime-settings            # 图形面板，带显存实时读数
chime-neural on           # 命令行开启
chime-neural off          # 命令行关闭
chime-neural status       # 看当前状态
5.2 引擎层：常用项
文件位置 ~/.local/share/chime/config.toml，用任意编辑器改，改完重启 fcitx5：


pkill -x fcitx5; sleep 1; setsid fcitx5 >/dev/null 2>&1 &
必须知道的几项


# 每页候选数，3–9。默认 5
page_size = 5

# 中文标点自动全角（配合数字豁免）
chinese_punctuation = true

# 中英文、中文数字之间自动加半角空格，如「我用 VS Code」
pangu_spacing = true

# 大写开头直接出英文
uppercase_triggers_english = true

# 英文拼写自动纠正
english_auto_correct = true
模糊音（false 关闭某条规则）


[fuzzy]
z_zh   = true    # zi / zhi
c_ch   = true    # ci / chi
s_sh   = true    # si / shi
an_ang = true    # an / ang
en_eng = true    # en / eng
in_ing = true    # in / ing
n_l    = false   # na / la
f_h    = false   # fa / hua
r_l    = false
fuzzy_penalty = 0.52   # 模糊匹配的降权系数，越大越不倾向模糊候选
完整配置项一览（引擎实际读取的字段）

字段	默认	作用
scheme	full	键盘方案：full 全拼 / xiaohe / ziranma / microsoft 双拼
pangu_spacing	true	中英之间自动加空格
chinese_punctuation	true	标点全角化
uppercase_triggers_english	true	大写开头直接英文
english_auto_correct	true	英文纠错
show_status_toast	true	切换时显示 [中]/[英] 提示（fcitx5 下不弹，由 fcitx5 状态栏代替）
minus_equal_paging	true	- / = 翻页（fcitx5 前端未转发这两个键，见第 11 节）
bracket_paging	false	[ / ] 翻页（同上，未转发）
comma_period_paging	false	, / . 翻页
semicolon_apostrophe_select	false	; / ' 快速选第 2、3 个候选
record_training_samples	false	记录打字样本到 user_store.db，供后续训练个人 LoRA
anti_jitter_ms	60	异步重排的防抖窗口（毫秒），打字快时避免候选跳动
page_size	5	每页候选数，3–9
candidate_font_size	15	候选字号（fcitx5 前端不用这个值，字号在 fcitx5 主题里调）
candidate_layout	horizontal	候选横排/竖排（同上，由 fcitx5 主题控制）
emoji_suggestions	true	候选里给 Emoji 建议
kaomoji_suggestions	true	候选里给颜文字建议
suppress_emoji_in_ide	false	在终端/IDE 里抑制 Emoji 建议
tier2_enabled	false	引擎内部二级重排标记（插件层的 EnableNeuralRerank 才是真正的总开关）
tier2_model_dir	""	重排模型目录，空则用 models/neural
tier2_margin_threshold	2.2	首选与次选分差小于该值才升级到神经重排
tier2_alpha	0.45	神经分数与词库分数的融合权重
5.3 候选窗外观
候选窗是 fcitx5 的 classicui 画的，字号、皮肤、排列都在 fcitx5-configtool → 附加组件 → Classic User Interface 里设置， Chime 只负责往里塞候选词和序号。

6. 神经重排开与关
6.1 它做了什么
传统拼音输入靠词库 + N-gram 打分，长句容易选错。 Chime 的 Stage-2 是一个小型 Transformer：拿到"光标左侧上下文 + 当前拼音 + 整句候选"， 重新排序，把符合语境的候选顶到第一位。

举个实际例子：之前打过"我们现在用 Python 写这个"，再敲 woshiyong， 首选会从"我是用"变成"我使用"——因为上下文在讲工具。

6.2 开销
本机实测（RTX 4090 / 24 GB）：

状态	显存	常驻内存	重排延迟（热态）
开启	约 1028 MiB	约 500 MB	32–40 ms（异步，不阻塞按键）
关闭	0	约 226 MB	—
重排是异步的：先出词库候选，几十毫秒后候选条悄悄刷新成重排结果。 anti_jitter_ms 控制这个刷新的防抖，打字很快时不至于跳得眼花。

6.3 什么时候该关
显卡显存吃紧（同时跑大模型、渲染任务）。
笔记本用电池，不想让 GPU 常驻唤醒。
主要打短词（"好的""收到"），词库路径已经够准。
关闭后必须重启 fcitx5才能把 CUDA 上下文那 450 MiB 还给系统—— chime-settings 里的"重启 fcitx5"按钮就是干这个的。

7. 设置面板 chime-settings
打开方式

应用菜单搜 "Chime 设置"
终端 chime-settings
命令：fcitx5-configtool → 附加组件 → Chime → 齿轮（部分系统上齿轮点不开，见下）
面板上有

神经重排开关（切换立即下发，无需重启）
显存 / 常驻内存实时读数
fcitx5 进程号与配置文件路径
"重启 fcitx5" 按钮（彻底回收显存）
为什么还需要一个独立面板

fcitx5 5.1.19 配 fcitx5-config-qt 5.1.13 时，config-qt 的 GetConfig 通道对所有 第三方插件都返回 Configuration does not exist，齿轮点开是空白或直接报错。 这是上游组件的版本错配，跟 Chime 无关。所以这里直接读写配置文件 + 走 ReloadAddonConfig 下发，绕开了那个坏通道。

命令行等价物：


chime-settings --status     # 打印当前状态
chime-settings --set on     # 开
chime-settings --set off    # 关
8. 诊断与故障排查
8.1 一键自检

chime-doctor
它会依次检查：插件库是否存在、动态依赖能否解析、addon 描述符、模型完整性、 fcitx5 是否加载了 libchime.so、显存与内存占用、当前输入法、开关状态。


chime-doctor --logs      # 只看日志里 chime 相关行
8.2 常见问题
① 按 Ctrl+Space 没反应 / 切不过去


fcitx5-remote -n            # 看当前是谁
fcitx5-remote -s chime      # 强制切过去
还不行就查输入法组里有没有它：


grep -A1 "Items" ~/.config/fcitx5/profile | grep Name
没有就再跑一次 chime-setup。

② 能切过去，但敲拼音没候选

按顺序排查：

chime-doctor 看"libchime.so 已加载"是否为 [!!]。
依赖没解析 → 缺 CUDA 库，sudo apt install libcublas-13-1 cuda-cudart-13-1。
模型路径不对 → ls ~/.local/share/chime/models/base_neural/model.safetensors。
看详细日志：

pkill -x fcitx5
FCITX_LOG_LEVEL=5 setsid fcitx5 >/tmp/f.log 2>&1 &
grep -i chime /tmp/f.log
正常应该看到：


chime: native engine ready (data=..., models=..., neural=off)
Loaded addon chime
③ 候选里没有序号

说明 libchime.so 是旧版本。sudo apt install --reinstall ./chime_0.1.0_amd64.deb。

④ 联想很弱、长句总是选错

九成是神经重排没开。确认：


chime-settings --status
EnableNeuralRerank=False 就开它。开了还弱，检查是不是显存不足导致模型加载失败：


chime-doctor --logs | grep -i "cuda\|oom\|vram"
⑤ 设置里的齿轮点不开

见第 7 节，用独立面板 chime-settings。

⑥ 装完行为没变（像是装了个寂寞）

历史上手工装过的话，/usr/local/lib/fcitx5/ 下可能留着一份旧插件， fcitx5 会优先加载它，dpkg 装的新版永远不生效。deb 的 postinst 会自动清掉这几份， 如果还有残留，手动删：


sudo rm -f /usr/local/lib/fcitx5/libchime*.so
sudo rm -f /usr/local/share/fcitx5/addon/chime.conf
pkill -x fcitx5
⑦ 打字时卡顿、候选频繁跳动

把 anti_jitter_ms 从 60 调到 100–120，或直接关掉神经重排。

⑧ 重启后输入法回到英文

确认 ~/.config/fcitx5/config 里有 ActiveByDefault=True。 另外注意 fcitx5 退出时会用内存状态回写 profile， 改 profile 一定要先停 fcitx5 再改，否则白改。

9. 卸载

chime-setup --uninstall          # 清用户级：模型软链、dicts、packs
sudo apt remove chime            # 移除程序与系统模型
sudo apt purge chime             # 连 /usr/share/chime 一起删
rm -rf ~/.local/share/chime      # 个人词频库（这一步不可恢复）
user_store.db 是打字习惯学习数据，卸载时默认保留，要彻底清干净需手动删。

10. 文件清单
程序与库


/usr/lib/x86_64-linux-gnu/fcitx5/libchime.so        fcitx5 前端插件（78 KB）
/usr/lib/x86_64-linux-gnu/fcitx5/libchime_ffi.so    Rust 引擎（47 MB，含 CUDA 后端）
/usr/share/fcitx5/addon/chime.conf                  addon 描述符
/usr/share/fcitx5/inputmethod/chime.conf            输入法条目
/usr/bin/chime-settings                             设置面板（GTK3）
/usr/bin/chime-setup                                用户级初始化
/usr/bin/chime-doctor                               自检
/usr/bin/chime-neural                               开关命令行
数据


/usr/share/chime/models/base_neural/    神经模型（150 MB）
/usr/share/chime/models/neural          指向 base_neural 的软链
/usr/share/chime/models/core.imedict    基础词典（19 MB）
/usr/share/chime/config.toml            默认配置模板

~/.local/share/chime/models             -> /usr/share/chime/models
~/.local/share/chime/config.toml        你改的配置
~/.local/share/chime/user_store.db      个人词频学习数据
~/.local/share/chime/{dicts,packs}      你导入的额外词典/词包
~/.config/fcitx5/conf/chime.conf        神经重排开关
日志


chime-doctor --logs
# 或
journalctl --user -n 200 | grep chime
11. 已知限制
限制	原因	规避
- = [ ] 翻页无效	fcitx5 前端只转发白名单按键，这几个键没在名单里	用 PageUp/PageDown 或 ↑/↓
双击 Shift 切英文无效	同上，Shift 键没被转发给引擎	用 Ctrl+Space，或单独按左 Shift（fcitx5 的 AltTrigger）
候选字号/横竖排改了没反应	这两项由 fcitx5 主题控制，引擎层的配置项不生效	在 fcitx5-configtool 里调主题
设置里的齿轮点不开	fcitx5-config-qt 5.1.13 的 GetConfig 对第三方插件失效	用 chime-settings
必须装 CUDA 运行库	引擎库静态链接了 cublas/cudart 符号	即使关神经重排也需要存在
语音输入缺失	Linux 版未移植音频链路	—
没有云候选	设计如此，纯本地	—
附：三分钟上手速查

# 装
sudo apt install ./chime_0.1.0_amd64.deb

# 查
chime-doctor

# 用
#   切中文   Ctrl+Space（或单独按左 Shift 临时英文）
#   打字     nihao → 空格
#   选词     1-9，第 10 个按 0
#   翻页     PageUp / PageDown
#   取消     Esc

# 调
chime-settings                 # 开关神经重排、看显存
vim ~/.local/share/chime/config.toml   # 模糊音、每页候选数……

# 看日志
chime-doctor --logs
*本手册对应 chime 0.1.0（fcitx5 前端 0.1.0 / 上游引擎 0.17.1 模型）。*
