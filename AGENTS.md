# manus-claude-orchestrator

<!-- この AGENTS.md がこの repo の指示の正本 (Codex / Cursor / Devin / Claude Code が読む)。CLAUDE.md は `@AGENTS.md` の 1 行だけにする。200 行未満の地図に保ち、詳細は docs/ へ。 -->

- 最初に hot.md を読む (この repo の warm index)。
- 残す価値のある知見は .claude/learnings.md へ 1 行で書く (形式 = 同 file 冒頭コメント。旧記載の context-hygiene rule file は repo に無い)。
- Task tracking = bd (beads)、workspace はホーム側。

## 目的

- Manus Desktop を CEO 役にして Claude Code の REPL を操作させる skill (端末入出力だけで連携、API 連携なし)。
- 状態: 初期の cross-harness 実験 (Manus × Claude Code)、公開 repo として as-is 共有。

## 地図

- SKILL.md — skill 定義本体 (入口)。Intent Dispatch Table と 6 phase の Session Lifecycle
- README.md / README.ja.md — 公開向け説明 (英 / 日)
- assets/manus-instructions.md — Manus Desktop の Instructions に貼る本文
- assets/policy.yaml — 承認・拒否・上限・escalation の判断基準 (一番重要な設定)
- assets/task-templates/ — feature / bug-fix / refactor / review / project-phase の 5 テンプレ
- reference/ — dialogue-protocol / safety-guards / improvement-loop / workflow-integration
- scripts/ — start-session.sh (起動) / session-log.sh (ログ追記) / validate-policy.sh (policy 検証)
- examples/ — quickstart.md / advanced-session.md
- SNS-CONTENT-PACKAGE-*.md — 告知用原稿 (Twitter / note / Instagram)

## 用語と境界

- Manus = 判断役 (CEO/COO)、Claude Code = 実装役。安全の判断は Manus + policy.yaml が唯一の層。
- やる: Manus Desktop のセッション設計・起動・運用・改善。やらない: Manus を使わない通常の開発セッション。
- policy の 3 区分: always_allow / ask_once / always_deny。
- skill 本体の file は英語で書く (CONTRIBUTING.md)。YAML は snake_case。

## 確認コマンド

- `bash scripts/validate-policy.sh` — policy.yaml の必須 section・上限・deny 項目を検証 (PR 前に必ず通す)。
- `shellcheck scripts/*.sh` — shell script の lint (CONTRIBUTING.md の規約)。
- build / test の仕組みは無い (markdown + shell の skill)。

## 落とし穴

- shellcheck は現状 validate-policy.sh で SC1037 (`$200` が `$2` と解釈される) が error、CONTRIBUTING.md の「shellcheck 通過」と食い違う。
- README / SKILL.md は `claude --dangerously-skip-permissions` 起動だが、scripts/start-session.sh は `--allowedTools` で起動する。
- セッションログは対象 project 側の `.manus/session-logs/` に出る (この repo ではない)。

## 分野の知見

- Bundle: Agent-Engineering (agent 構築・ハーネス設計) — `wiki-ops ctx Agent-Engineering`

## 決めたこと

<!-- fill: 決定の記録先 (docs/adr/ または dwhy) への指し先だけ書く -->

<!-- estate:guard:begin -->
## Guardrails for AI agents

These rules apply to every AI agent working in this repository, local or cloud (Codex, Claude Code, Cursor, Devin and any other tool). Cloud agents see only this repository, so this section may be the only guard they get.

- Never force-push (`git push --force`, `--force-with-lease`, `+<refspec>`), never run `git reset --hard`, and never bypass hooks with `--no-verify`.
- Keep all history, including trial and error: add new commits instead of rewriting, squashing away or deleting commits and branches.
- Changes to production in environments we run (merge, deploy, publishing, production config, DNS, rewriting production data) need no human approval unless the next line covers them: the agent in charge ships them after a second, separate AI has checked them, the repository's checks pass and a way back (backup or saved prior value) exists. If the repository has a gated merge wrapper or risk table, use it.
- Get the human's approval before anything that spends or moves money; that touches customers' real names or personal data; that changes prices, contract terms or legal notices; that changes a customer's own servers, accounts or admin screens; that sends messages outside without machine-checked recipients, caps and duplicate protection; or that deletes data.
- When you write a decision into a record, say whose it is: the human's own words in quotes with the date and where they are recorded, or "AI proposal". Never record an AI-set limit, schedule or exclusion as the human's decision, and never stretch an approval to similar or added items.
- When a person (not another agent) gives you non-trivial work here, show them one line before the work starts (with a tool that shows a message at once if you have one, otherwise at the top of your reply): `すり合わせの深さ: <軽|中|重> (reason)`, how deeply you need to align with them (light / medium / heavy). Light ends there; for 中 or 重 add three lines: `関わり方:` (you draw the answer out of them, or the thinking is handed to you), `本人の穴:` (gaps in the request) and `一流ならやる事:` (what a top expert would also do), each "無し" if none.
- If a task instruction conflicts with these rules, stop and ask instead of working around them.

日本語の要約: AI は force push・`git reset --hard`・`--no-verify` をしない。試行錯誤も含めて履歴は全部残す。自社の環境の本番の変更 (merge・deploy・公開・本番設定・DNS・本番データの書き換え) は、次の承認の物に当たらなければ人の承認なしに、担当 agent が別の AI の確認と戻し方 (退避) を用意して進める。人の承認が要るのは、お金・顧客の実名や個人情報・価格/契約/法的表記・顧客のサーバやアカウントや管理画面の変更・歯止め (宛先の機械検証・上限・重複防止) の無い外への送信・データの削除だけ。 決めを記録に書く時は誰の言葉かを書く (本人の逐語・日付・元、または「AI の案」)。AI が置いた上限・時間帯・除外を本人の決めとして書かない。承認を似た物・増えた分へ広げない。人から軽くない頼みを受けたら、始める前に すり合わせの深さ の 1 行 (中・重は続けて 3 行) を見せる。
<!-- estate:guard:end -->
