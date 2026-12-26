# AI開発品質管理・自動検証キット（無料サンプル）
PythonのCSV集計処理を題材に、仕様・固定入力・固定期待値・別プロセス自動検証によるAI開発の品質管理を学ぶ日本語サンプルです。Case01、固定8件。追加パッケージ・AI API不要。Windows 11とPython 3.14系を主確認対象としています。
## 試してみる
<https://github.com/birmannet/ai-code-quality-check-kit/releases/download/v1.0.0/ai-qa-kit-free-v1.0.zip>から取得し、専用フォルダに展開。PowerShellで展開先に移動します。py -3.14 --version で既存Pythonを確認してください。
pyが使えない場合は python --version を実行し、Python 3.14系を指していることを確認してください。以下の各コマンドの「py -3.14」を「python」に置換します（例：python .\verify.py --case 01 --variant fixed）。3.14系と確認できない場合は実行を止めて既存環境を確認してください。環境構築代行は対象外です。
```powershell
py -3.14 .\verify.py --case 01 --variant buggy
py -3.14 .\verify.py --case 01 --variant fixed
py -3.14 .\verify.py --all --variant fixed --report-out .\reports\run_fixed_01.json
```
期待結果：buggy PASS 2/8、FAIL 6/8、終了1。fixed PASS 8/8、終了0。レポート保存先のreportsフォルダがない場合は検証器が作成します。レポートは既存名を上書きしません。別名を選んでください。固定資産ディレクトリへの保存は拒否します。
## 配布ZIPの構成
cases/01_csv_schema/：サンプル実装、fixtures、expected、test_case.py、事例README。verify.py：検証ランナー。AGENTS.md／CLAUDE.md：AI作業ルール。checklists/acceptance.md、templates/error-report.md：受入・報告ひな型。
## 注意
信頼済みコードのみを実行。OS隔離なし、ハッシュは事後検知。秘密情報・顧客データを含めない。固定テストの合格はその範囲の判定であり、あらゆるコードの保証ではありません。
## ライセンス・詳細
無料版は権利を有する範囲で MIT License（Copyright (c) 2026 バーマン）。同梱の LICENSE を確認してください。配布ファイル：`ai-qa-kit-free-v1.0.zip`（34,021バイト、28ファイル）。SHA-256：`355f9db805d83438293e5a48535d7c3bdcc82419bdab324ebae3054a1de802e8`。
詳しい使い方・追加版：<https://birmannet.com/ai-code-quality-check-kit/?utm_source=github&utm_medium=referral&utm_campaign=abf0005_beta>。
AIに欠陥版を修正させて検証する実践ガイド：<https://github.com/birmannet/ai-code-quality-check-kit/blob/main/docs/ai-repair-guide.md>。


制作方法：仕様整理、コード・テスト・文書の作成と修正に生成AI（ChatGPT、Gemini／Antigravity）を活用し、人による仕様設計・採否判断と固定テストによる検証を行いました。
