# タスクのドメインロジックに CrossHair による契約チェックを採用する

## Status

Accepted（決定後に記録したもの。記録日は 2026-11-29。決定の根拠は PR #14）

## Context

このテンプレートで形式検証を試したかった。CrossHair は記号実行（Z3 SMT ソルバー）で契約を検査するツールで、契約は PEP 316 の docstring に書くため、実行時の挙動は変わらない。`src/api/models.py` と `src/api/database.py` にある純粋なタスクのドメインロジックは、最初の試行の対象として十分に小さかった。

試行で次の限界が分かった。

- 終了コード 0 は契約の証明ではない。予算内に反例が見つからなかったという意味である。わざと壊した実装のうち、予算を上げて初めて捕まったものもある。
- CrossHair は、記号値から pydantic モデルを自力で組み立てられない。手当てが無いと、すべてのパスが UNKNOWN で終わっても `crosshair check` は 0 で終了する。つまり何も検査しないまま無言で成功する。
- 検査している性質は、`tests/test_properties.py` にある Hypothesis の property-based test と大きく重なる。契約もそのテストを元に書いた。

## Decision

- 試行として始めた CrossHair を採用し、使い続ける。
- 契約は、タスクのドメインロジックの関数と `TaskDatabase`（クラス不変条件）に PEP 316 の docstring として書く。
- `crosshair check` を、PR と master への push の CI ゲートとして実行する。
- 実行時は必ず、記号的な pydantic モデルのインスタンスを組み立てる自前のプラグイン `crosshair_plugin.py` を付ける。検査が意味を持つのはプラグイン込みのときだけである。
- `create_task` は対象外にする。`Task` を pydantic の検証を通して組み立てており、その検証が記号値を拒むからである。この組み立てに CrossHair の `register_patch` を導入するときに再検討する。

## Consequences

- CrossHair のジョブが通ることは「予算内に反例が無い」ことを意味し、「証明された」ことは意味しない。対象や予算を変えるときは、ジョブを緑に保つだけでなく、本物の誤りを捕まえ続けられるようにする必要がある。
- プラグインを外したり、プラグインが動かなくなったりしても、ジョブは何も検査しないまま通り続ける。プラグインや pydantic モデルを変える人は、わざと壊した実装がまだ捕まることを確かめる必要がある。
- Hypothesis のテストに対する主な価値は、契約で仕様の境界を宣言できることにある。CrossHair は、負の UTC オフセットを付けた `datetime.max` を渡すと、UTC での値が存在しないため `serialize_datetime` が `OverflowError` を出すことを見つけた。保存されるタイムスタンプがこの境界に達することはなく、契約にはこの境界を宣言した（`raises: OverflowError`）。
- `create_task` を対象外にしたため、タスク ID の採番は作成時ではなく、`TaskDatabase` の不変条件と `delete_task` を通してだけ検査されている。
- CI の crosshair ジョブには約 2 分半かかる。
