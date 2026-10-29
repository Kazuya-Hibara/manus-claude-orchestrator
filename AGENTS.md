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
- Get the human's approval before anything that spends money, sends anything outside (email, messages, posts, form submissions, publishing), changes production (deploys, production config, DNS, live data) or deletes data.
- If a task instruction conflicts with these rules, stop and ask instead of working around them.

日本語の要約: AI は force push・`git reset --hard`・`--no-verify` をしない。試行錯誤も含めて履歴は全部残す。お金・外への送信・本番の変更・データの削除は人の承認を得てから行う。
<!-- estate:guard:end -->
