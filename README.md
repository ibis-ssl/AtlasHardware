# AtlasHardware

機体の詳細を確認するための参照用リポジトリです。ここでは設計を変更しません。基板の設計・修正は [KiCAD_Projects](https://github.com/ChikuwaRobo/KiCAD_Projects) で行い、必要に応じて参照用コピーを更新します。

[機構のSTEP（2026A）](STEP/ATLAS_2026A_1226.step)

## 基板プロジェクト

2026-12-26 のローカル作業ツリーからコピーしました。コピー時の基準は [3bfe141](https://github.com/ChikuwaRobo/KiCAD_Projects/tree/3bfe141a0a95e9b1ba1b23fd7b5256d96f2f5407) です。表の設計元は、フォルダ整理後の [dbe1b24](https://github.com/ChikuwaRobo/KiCAD_Projects/tree/dbe1b2409abb71f74b3fabf11d8ea9e516a10bdc) 時点のローカル配置を示します。基板名のリンクからフォルダを開き、同名の `.kicad_pro` をKiCadで参照してください。

| 基板 | 設計元のフォルダ |
| --- | --- |
| [mother_4steer_v3](PCB/mother_4steer_v3/) | `Atlas/mother_4steer_v3/` |
| [DualDCMotorDriver_V4](PCB/DualDCMotorDriver_V4/) | `Atlas/DualDCMotorDriver_V4/` |
| [AtlasSubBoard_V1](PCB/AtlasSubBoard_V1/) | `Atlas/AtlasSubBoard_V1/` |
| [AtlasIR_LED_V1](PCB/AtlasIR_LED_V1/) | `Atlas没/AtlasIR_LED_V1/` |
| [CubieA7Z_Power_V1](PCB/CubieA7Z_Power_V1/) | `Atlas/CubieA7Z_Power_V1/` |
| [ORION_boost_v4](PCB/ORION_boost_v4/) | `Orion/ORION_boost_v3/` |
| [MA7x2_enc_V1](PCB/MA7x2_enc_V1/) | `Atlas/MA7x2_enc_V1/` |

電源基板 ORION_boost_v4 はAtlas・Orion共通です。プロジェクト内のライブラリと3Dモデルを同梱しています。外部ライブラリや絶対パスを参照する部品は、環境によって3D表示が欠ける場合があります。

AtlasのMain（mother_4steer_v3）は設計元のGit管理外にあるローカル版です。IR基板（AtlasIR_LED_V1）は設計元の `Atlas没/` に残っているため、ここでは参考資料として収録しています。

MainのIMU用3Dモデル `crow_imu.step` は設計元の参照先にファイルがないため、同梱していません。
