# 基于SpringBoot+Vue的互联网医院在线问诊与处方流转系统

**项目编号** `NEW-001`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-001，基于SpringBoot+Vue的互联网医院在线问诊与处方流转系统」。具体材料以回复为准。

## 项目简介

建设一套覆盖「问诊—开方—审方—支付—配送—随访」的线上诊疗系统：患者可图文或视频问诊，医生在线开具电子处方，药师双人复核后流转到药房或配送，全过程留痕可追溯，并支持复诊续方与用药提醒，降低患者往返成本。

线下门诊排队时间长，复诊患者为开一张处方也要跑医院。医生碎片时间无法利用，而处方流转、药师审方、药品配送之间缺少系统串联，纸质处方一旦流出难以追溯。现有的一些问诊工具只做到图文聊天，处方仍靠线下补开，闭环没有打通。

#### 适用角色

- **患者**　发起问诊、上传检查报告、支付处方、查看配送进度与用药提醒。
- **医生**　接诊、查看病历、开具处方、发起随访。
- **药房管理员**　处方配药、发药或交付配送。
- **平台管理员**　医生资质审核、科室与药品维护、纠纷处理、数据看板。

#### 核心功能

**患者端问诊**

- 患者发起问诊、与医生沟通、上传资料的完整路径。
- **发起问诊**　填写主诉、上传检查报告，选择图文或视频，支付问诊费后进入排队。
- **图文沟通**　支持文字、图片、语音，消息 3 秒内送达，医生已读状态可见。
- **视频问诊**　到号后推送进入房间，通话记录留存时长用于计费核对。

**医生工作台**

- **待接诊队列**　按等待时长排序，超时未接诊自动转派或退款。
- **患者档案查看**　问诊时自动带出既往史、过敏史、历史处方。
- **开具处方**　选择药品、填写用法用量，系统校验过敏史与配伍禁忌。
- **随访管理**　对慢病患者设置随访计划，到期提醒。

**药师审方**

- 处方合规性审核，是线上开药的安全闸门。
- **待审列表**　按开方时间排序，显示处方金额、药品数、患者过敏史。
- **审核通过**　通过后生成待支付订单，通知患者。
- **用药指导**　审核时附加用药说明，随订单推送给患者。

**平台管理**

- **医生资质审核**　上传执业证、职称证，管理员审核通过后才可接诊。
- **药品维护**　增删改药品、调整价格与库存，停用后不再出现在开方池。
- **订单与退款**　查看订单、处理退款申请，退款需填写原因。
- **数据看板**　问诊量、处方量、审方通过率、平均响应时长。

**用药提醒与随访**

- 把一次性问诊延伸为持续管理。
- **用药提醒**　按处方用法生成提醒计划，小程序订阅消息推送。
- **依从性记录**　患者打卡，医生端可见服药完成率。
- **复诊提醒**　处方到期前 1 天推送复诊提醒。

#### 业务流程与规则

**核心业务流程**

选择科室与医生，提交症状描述和检查报告图片，发起图文问诊。医生接诊后在线沟通，必要时转为视频问诊，形成问诊记录。药师复核处方，通过后生成待支付订单。不通过则退回医生修改。

**关键业务规则**

处方必须经药师审核通过才可支付，未审核处方在患者端不可见金额。同一患者 24 小时内同一科室重复发起问诊需二次确认，避免刷单。医生未在 30 分钟内接诊，系统自动退款并释放号源。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-001/10.jpg)

### 功能要点

- 患者端问诊

- 医生工作台

- 药师审方

- 平台管理

- 用药提醒与随访

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-001」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
