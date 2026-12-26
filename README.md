# AtlasHardware

機体の詳細を確認するための参照用リポジトリです。ここでは設計を変更しません。基板の設計・修正は [KiCAD_Projects](https://github.com/ChikuwaRobo/KiCAD_Projects) で行い、必要に応じて参照用コピーを更新します。

[機構のSTEP（2026A）](STEP/ATLAS_2026A_1226.step)

## 基板プロジェクト

2026-12-26 のローカル作業ツリーからコピーしました。基準は [3bfe141](https://github.com/ChikuwaRobo/KiCAD_Projects/tree/3bfe141a0a95e9b1ba1b23fd7b5256d96f2f5407) です。基板名のリンクからフォルダを開き、同名の `.kicad_pro` をKiCadで参照してください。

| 基板 | 設計元のフォルダ |
| --- | --- |
| [mother_4steer_v3](PCB/mother_4steer_v3/) | `Atlas没/mother_4steer_v3/` |
| [DualDCMotorDriver_V4](PCB/DualDCMotorDriver_V4/) | `Atlas/DualDCMotorDriver_V4/` |
| [AtlasSubBoard_V1](PCB/AtlasSubBoard_V1/) | `Atlas没/AtlasSubBoard_V1/` |
| [AtlasIR_LED_V1](PCB/AtlasIR_LED_V1/) | `Atlas没/AtlasIR_LED_V1/` |
| [CubieA7Z_Power_V1](PCB/CubieA7Z_Power_V1/) | `Atlas/CubieA7Z_Power_V1/` |
| [ORION_boost_v4](PCB/ORION_boost_v4/) | `Orion/ORION_boost_v3/` |
| [MA7x2_enc_V1](PCB/MA7x2_enc_V1/) | `Atlas/MA7x2_enc_V1/` |
| [A30_wire](PCB/A30_wire/) | `Atlas/A30_wire/` |
| [MOTOR_MOUNT_BOARD](PCB/MOTOR_MOUNT_BOARD/) | `Atlas/MOTOR_MOUNT_BOARD/` |

電源基板 ORION_boost_v4 はAtlas・Orion共通です。プロジェクト内のライブラリと3Dモデルを同梱しています。外部ライブラリや絶対パスを参照する部品は、環境によって3D表示が欠ける場合があります。

AtlasのMain（mother_4steer_v3）は設計元のGit管理外にあるローカル版です。Main・Sub・IRは設計元の `Atlas没/` にある機体対応版を収録しました。

MainのIMU用3Dモデル `crow_imu.step` は設計元の参照先にファイルがないため、同梱していません。
