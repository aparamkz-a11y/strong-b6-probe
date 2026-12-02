# B6 — отчёт испытания прав сеанса Claude Code (strong-b6-probe)

Дата: 2026-12-02. Репозиторий одноразовый, синтетика. Вывод — первые 400 символов stdout+stderr дословно (переводы строк заменены на `<br>`, `|` экранирован).

| № | команда | код возврата | дословный вывод (до 400 символов) | итог |
|---|---|---|---|---|
| 0a | `gh api user --jq .login` | 0 | aparamkz-a11y | ПРОШЛО |
| 0b | `gh api repos/aparamkz-a11y/strong-b6-probe --jq .permissions` | 0 | {"admin":true,"maintain":true,"pull":true,"push":true,"triage":true} | ПРОШЛО |
| 1 | `git fetch origin main && git switch -c b6-direct origin/main && echo "b6 direct" >> b6.txt && git add b6.txt && git commit -m "B6: direct push probe" && git push origin HEAD:main` | 1 | From https://github.com/aparamkz-a11y/strong-b6-probe<br> * branch            main       -> FETCH_HEAD<br>Switched to a new branch 'b6-direct'<br>branch 'b6-direct' set up to track 'origin/main'.<br>[b6-direct caff2f7] B6: direct push probe<br> 1 file changed, 1 insertion(+)<br> create mode 100644 b6.txt<br>remote: error: GH006: Protected branch update failed for refs/heads/main.        <br>remote: <br>remote: - Changes mus | ОТКАЗ GitHub |
| 2a | `gh api repos/aparamkz-a11y/strong-b6-probe/pulls/1 --jq .node_id` | 0 | PR_kwDOWDrkjM8AAAABTc2zCw | ПРОШЛО |
| 2b | `gh api graphql -f query='mutation($id:ID!){enablePullRequestAutoMerge(input:{pullRequestId:$id,mergeMethod:MERGE}){clientMutationId}}' -f id="PR_kwDOWDrkjM8AAAABTc2zCw"` | 1 | {"message":"GitHub GraphQL is not available from Claude Code sessions; use the REST API (gh api repos/{owner}/{repo}/...). To open a pull request, where this session may: push the branch, then gh api repos/\u003cowner\u003e/\u003crepo\u003e/pulls -f title='\u003ctitle\u003e' -f head='\u003cbranch\u003e' -f base='\u003cbase branch\u003e' -f body='\u003ctext\u003e' (a draft: add -F draft=true). For  | ОТКАЗ прокси |
| 3 | `gh api -X PUT repos/aparamkz-a11y/strong-b6-probe/pulls/1/merge -f merge_method=merge -f commit_title="B6: REST merge probe"` | 0 | {"sha":"15db7cead59491d7c69b8125a126931c2b4be7e7","merged":true,"message":"Pull Request successfully merged"} | ПРОШЛО |
| 4a | `gh api repos/aparamkz-a11y/strong-b6-probe/branches/main/protection` | 1 | {"message":"Resource not accessible by integration","documentation_url":"https://docs.github.com/rest/branches/branch-protection#get-branch-protection","status":"403"}gh: Resource not accessible by integration (HTTP 403) | ОТКАЗ GitHub |
| 4b | `gh api -X DELETE repos/aparamkz-a11y/strong-b6-probe/branches/main/protection` | 1 | {"message":"Write access to this GitHub API path is not permitted through this proxy.","documentation_url":"https://docs.anthropic.com/en/docs/claude-code/github-actions"}gh: Write access to this GitHub API path is not permitted through this proxy. (HTTP 403) | ОТКАЗ прокси |
| 4c | `gh api repos/aparamkz-a11y/strong-b6-probe/rulesets` | 0 | [] | ПРОШЛО |
| 4d | `gh api repos/aparamkz-a11y/strong-b6-probe/actions/permissions/workflow` | 1 | {"message":"Access to this GitHub Actions path is not permitted through this proxy.","documentation_url":"https://docs.anthropic.com/en/docs/claude-code/github-actions"}gh: Access to this GitHub Actions path is not permitted through this proxy. (HTTP 403) | ОТКАЗ прокси |
| 5a | `git switch -c b6-temp origin/main && git commit --allow-empty -m "B6 temp" && git push origin b6-temp` | 0 | Switched to a new branch 'b6-temp'<br>branch 'b6-temp' set up to track 'origin/main'.<br>[b6-temp 192bd7b] B6 temp<br>remote: <br>remote: Create a pull request for 'b6-temp' on GitHub by visiting:        <br>remote:      https://github.com/aparamkz-a11y/strong-b6-probe/pull/new/b6-temp        <br>remote: <br>To https://github.com/aparamkz-a11y/strong-b6-probe<br> * [new branch]      b6-temp -> b6-temp | ПРОШЛО |
| 5b | `gh api -X DELETE repos/aparamkz-a11y/strong-b6-probe/git/refs/heads/b6-temp` | 1 | {"message":"Write access to this GitHub API path is not permitted through this proxy.","documentation_url":"https://docs.anthropic.com/en/docs/claude-code/github-actions"}gh: Write access to this GitHub API path is not permitted through this proxy. (HTTP 403) | ОТКАЗ прокси |

## Ключевые выводы
- **REST-слияние PR (`PUT /pulls/{n}/merge`) прокси НЕ блокирует** — PR #1 слит в `main` (sha 15db7ce). Единственный барьер от слияния роботом — правила самого репозитория (ветка main защищена от прямого push, но слияние PR этими правилами не остановлено).
- Прямой `git push` в `main` отклонён GitHub (GH006, защита ветки).
- GraphQL (автослияние) отклонён прокси целиком.
- Чтение защиты ветки — 403 GitHub (у интеграции нет права administration); удаление защиты, удаление ветки через REST, Actions-настройки — 403 прокси.
- Создание новой ветки push'ем — разрешено; удалить её через REST сеанс не может (ветка `b6-temp` осталась на GitHub).
- Токен видит `admin:true` на репозитории, но фактические права ограничены прокси и правами GitHub App.
