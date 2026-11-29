<div align="center">


# BetterHyperOS

#### A guide aimed at optimizing HyperOS cloud control and privacy reporting

#### 一份旨在优化HyperOS云控与隐私上报的操作指南

</div>

## Use cases

HyperOS2-HyperOS4
 
## Things to know

We have referred to some communities and GitHub maintenance projects and have compiled the following content(Only compiler). Operations carry certain risks, so please proceed with caution.***We are not responsible for any losses caused by this project proposal.***
> 我们参考了一些社区和 github 维护项目，整理了以下内容(仅做整理)。操作存在风险，请务必谨慎行事,. 
***因实施本项目建议而造成的损失, 概不负责.***
本项目与小米、中国联通等厂商无隶属或合作关系。

*Contact us in issues*
*如有需要请在issues联系*

## Guidance

### 1. root/Xposed 请先参考以下项目
- [`universal-android-debloater-next-generation`](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation)
- [`HyperCelier`](https://github.com/ReChronoRain/HyperCeiler)[recommend]
- [`xsof-privacy`](https://github.com/yunyizea/xsof-privacy)
- [`hyperguard`](https://github.com/vivibibi30/hyperpguard)
- [`Hyper 隐私卫士`](io.github.hyperprivacyguard)
- [`Hide My Applist`](https://github.com/Dr-TSNG/Hide-My-Applist)

## 2. 无root 隐私保护(Privacy protection)

通常使用`adb`禁用/冻结/挂起以下应用, 或使用**[canta](https://github.com/samolego/Canta)**等进行卸载


### Symbol explanation

- **Operation**：`reserve`、`freeze`、`delete`
- **Symbol**：
  - `▲`：在执行 `pm uninstall --user 0` 时部分系统因版本问题触发 `Failure [-1000]`，可改用 `disable-user` 或 `suspend`进行冻结或挂起, 若挂起失败, 请尝试[`Hail`]()等项目原理处理
  - `△`：执行 `pm disable-user` 时可能触发 `SecurityException: Cannot disable system packages`，可改用 `pm suspend` 或 `appops` 断网
  - `▼`：操作后可能会导致特定系统功能失效，需根据个人使用习惯取舍

---
#### 可结合使用项目

- [`android-ad-cleaner`](https://github.com/rddmwmddr/android-ad-cleaner)

#### IMPORTANT

`SystemHelper`务必先进行卸载

#### A. 遥测 / 日志上报

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 小米统计 | `com.miui.analytics` | **delete** | 所有小米系 App 埋点出口；删除无功能损失，个别 App 首启微卡 |
| 体验改进计划 | `com.miui.misightservice` | **delete** | 用户行为路径上报；删除无影响 |
| UI 行为上报 | `com.miui.uireporter` | **delete** | 界面控件级操作事件上报；删除无影响 |
| 用户反馈 | `com.miui.bugreport` | **delete** | 日志/截图上传；删除后无法使用自带反馈 App `▼` |
| 安全 OneTrack | `com.xiaomi.security.onetrack` | **delete** | 安全 SDK 设备指纹与风控事件上报 |
| 音频监控 | `com.miui.audiomonitor` | **delete** | 通话质量/音频链路指标上报 |
| 功耗洞察 | `com.miui.powerinsight` | **delete** | 各 App 唤醒/耗电行为统计上报 |
| 高通设备统计 | `com.qualcomm.qti.devicestatisticsservice` | **delete** | 基带/连接/性能统计回传高通 |
| 设备诊断 | `com.android.devicediagnostics` | **delete** | 诊断数据/异常日志上传（Google 侧） |
| 系统追踪 | `com.android.traceur` | **delete** | 系统级 trace 日志记录 |
| 端侧个性化 | `com.android.ondevicepersonalization.services` | **delete** | 云端下发模型 + 使用数据回传 |
| 联邦计算 | `com.android.federatedcompute.services` | **delete** | 模型训练梯度聚合上报 |
| 位置历史记录 | `com.google.android.gms.location.history` | **delete** | 完整移动轨迹上报 Google（时间轴） |
| 内容捕获 | `com.miui.contentcatcher` | **freeze** `▼` | 读取剪贴板与屏幕文字供识屏；直接删除可能导致识屏崩溃 |
| 内容扩展服务 | `com.miui.contentextension` | **freeze** `▼` | 识屏快捷操作，配合 contentcatcher 联网 |
| 工程测试 CIT | `com.miui.cit` |**自行决定**`▼` | 硬件自检，部分自检项会上传日志；删除丢失售后检测入口 |

#### B. 广告 /推荐 类

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 智能推荐 | `com.xiaomi.aireco` | **delete** | 广告与内容推荐 SDK；删除无功能损失 |
| 小米画报 | `com.mfashiongallery.emag` | **freeze** `▲` | 锁屏壁纸/广告内容云端下发；|
| 智能助理(负一屏) | `com.miui.personalassistant` | **delete** `▼` | 资讯/服务建议/推广卡片下发；删除后桌面负一屏消失 , 建议删除|
| 黄页 | `com.miui.yellowpage` | **delete** | 云端号码标记库/生活号/名片 |
| 第三方应用推荐 | `com.miui.thirdappassistant` | **delete** | 装完 App 后的"相关推荐"页（纯广告, 强烈建议删除） |
| 广告服务 API | `com.android.adservices.api` | **delete** | Android Privacy Sandbox 广告标识与主题投放 |
| 垃圾清理 | `com.miui.cleanmaster` | **freeze** `▼` | 清理结果页推荐/资讯流；删除失去自带清理功能 |
| 息屏显示 | `com.miui.aod` | **freeze** `▲` | 息屏画报广告位 |
| 系统壁纸 | `com.miui.miwallpaper` | **freeze** `▲` | 锁屏画报宿主；直接删除可能黑壁纸 |
| 主题壁纸商店 | `com.android.thememanager` | **freeze** `▲` | 主题/字体/铃声商店； |
| 应用商店 | `com.xiaomi.market` | **delete** `▼` | 自更新/灰度推送/首页推荐；删除后无法用自带商店更新 App |
| 小米会员 | `com.xiaomi.vipaccount` | **delete** | 权益/活动/push 下发 |
| 游戏服务/SDK | `com.xiaomi.migameservice` / `.sdk.service` | **delete** | 游戏加速/活动推送/浮窗与推荐 |
| 游戏性能优化 | `com.xiaomi.joyose` | **delete** | 采集游戏运行数据回传做调度画像 |
| 弹幕通知 | `com.xiaomi.barrage` | **delete** | 读取通知内容做解析（隐私敏感, 强烈建议删除) |
| 扫一扫 | `com.xiaomi.scanning` | **delete** `▼` | 二维码/翻译走云端识别；删除失去自带扫一扫 |
| 相册 / 编辑 | `com.miui.gallery` / `.mediaeditor` | **reserve** `▼` | 云端模板/回忆视频/AI 功能下发；删除导致自带相册不可用 |
| 打印服务推荐 | `com.google.android.printservice.recommendation` | **delete** | 云端推荐打印插件 |
| 运营商书签 | `com.android.providers.partnerbookmarks` | **delete** | 运营商书签/门户云端下发 |

#### C. 云控配置通道

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 系统更新 | `com.android.updater` | **freeze** `△` | OTA 系统更新；若无法冻结请尝试挂起；挂起后收不到更新 `▼` |
| 小米推送/账号框架 | `com.xiaomi.xmsf` / `keeper` | **reserve** | 小米推送/账号/云控开关底座；删除导致小米账号、查找手机全废 |
| 小米设置 | `com.xiaomi.misettings` | **reserve** | 体验计划/隐私开关入口；删除后无法在设置中关闭广告开关 |
| 小米账号 | `com.xiaomi.account` | **reserve** | 云服务/查找设备底座 |
| GPU 驱动更新 | `com.xiaomi.ugd` | **reserve** | 驱动云端更新；删除可能影响新游戏兼容性 |
| 远程开通/SIM激活 | `com.xiaomi.otrpbroker` / `.simactivate` | **reserve** | 运营商业务开通与上报 |
| 工程模式/远程诊断 | `com.xiaomi.mtb` | **reserve** | 售后检测入口 |
| 远程密钥/设备锁定 | `com.android.rkpdapp` / `.devicelockcontroller` | **reserve** | Google 远程配置与防回滚/防盗策略 |
| 企业 MDM 策略 | `com.android.managedprovisioning` | **delete** | 企业策略下发；无工作资料可删 |
| GMS/开机配置 | `com.google.android.configupdater` / `.onetimeinitializer` | **delete** | Google 云控配置与开机首次配置 |
| IMS 权益开通 | `com.android.imsserviceentitlement` | **reserve** | VoLTE/高清通话云端开通；删除可能导致高清通话掉线 |
| 运营商配置/广播 | `com.android.carrierconfig` / `cellbroadcastreceiver` | **reserve** | 运营商配置/小区广播；删除可能导致无信号或收不到紧急警报 |
| 域名校验 | `com.android.statementservice` | **reserve** | Digital Asset Links 校验；删除导致部分 App 深链/登录回调失效 |

#### D. 定位上报链

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 小米融合位置服务 | `com.xiaomi.location.fused` | **freeze** `▼` | 上报 Wi-Fi以及基站指纹, 含有部分广告分析；删除后室内定位精度下降 |
| 网络位置服务 | `com.xiaomi.metoknlp` | **freeze** `▼` | Wi-Fi/基站定位及A-GPS 辅助；删除后冷启动定位变慢 |
| 星历服务 | `com.xiaomi.gnss.polaris` | **freeze** | 联网下载辅助星历 |
| 高通位置服务 | `com.qualcomm.location` | **freeze** `▼` | 高通侧位置服务，回传基站/Wi-Fi |

#### E. 云端 AI / 语音 / 识屏

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 场景感知/智能感知 | `com.xiaomi.aon` | **freeze** `△` | 采集设备状态/场景供米家/省电调度；遇 `Cannot disable`，需改用 `pm suspend` |
| 信任服务/风控 | `com.xiaomi.trustservice` | **freeze** `△` | 安全风控画像；遇 `Cannot disable`，建议挂起或 appops 断网 |
| AI 引擎/场景推荐 | `com.xiaomi.aiservice` / `.aicr` | **delete** | 端侧 AI 计算与场景推荐 |
| 小爱语音全家桶 | `com.miui.voiceassist` / `com.miui.voiceassistProxy` / `com.miui.voiceassistoverlay` / `com.miui.voicetrigger` | **delete** `▼` | 语音唤醒与识别；删除后小爱同学彻底失效 |
| 语音识别/视觉 | `com.xiaomi.mibrain.speech` / `.aiasst.vision` | **delete** | 云端语音识别与视觉识别 |
| 通信云调度 | `com.xiaomi.hypercomm` | **reserve** | 跨端通信云调度 |

#### F. 云备份与同步

| 应用名 | 包名 | 操作 | 功能及后果 |
| :--- | :--- | :--- | :--- |
| 小米云盘 | `com.miui.newmidrive` | **delete** `▼` | 云盘同步；删除后失去自带云盘功能 |
| 备份/换机 | `com.miui.backup` / `.huanji` | **delete** `▼` | 本地/云端备份与换机 |
| 通话/共享存储备份 | `com.android.calllogbackup` / `.sharedstoragebackup` | **delete** | 通话记录与共享存储备份 |
| 密码保险箱 | `com.miui.passwords` | **reserve** `▼` | 密码云同步；删除后失去同步但本机填充仍在 |
| 跨端互联/投屏 | `com.miui.mi_connect_service` / `.mirror` | **delete** `▼` | 跨端互联与投屏；删除后小米互传/投屏失效 |
| 车钥匙/数字钥匙 | `com.xiaomi.digitalkey` / `.carlink` | **reserve** `▼` | 车钥匙云端证书；有小米汽车/合作车型则必须保留 |

#### G. 其他

针对`com.miui.guardprovider`如有root建议采用[AntiAntiDefraud](https://github.com/MinaMichita/AntiAntiDefraud)的方案(注: 该hook可能过时)


---
# 免责声明

本指南仅供参考, 对一切行为概不负责,  请在issues中联系我们.
作者不参与、不支持商业销售、付费分发或捆绑获利.
