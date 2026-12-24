# 保守範囲（提案）

2026-12-24 時点の既定ブランチ `undefined` と未解決Issueを確認。関連Issue: #8。

## 位置付け

**実験（Go CLI契約のV移植・性能比較）** を現状の資料・実装・検証結果に基づく保守上の提案とする。

READMEはGoの固定参照SHA 6638228b9acfa6256805f5e57bdd75f4ca80e084から移植し、baselineはLinux 55件・Windows49件（POSIXシグナル6件skip）で、Goより遅いと記録。JSON/sort最適化の結果はV内部比較であって新たなGo比較ではない。配布済みバイナリの提供はまだない。

## 保守対象・対象外

既存CLIオプション・出力・エラー・並行取得・再試行・TLS境界を保つ。Go版の全新機能や内部実装は自動移植せず、互換性の課題を個別に検討。接続再利用はopt-inのまま。公開サービスに負荷を掛けるベンチマークや未測定の性能向上主張は対象外。比較は同一の入力、出力、条件で記録する。

## 依存更新

`scripts/v-revision` と `scripts/vc-revision` のV/VC/TCC、Linux OpenSSL/Boehm GC、Windows MSVC/Mbed TLSの再現可能な構成を保持。変更するときは両OSで検証する。自動更新設定は確認できない。

## CI・再検証

既存 `ci.yml` のLinux/WindowsネイティブCI、静的検査・単体・ループバック・出力並行契約・ベンチマークsmokeを維持。`tests/integration.py` と `tests/output_concurrency.py` 等を使用。CIのbenchmark smokeには性能閾値がないため本計測とは別。ライブ接続や新しいGo比較は通常CI成功から推測しない。

今回の変更は保守範囲を文書化するだけであり、実装・依存更新設定・CI設定・リリース・アーカイブ・他Issueの状態は変更しない。新しい機能開発や終了を確定するには個別の判断を必要とする。
