计算器伪装型本机隐私工具 · 技术方案
项目代号：CalculatorLock 包名：com.example.calculatorlock 技术基线：Kotlin；Gradle Wrapper 7.5；Android Gradle Plugin 7.4.2；JDK 11+；compileSdk 33、targetSdk 33、minSdk 26（Android 13 可用，兼容至 Android 8.0）。 本文档与配套原型工程由同一套共享规格约束，类名、包名、权限口径必须与代码一一对应。

1. 需求与合规边界
1.1 产品定位
本工具是一款本机自用的个人隐私工具，仅服务于设备持有者本人，用途严格限定为：

给本机已安装的应用加锁，防止他人在借用设备时直接打开；
在本机加密存放自己的文件与笔记（后续迭代）。
所有功能均运行在设备持有者本人已登录、已授权的环境中，不面向任何第三方，不提供对他人设备、他人账号、他人通讯内容的访问能力。

1.2 明确禁止且不实现的能力
本项目在设计与代码层面均不实现以下任何功能：

禁止项	说明
隐蔽监控他人	不做屏幕录制、截屏留存、位置追踪、行为画像、后台偷拍等任何针对他人的监控能力
偷拍/录音	不申请摄像头、麦克风的后台调用，不做静默拍摄或录音
窃取数据	不读取、不上传、不外发其他应用的私有数据、账号信息、聊天记录
绕过他人设备安全	不破解锁屏、不绕过账号验证、不入侵他人设备
读取他人通讯内容	不读取短信、通话记录、通讯录、即时通讯会话内容
远程控制/远程查看	不提供远程下发指令、远程回传数据的通道；原型不申请 INTERNET 权限
1.3 权限硬约束（合规红线）
本项目无 root、无 Shizuku、无 ADB 提权、无设备管理员（DeviceAdmin）、无任何超级权限，全部基于 Android 普通应用权限与用户手动授予的无障碍授权实现。

应用锁的前台检测只走 AccessibilityService（由用户在系统设置中手动开启的普通无障碍授权）；
图标隐藏只用 activity-alias 的启用/禁用（PackageManager.setComponentEnabledSetting）；
密码与加密存储只用 Android Keystore + EncryptedSharedPreferences；
不引入任何 root / Shizuku / DeviceAdmin / 隐藏 API 依赖。
1.4 因上述约束而受限的能力
由于不使用提权手段，以下能力在本方案中无法实现或无法保证，需在产品说明与用户预期中明确告知：

受限能力	原因说明
无法静默卸载应用	卸载应用需要系统级接口或用户确认弹窗，普通权限下只能跳转系统卸载页，无法后台静默移除
无法真正隐藏系统应用图标	activity-alias 只能隐藏本应用自身的启动器入口；部分国产 ROM 的桌面缓存、多入口（如隐私空间）下可能仍残留图标，且无法隐藏其他应用图标
无法阻止用户在系统设置关闭无障碍服务	无障碍授权的开关由系统设置控制，普通应用不能锁定或阻止用户关闭；服务被关闭后只能通过引导页提示用户重新开启
无法读取其他应用私有数据	每个应用的私有目录在 Android 沙箱中互相隔离，普通权限不能跨应用读取私有数据
无法做应用虚拟化/克隆	虚拟化容器依赖 Hook 系统服务与伪造身份，属于非 SDK 接口灰色地带，本项目不实现（详见第 9 章）
2. 整体架构
2.1 分层设计
工程按职责分为三层：

外壳层（伪装层）：对外呈现为一个功能正常的四则计算器；密码输入与 = 按键作为进入功能页的隐藏入口。
应用锁层（检测与拦截层）：通过无障碍服务监听前台窗口变化，判断目标包名是否命中锁集合，命中则拉起解锁遮挡页，校验通过后做会话级临时放行。
安全存储层（密码与数据层）：密码哈希与盐经 Android Keystore 主密钥 + EncryptedSharedPreferences 加密落盘；锁集合（已加锁包名）使用普通 SharedPreferences 持久化；临时解锁白名单为会话级内存集合，不落盘。
2.2 文字版架构图
┌─────────────────────────────────────────────────────────┐
│                      外壳层（伪装）                        │
│  CalculatorActivity（真四则计算 + 密码检测入口）           │
│  SetupPasswordActivity（首次设置 / 修改密码）              │
│  FeatureActivity（功能主页：锁列表入口 / 图标隐藏 / 引导） │
└───────────────┬───────────────────────────┬─────────────┘
                │                             │
┌───────────────▼───────────────────────────▼─────────────┐
│                    应用锁层（检测与拦截）                  │
│  LockAccessibilityService（监听 TYPE_WINDOW_STATE_CHANGED）│
│  LockedAppsActivity / LockedAppsAdapter（勾选加锁应用）    │
│  UnlockActivity（密码校验 + 会话级临时放行）               │
│  LockRepository（锁集合：内存 + 普通持久化；白名单：仅内存） │
└───────────────┬─────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────┐
│                    安全存储层（密码与数据）                 │
│  CryptoManager（Keystore 主密钥 + EncryptedSharedPreferences│
│               + PBKDF2WithHmacSHA256 哈希）               │
│  IconHideManager（activity-alias 启用/禁用切换）           │
└─────────────────────────────────────────────────────────┘
2.3 模块清单与类名
类名	所属层	职责
CalculatorActivity	外壳层	桌面启动入口（由 activity-alias 指向）；实现真四则计算；在输入数字密码后按 = 检测并进入功能页
SetupPasswordActivity	外壳层	首次设置密码、后续修改密码；密码经哈希后交 CryptoManager 落库
FeatureActivity	外壳层	功能主页：加锁应用列表入口、图标隐藏开关、无障碍授权引导、修改密码入口
LockedAppsActivity	应用锁层	读取可启动应用列表（<queries> 声明 MAIN/LAUNCHER），展示并勾选加锁应用
LockedAppsAdapter	应用锁层	应用列表 RecyclerView 适配器，绑定图标、名称、勾选状态
LockAccessibilityService	应用锁层	监听 TYPE_WINDOW_STATE_CHANGED，取前台包名；命中锁集合且当前未解锁时拉起 UnlockActivity；维护会话内临时解锁白名单；处理返回/Home 后重新检测
UnlockActivity	应用锁层	密码校验；通过后临时放行该应用（可配置时长，默认本次会话）；失败则回到锁屏界面并保持遮挡
CryptoManager	安全存储层	EncryptedSharedPreferences + Keystore 主密钥；PBKDF2WithHmacSHA256 哈希；提供 setPassword / verifyPassword / hasPassword
IconHideManager	安全存储层	通过 PackageManager.setComponentEnabledSetting 切换 launcher alias 的启用状态，实现桌面图标隐藏/恢复
LockRepository	应用锁层	锁集合的内存缓存与普通 SharedPreferences 读写；临时解锁白名单仅在内存中维护（会话级，不落盘），供服务与界面共享
2.4 依赖基线
androidx.core-ktx、androidx.appcompat、com.google.android.material、androidx.recyclerview；
androidx.security:security-crypto:1.0.0（EncryptedSharedPreferences）；
不引入任何 root / Shizuku / DeviceAdmin / 隐藏 API 相关依赖。
3. 计算器外壳逻辑
3.1 真四则计算
主界面 CalculatorActivity 是一个功能完整的计算器，支持加、减、乘、除、小数点、退格、清空与 = 求值。普通按键输入与普通求值结果按标准计算器行为显示，任何普通计算都不会触发进入功能页，保证伪装一致性。

3.2 隐藏进入方式
进入功能页的唯一方式：在计算器输入一串纯数字密码后按 =。

用户依次输入数字；
按下 = 时，先判断当前输入串是否为已设置的密码；
若等于已设置密码，跳转 FeatureActivity（已设密码场景）；
若不等于密码，则按普通计算器求值逻辑显示结果，不提示"密码错误"，保持伪装。
3.3 首次使用流程
首次启动时 CryptoManager.hasPassword() 返回 false，系统处于未设密码状态；
用户输入默认密码 123456 后按 =，进入 SetupPasswordActivity 设置新密码；
新密码经 PBKDF2 哈希后存入 EncryptedSharedPreferences，不落明文；
设置完成后，后续进入一律以新密码为准。
3.4 伪装保护要点
密码错误时界面表现与普通计算完全一致，不出现错误提示、不震动、不跳转；
密码输入过程中界面不回显为密码框样式，保持计算器外观；
计算表达式与结果的显示规则在密码检测前后保持一致，避免通过行为差异推断隐藏入口。
4. 应用锁流程
4.1 前台检测原理
LockAccessibilityService 继承 AccessibilityService，在 onAccessibilityEvent 中监听 AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED：

事件到达后从 event.packageName 取当前前台包名；
交由 LockRepository 判断该包名是否在锁集合内；
若命中且不在临时解锁白名单中，则拉起 UnlockActivity 遮挡；
若未命中或已在白名单中，不做干预。
无障碍服务的授权由用户在系统设置中手动开启，manifest 中只声明 service 与 meta-data，不自动开启、不引导提权开启。

4.2 解锁与临时放行
UnlockActivity 覆盖在目标应用之上，要求输入密码；
调用 CryptoManager.verifyPassword 校验；
校验通过：LockRepository 将该包名加入会话级临时解锁白名单（可配置时长，默认本次会话），关闭遮挡页，用户进入目标应用；
校验失败：回到锁屏界面并保持遮挡，不泄露失败原因细节。
4.3 防绕过设计
绕过途径	防护措施
返回键	UnlockActivity 屏蔽返回键直接退出；遮挡页未校验通过时不响应返回关闭操作
Home 键	回到桌面后服务继续监听；再次打开被锁应用时重新检测，白名单之外仍需解锁
最近任务切换	从最近任务切回被锁应用时，窗口状态事件再次触发检测；不在白名单内则重新遮挡
熄屏后解锁	熄屏/锁屏再亮屏后，会话状态按策略重置或重新校验；被锁应用回到前台时重新检测
遮挡页任务栈	UnlockActivity 使用合适的启动模式与任务栈标识，避免被用户从最近任务中滑过遮挡页后绕过；遮挡页保持在目标应用之上
服务被关闭兜底	当检测到无障碍服务被系统或用户关闭时，功能主页与引导页提示服务状态失效，并提供跳转无障碍设置重新开启的入口；本项目不能强制阻止用户关闭服务（见 1.4）
4.4 无障碍授权路径与引导话术
不同国产 ROM 的无障碍入口路径存在差异，FeatureActivity 提供跳转到系统无障碍设置的按钮，并在页面上按机型展示对应路径：

品牌/ROM	大致授权路径	引导话术（示例）
小米（MIUI / HyperOS）	设置 → 更多设置 / 隐私保护 → 无障碍 → 已下载的服务 → 找到本应用 → 开启	"请在无障碍列表中找到本应用并开启服务；如系统弹出权限提示，请选择允许。"
华为（EMUI / HarmonyOS）	设置 → 辅助功能 → 无障碍 → 已安装服务 → 找到本应用 → 开启	"进入辅助功能下的无障碍页面，在已安装服务中开启本应用。"
OPPO（ColorOS）	设置 → 其他设置 / 系统设置 → 无障碍 → 已安装服务 → 找到本应用 → 开启	"在其他设置的无障碍中，为已安装的本应用开启服务。"
vivo（OriginOS / Funtouch OS）	设置 → 快捷与辅助 / 更多设置 → 无障碍 → 已下载服务 → 找到本应用 → 开启	"在快捷与辅助的无障碍页面开启本应用服务。"
三星（One UI）	设置 → 辅助功能 → 已安装的应用 → 找到本应用 → 开启	"在辅助功能的已安装应用列表中开启本应用。"
兜底说明：部分 ROM 还会对后台保活、自启动施加限制，若服务在锁屏后被系统回收，引导用户在系统电池/后台管理中允许本应用保留后台；本项目不通过提权手段绕过这些系统限制。

5. 图标隐藏实现
5.1 实现原理
图标隐藏基于 Android 的 activity-alias 机制：

在 manifest 中声明一个指向 CalculatorActivity 的 launcher alias（带 LAUNCHER category），桌面图标实际由该 alias 提供；
IconHideManager 调用 PackageManager.setComponentEnabledSetting(componentName, newState, flags) 切换该 alias 的启用状态：
禁用 alias：COMPONENT_ENABLED_STATE_DISABLED，桌面不再显示本应用图标；
启用 alias：COMPONENT_ENABLED_STATE_ENABLED，桌面图标恢复。
隐藏后，应用本身仍安装在设备上，可通过密码入口对应的组件名、或系统设置中的应用管理重新找到；本机制不卸载应用、不隐藏其他应用。
5.2 隐藏与恢复步骤
隐藏图标：

用户在 FeatureActivity 打开"隐藏图标"开关；
IconHideManager 校验当前密码状态后，将 launcher alias 设置为 disabled；
桌面刷新后本应用图标消失；进入方式改为通过其他已知入口（如桌面其他快捷方式、系统设置）唤起 CalculatorActivity。
恢复图标：

通过可用入口进入 FeatureActivity；
关闭"隐藏图标"开关；
IconHideManager 将 alias 重新设置为 enabled，图标回到桌面。
5.3 国产 ROM 差异与局限
部分 ROM 桌面有图标缓存，禁用 alias 后可能需要等待桌面刷新或重启桌面才生效；
部分系统在隐私空间、双应用等场景下会重复生成入口，普通权限无法统一清除；
隐藏仅作用于本应用自身的 launcher alias，不能隐藏系统应用或其他第三方应用；
若用户在系统设置中清除桌面数据，图标可能重新出现，这属于系统行为，应用层无法强制锁定。
6. 密码与加密存储
6.1 存储结构
主密钥：使用 Android Keystore 生成并保管非对称/对称主密钥，密钥不出 Keystore 硬件/TEE 保护边界；
加密持久化：基于 androidx.security:security-crypto:1.0.0 的 EncryptedSharedPreferences，仅对密码哈希与盐的存储整体加密；
密码哈希：密码不直接存储，使用 PBKDF2WithHmacSHA256 加盐哈希后保存哈希值与盐值；校验时对输入重新哈希并比对；
明文禁止：代码与存储中均不出现密码明文，日志、崩溃上报中不打印密码或哈希可推导出的敏感片段。
6.2 CryptoManager 接口
方法	职责
hasPassword(): Boolean	判断是否已设置密码（读取加密存储中的标记位）
setPassword(raw: String)	生成随机盐值，PBKDF2 哈希后保存盐值与哈希，标记为已设密码
verifyPassword(raw: String): Boolean	取已存盐值对输入哈希，与已存哈希常量时间比对，返回是否匹配
6.3 密码修改流程
首次设置与修改共用 SetupPasswordActivity 同一页面；进入功能主页本身已通过密码校验，原型简化为不单独校验旧密码；
用户两遍输入新密码，确认两次输入一致后；
调用 setPassword 重新生成盐值与哈希，覆盖旧记录；
修改成功后返回功能主页；旧哈希立即失效。
旧密码校验作为后续增强项，正式版可在进入改密页前增加原密码校验；原型当前不实现该步骤。

6.4 校验流程
任意解锁/修改密码场景收集用户输入；
CryptoManager.verifyPassword 在加密存储内完成哈希比对；
比对通过放行；失败则保持当前遮挡/限制状态，不回显密码强度之外的额外提示。
7. 安卓 13 权限清单
7.1 权限/能力取舍表
权限 / 能力	是否申请	说明
INTERNET	不申请	原型为纯本机自用工具，不联网、不上传数据；后续多端同步再单独评估
无障碍服务（AccessibilityService）	声明 service + meta-data，用户手动授权	manifest 只做组件声明；授权必须由用户在系统设置中手动开启，用于前台包名检测
FOREGROUND_SERVICE	预留，原型可不启用	仅在后续用前台服务保活时申请；原型阶段不常驻前台服务
<queries>（MAIN/LAUNCHER）	使用	在 manifest 的 <queries> 中声明 MAIN + LAUNCHER intent，读取本机可启动应用列表
QUERY_ALL_PACKAGES	不申请	应用列表读取通过 <queries> 限定查询范围，不使用全包可见性权限，降低审核敏感度
PACKAGE_USAGE_STATS	不申请	本方案前台检测依赖无障碍事件回调，不需要读取使用情况统计；usage stats 权限在多数市场审核中属于高敏感权限，故不使用
DEVICE_ADMIN（设备管理员）	不申请	不注册 DeviceAdminReceiver，不做设备策略锁定
MANAGE_EXTERNAL_STORAGE	不申请	文件加密属于后续迭代；原型不做全外部存储访问，按应用私有目录与系统分享机制处理
摄像头 / 麦克风 / 定位 / 通讯录 / 短信 / 通话记录	不申请	与本机自用隐私定位无关，且属于监控类高敏感权限
7.2 为什么无障碍方案不需要 PACKAGE_USAGE_STATS
传统应用锁常通过 UsageStatsManager 轮询前台应用包名，因此需要 PACKAGE_USAGE_STATS。本方案改为无障碍路线：TYPE_WINDOW_STATE_CHANGED 事件由系统在窗口切换时主动回调，事件中直接携带 packageName，应用无需轮询使用情况统计，也无需读取历史用量记录，因此不申请该权限。

7.3 提权口径再次声明
本项目无 root、无 Shizuku、无 ADB 提权、无设备管理员、无超级权限；不依赖任何隐藏 API 或系统签名豁免。所有受限系统能力均以普通应用可获得的接口为边界。

8. 模块时序
8.1 场景一：首次启动设置密码
桌面点击图标，启动 CalculatorActivity；
CryptoManager.hasPassword() 返回 false，界面按普通计算器运行；
用户输入默认 123456，按下 =；
CalculatorActivity 检测当前未设密码且输入串匹配默认口令，跳转 SetupPasswordActivity；
用户输入新密码并二次确认；
SetupPasswordActivity 调用 CryptoManager.setPassword，生成盐值与 PBKDF2 哈希写入 EncryptedSharedPreferences；
标记已设密码，跳转 FeatureActivity；
后续启动以新密码为唯一进入口令。
8.2 场景二：勾选加锁应用
用户在 FeatureActivity 进入加锁应用列表；
LockedAppsActivity 通过 <queries> 限定的查询读取本机可启动应用，交由 LockedAppsAdapter 展示图标与名称；
用户勾选目标应用；
LockedAppsActivity 将勾选结果写入 LockRepository，持久化到普通 SharedPreferences；
LockRepository 内存缓存与持久化记录保持一致，供无障碍服务读取。
8.3 场景三：解锁使用被锁应用
用户在桌面打开某个被锁应用；
LockAccessibilityService 收到 TYPE_WINDOW_STATE_CHANGED，取前台包名；
LockRepository 判断命中锁集合，且该包名不在临时解锁白名单；
服务拉起 UnlockActivity 遮挡目标应用；
用户输入密码，UnlockActivity 调用 CryptoManager.verifyPassword；
校验通过：LockRepository 将该包名加入会话级临时解锁白名单，关闭遮挡页；
用户进入应用使用；退出、切换任务或熄屏后，再次前台打开时按 4.3 的防绕过规则重新检测。
8.4 场景四：隐藏 / 恢复图标
用户在 FeatureActivity 切换"隐藏图标"开关；
隐藏：IconHideManager 调用 setComponentEnabledSetting 禁用 launcher alias，桌面图标消失；
恢复：用户通过可用入口再次进入 FeatureActivity，关闭开关，IconHideManager 重新启用 alias，图标恢复；
全过程不卸载应用、不改动其他应用入口。
9. 进阶虚拟化路线（只说明，不实现）
9.1 原理概述
应用虚拟化/克隆容器的典型思路包括：

VirtualApp 类容器：在本应用进程内虚拟出在本应用进程内虚拟出一套安装环境，被"克隆"的应用在容器内运行；
Hook AMS（ActivityManagerService）：通过动态代理 Hook 系统服务调用，伪装启动与身份信息；
DexClassLoader 伪造身份：加载外部或重打包的 DEX，伪造包名、签名与组件身份。
9.2 风险与兼容性问题
非 SDK 接口限制收紧：Android 13 / 14 对 Hidden API 与反射调用系统服务的限制持续收紧，Hook 方案极易在新版系统上失效或导致崩溃；
机型碎片化：各厂商 ROM 对系统服务与进程模型做了定制，同一 Hook 在不同机型上兼容性差异很大，维护成本高；
政策敏感：容器化、身份伪造类能力在 Google Play 与国内市场审核中属于高风险类目，容易被判定为违规；
合规边界：虚拟化能力一旦被用于多开账号、绕过设备限制或伪造身份，极易滑向违规用途，与本项目"本机自用"定位冲突。
9.3 原型决策与替代建议
本原型不实现任何脆弱 Hook 与虚拟化容器。满足类似需求时优先采用：

本方案的无障碍应用锁：保护本机已安装应用的入口；
系统自带应用分身/双应用：由系统提供的合法多开能力；
访客空间 / 多用户空间：由系统隔离不同使用场景。
10. 上架与合规注意事项
10.1 Google Play 无障碍服务政策
无障碍服务在 Google Play 属于受限权限，上架时必须在表单中明确填写服务用途：用于设备持有者本人锁定指定应用入口，不用于监控、不用于读取其他应用内容；
应用描述、截图、隐私政策中不得出现"监控""追踪""偷窥""防查岗"等表述；
需要保证服务可被用户随时在系统设置中关闭，且应用内提供明确的关闭/卸载路径；
不申请 QUERY_ALL_PACKAGES、PACKAGE_USAGE_STATS 等敏感权限，降低政策审查风险。
10.2 国内市场审核
国内应用商店通常要求说明权限用途、提供隐私政策与个人信息收集清单；
无障碍、后台运行类能力需在审核材料中解释具体使用场景；
图标伪装类设计需注意：应用名、包名、商店页面必须如实标注为隐私工具，不得以伪装方式误导审核或用户。
10.3 隐私政策要点
明确声明：本应用为本机自用工具，不收集、不上传、不共享用户个人数据；
列明使用的权限及其用途（仅无障碍服务用于前台应用锁定）；
说明数据存储位置：密码哈希与盐保存在本机加密存储，锁集合保存在本机普通持久化存储，临时解锁白名单仅存于内存；
提供数据删除方式：卸载应用即清除本机数据；
说明适用人群：设备持有者本人使用，不用于对他人设备或账号的任何操作。
11. 后续迭代路线图
阶段	目标	主要内容	依赖的新权限 / 能力	风险标注
阶段一：MVP 应用锁	计算器外壳 + 无障碍应用锁 + 密码加密	CalculatorActivity、SetupPasswordActivity、FeatureActivity、LockedAppsActivity/Adapter、LockAccessibilityService、UnlockActivity、CryptoManager、LockRepository、IconHideManager	无障碍服务（用户手动授权）；<queries> 应用列表查询	低：全部为普通接口；服务可能被系统回收，需引导保活
阶段二：文件/笔记加密库	在加密存储中存放本人文件与笔记	加密笔记、文件导入私有加密目录、查看与删除	应用私有目录读写；系统文件选择器（SAF）；不申请 MANAGE_EXTERNAL_STORAGE	中：需处理大文件加密性能与密钥轮换；不跨应用读取他人文件
阶段三：伪装增强	外壳细节、桌面入口灵活性、外观一致性	计算历史清理、入口别名管理、图标与名称的本机设置项	不新增敏感权限；仍受 activity-alias 机制限制	中：伪装能力受国产 ROM 缓存与桌面实现限制，不能保证所有机型一致
阶段四：多端同步（可选）	加密备份到用户自选的云端或其他设备	端到端加密备份、密码学导出与恢复	届时再评估 INTERNET 与加密传输；同步内容必须端到端加密	高：联网后隐私合规责任显著增加；需重新做权限评估与隐私政策；默认不启用
路线图每进入下一阶段，均需重新核对合规红线：不监控他人、不窃取数据、不提权、不实现虚拟化伪造身份。

配套原型工程说明
工程目录：CalculatorLock/（与本文档同级目录下），包名 com.example.calculatorlock。
打开方式：在 Android Studio 中选择 Open，定位到 CalculatorLock/ 目录打开；等待 Gradle 同步完成（Gradle Wrapper 7.5、AGP 7.4.2、JDK 11+）。
编译基线：compileSdk 33、targetSdk 33、minSdk 26；依赖 androidx.core-ktx、androidx.appcompat、com.google.android.material、androidx.recyclerview、androidx.security:security-crypto:1.0.0。
首次运行：安装启动后，外壳为普通计算器；输入默认密码 123456 按 = 进入设置密码流程；使用应用锁前，必须由用户在系统设置中手动开启无障碍服务（路径见第 4.4 节），原型不自动开启、不做任何提权操作。
工程口径：关键类附中文注释；目录结构、gradle、manifest、类与资源互相引用闭环；沙箱环境不要求本地真实编译，工程应可在 Android Studio 打开后同步编译。
