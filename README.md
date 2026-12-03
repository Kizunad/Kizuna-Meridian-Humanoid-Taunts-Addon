# Kizuna 经脉类人垃圾话

Minecraft 26.2 Fabric 附属：Vanilla-Humanoid-Threatening 认领的生人（村民、流浪商人与五种灾厄村民）
经 Vanilla-Damage 受击时朝攻击者吐一句垃圾话。攻击者是玩家时台词里是玩家名，是其他生物时是该生物的翻译名；
附近玩家在聊天栏看到浅灰色的「<说话者> 台词」，说话者头顶同时出现 4 秒的说话气泡（像素圆角框、底部小尾巴指向头顶，半透明白底黑字）。

行为、命令、配置、台词数据、整合接口与验证记录统一维护在 [Wiki](docs/wiki/Home.md)。

原创部分采用 [PolyForm Noncommercial 1.0.0](LICENSE)，第三方依赖见 [许可说明](THIRD_PARTY_NOTICES.md)。

## 构建与测试

不需要维护者用的 kz 脚本。装好 JDK 25，把 [Kizuna-Meridian-Mod-Framework](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework) 和本仓克隆到同一个目录，在本仓目录运行：

```sh
python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py
./gradlew test
```

`siblings.py` 克隆缺的兄弟仓，并编好编译时要读的别的仓 JAR。GameTest、客户端验收和提 PR 的约定见[参与开发](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework/blob/main/CONTRIBUTING.md)。
