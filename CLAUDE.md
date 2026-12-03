# CLAUDE.md

## 외부 스킬 활용 원칙
사용자 요청: GitHub에서 검증되고 널리 쓰이는 스킬이 작업 품질을 높여 준다고 판단되면 적극적으로 활용할 것.

1. **먼저 판단**: 작업이 아래 목록의 분야(영상, 썸네일, 문서, 디자인 등)에 해당하면 맞는 스킬이 있는지 확인해요. 단순한 작업이면 스킬 없이 처리해요.
2. **내장 스킬 우선**: 세션에 이미 있는 스킬(pdf, docx, pptx, xlsx, dataviz, design-md, impeccable-lite 등)로 충분하면 그것을 써요.
3. **공식 출처 우선**: 도구를 만든 회사의 공식 저장소에서 가져온 스킬을 먼저 써요. 제3자 스킬은 별 수나 유지보수 상태를 확인한 뒤에 써요.
4. **설치 전에 검토**: SKILL.md와 포함된 스크립트를 읽어 보고, 외부로 데이터를 보내거나 의심스러운 동작이 있으면 설치하지 않아요.
5. **먼저 물어볼 것**: 유료 계정이나 API 키가 필요한 스킬, 사용자 데이터를 외부 서비스로 보내는 스킬은 사용자에게 먼저 확인받아요.
6. **필요할 때만 설치**: 작업에 필요한 스킬만 설치하고, 저장소에 커밋할지는 사용자에게 물어봐요.
7. **알려 주기**: 어떤 스킬을 썼는지 답변에 한 줄로 적어요.
8. **저장소 규칙 우선**: 이 파일의 다른 규칙(디자인 톤, 개인정보, 배포 순서 등)이 스킬의 기본 동작보다 우선해요.

## 검증된 스킬 목록 (2026-12 기준)
| 분야 | 스킬 | 출처 | 설치 | 비고 |
|---|---|---|---|---|
| 영상 편집(코드로 영상 제작) | Remotion 스킬 (`remotion-best-practices` 등) | 공식 `remotion-dev/skills` | `npx skills add remotion-dev/skills` (Remotion 프로젝트 안에서는 `npx remotion skills add`) | 무료. 렌더링에 Node와 Chromium 필요 |
| 모션그래픽(HTML로 영상 제작) | HyperFrames | 공식 `heygen-com/hyperframes` (Apache-2.0) | `npx hyperframes init <이름>` | Node 22 이상과 FFmpeg 필요 |
| 유튜브 썸네일 | `generate-youtube-thumbnail` | 제3자 `krusemediallc/arcads-claude-code` | `npx skills add krusemediallc/arcads-claude-code` | **유료 Arcads API 필요.** 보안 검토에서 Critical 경고, 추천인 링크 포함. 반드시 사용자 확인 후 코드 검토하고 사용 |
| 움직이는 PPT(웹 페이지를 PPT 안에) | PPHTML-BD (`ppt-html`) | 제3자 `Krocean/PPHTML-BD` (MIT, 코드 검토함) | Claude Code: `/plugin install ppt-html --marketplace Krocean/PPHTML-BD`. 클라우드: 저장소를 받아 `python3 scripts/portable_pptm.py` | 결과가 매크로 포함 `.pptm`이라 학교 PC에서 막힐 수 있음(웹 버전 함께 제공). 처음 쓸 때 Star 요청이 나옴. 클라우드에서는 미리보기를 Playwright로 만들어 `--preview`와 `--no-check`로 빌드 |
| 문서·디자인 전반 | docx, pptx, xlsx, pdf, frontend-design 등 | 공식 `anthropics/skills` | 대부분 내장 스킬로 이미 있음 | 내장에 없는 것만 추가 |

새로 알게 된 유용한 스킬은 이 표에 추가해요(출처, 설치 방법, 주의점 포함).
