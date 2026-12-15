---
title: 'Claude Code 토큰 사용량을 줄이는 가장 쉬운 방법, `/checkup`'
date: 2026-07-15 00:00:00 +0900
categories: [AI]
tags: [Claude Code, Context Window, 클로드코드]
---

최근 Claude Code를 사용하면서 `/context`를 확인해보니 생각보다 System Tools가 많은 토큰을 사용하고 있는 것을 확인했다.

Claude Code는 사용자의 요청에 맞는 Tool을 선택하기 위해 MCP, Skills, Plugins 등의 정보를 Context에 포함한다. 프로젝트에 다양한 MCP와 Plugins를 연결해 사용할수록 Claude가 고려해야 하는 Tool도 많아질 수 있다.

물론 필요한 Tool이라면 그대로 유지하는 것이 맞지만, 더 이상 사용하지 않는 Tool까지 활성화해둘 필요는 없다.

## 가장 쉬운 방법은 `/checkup`

Claude Code에는 현재 환경을 진단해주는 `/checkup` 명령을 사용하는 것이다. `/checkup`을 실행하면 다음과 같은 항목들을 점검해준다.

- 사용하지 않는 MCP
- 사용하지 않는 Plugins
- 사용하지 않는 Skills
- 설정(Configuration) 관련 문제

결과를 확인한 뒤 더 이상 사용하지 않는 MCP, Plugins, Skills를 정리하면 불필요한 Context 사용을 줄이는 데 도움이 될 수 있다.

## Tool을 직접 비활성화하는 것은 신중하게

Tool 자체를 직접 비활성화하는 방법도 있지만, 필요한 Tool까지 제거하면 오히려 Claude의 작업 성공률이나 응답 품질이 떨어질 수 있다.

특별한 이유가 없다면 Tool을 직접 제어하기보다는 `/checkup`을 통해 사용하지 않는 MCP, Plugins, Skills를 정리하는 것이 가장 쉽고 안전한 방법이라고 생각한다.

토큰 사용량을 획기적으로 줄여주는 기능은 아니지만, Claude Code 환경을 깔끔하게 유지하고 불필요한 설정을 정리하는 좋은 습관이 될 수 있다.

## 참고 자료

- <https://code.claude.com/docs/en/commands>
- <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/manage-tool-context>
- <https://www.reddit.com/r/ClaudeAI/comments/1qdfb77/isnt_tool_definitions_taking_too_much_tokens_for/>
- <https://www.jdhodges.com/blog/claude-code-context-slash-command-token-usage/>

[Medium 원문](https://lhr0419.medium.com/p/cbd071193f0e)
