# AtlasHardware の運用

このリポジトリはハードウェア詳細の参照専用です。基板設計は [KiCAD_Projects](https://github.com/ChikuwaRobo/KiCAD_Projects) で行い、ここには参照用コピーを置きます。

開発マスターで参照資料や文書を更新したら、作業の区切りごとに変更を確認してコミットし、必ずGitHubのoriginへpushします。リモートのコミットを照合し、他環境の変更を上書きしないようにします。

参照用コピーを更新する際、配線用の `A30_wire` と、JLCPCBのアルミ基板を機械部品として使う `MOTOR_MOUNT_BOARD` は収録しません。
