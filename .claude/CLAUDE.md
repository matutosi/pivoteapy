# pivoteapy プロジェクト

R パッケージ [pivotea](../pivotea) の**Python 版** (パッケージ名は `pivotea`)．
集計値ではなく**文字列そのものをセルの値にするピボットテーブル**を作る．
時間割やシフト表のような用途を想定する．ライセンスは MIT．

同じ機能は [convex](../convex) の web アプリにも入っている．

## 主なファイル

- `setup.py` … パッケージ定義 (`pivot` コマンドを提供する)
- `pivotea/pivot.py` … ピボットの本体
- `pivotea/utils.py` … 補助関数
- `pivotea/pivot_desktop.py`，`*.spec` … デスクトップ版と PyInstaller の設定
- `pivotea/generate_test_data.R` / `.py` … テストデータの生成 (R 版と Python 版)
- `pivotea/compare_result.py` … **R 版と Python 版の出力を突き合わせる**
- `data/` … テスト用の入出力
  - `timetable*.xlsx`，`hogwarts*.xlsx` … 入力と設定
  - `*_r.csv` / `*_py.csv` … R 版・Python 版の出力の対 (比較用)

## 決めごと

- **R 版 ([pivotea](../pivotea)) と同じ結果になることを保つ**．
  確認は `compare_result.py` で `*_r.csv` と `*_py.csv` を突き合わせて行う．
- 設定は Excel (`*_setting.xlsx`) で与える．書式は R 版とそろえる．
- README がほぼ空なので，導入方法と使い方を書き足す余地がある．

## 進捗状況

### 現在の状態

- 2026-08-20 08:39
  プロジェクト管理用の `.claude/CLAUDE.md` を新規に設置した．
  **最終更新は 2025-04-03 で，1年以上止まっている**．
  版は 0.1.1．R 版との出力比較用のデータがそろっている状態．

### 次にやること

- README を書く (導入・`pivot` コマンドの使い方・設定ファイルの書式)．
- R 版 ([pivotea](../pivotea)) の現在の仕様と食い違いがないか `compare_result.py` で確認する．
- PyPI へ出すか，GitHub からの導入のままにするか決める．
