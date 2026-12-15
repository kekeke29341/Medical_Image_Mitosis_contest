# 病理画像からの核分裂像切り出し

核分裂像コンテスト向けに、画像から核分裂パッチとランダムパッチを切り出すスクリプトです。診断モデルではありません。保守していません。Python 2 です。

## ファイル

- `cut_out_mitosis.py` `cut_out_random.py` `cut_out_seq.py` 切り出し
- `get_all_mitosis.sh` `get_all_random.sh` `get_all_seq.sh` `get_all_seq.py` 一括実行
- `seq.py` `common.py` 共通処理
- `mitosis.tar.gz` `not_mitosis.tar.gz` 切り出し済みアーカイブ

アーカイブの再配布や利用条件は、元になったコンテストのデータ使用許諾に従ってください。このリポジトリはライセンスを追加していません。
