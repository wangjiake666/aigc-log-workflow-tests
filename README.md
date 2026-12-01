# AIGC Log 曲线工作流程测试

![AIGC LogC3 项目封面](cover.png)

大开眼界 AI · 王夹克 · v0.1.1 实验版

用于准备 AIGC 灰片参考素材、探索暗部控制与风格调色。

## 下载与操作

- [离线 HTML 工具](index.html)：打开文件后选择 Raw/Download 下载到本地，再用浏览器打开；不依赖达芬奇。
- [Skill 下载：dkyj AIGClogC3](dkyj-aigclogc3.zip)：解压后按宿主支持的 Skill 安装方式使用。
- [完整生成约束](log-mapping.md)：追加到原摄影提示词末尾。
- [操作流程图](workflow-summary.png)
- [实验记录与缺陷](research-notes.zip)：含对照图与技术说明。

## 三步流程

1. 确认原图实际 Gamma，保持 Rec.709 色域，将 Gamma 映射至 LogC3 EI800。
2. 上传处理好的参考素材，追加完整生成约束；不改变原摄影、光比或表演要求。
3. 核对生成映射；吻合时，在达芬奇中以 Rec.709/LogC3 为输入，Rec.709/Gamma 2.4 为输出，再做风格调色。

## 实验边界

参考图转换可计算；模型输出未获官方标准 LogC3 支持确认。16-bit 导出并不增加原始动态范围。检查肤色漂移、暗部纹理和帧间闪烁，不将单次样例差异当作客观宽容度提升。

联系：826701673@qq.com。仅供参考与学习交流。
