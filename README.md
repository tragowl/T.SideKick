# T.SideKick · 선생님 곁의 수업·평가 도구 모음

시험지와 PPT·학습지에 들어갈 **그래프·회로도·과학 그림·입체도형·수식**을 교과서 품질로 만들어 바로 붙여 넣고, 회로는 바로 실험해 보는 교사용 웹 도구 모음입니다.
설치·가입 없이 브라우저(크롬·엣지)에서 바로 쓰며, 만든 그림은 한글·워드·PPT에 그대로 붙여 넣을 수 있습니다.

**바로 쓰기 → https://tragowl.github.io/T.SideKick/**

> 🔒 **100% 로컬 작동 · 서버 전송 없음** — 모든 계산·그리기·수식 조판은 사용자의 브라우저 안에서만 처리됩니다.
> 자료를 받는 서버가 없고, 로그인·쿠키·방문 분석기·외부 CDN도 쓰지 않습니다 (라이브러리와 글꼴까지 사이트에 포함).

- 만든 이: **현석T** · 연락처 **sis_re@naver.com**
- 라이선스: **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ko)** (저작자표시-비영리)

## 들어 있는 도구

| 도구 | 쓰임 | 주소 |
|---|---|---|
| 출제용 그래프 그리기 | 수학·과학·사회 시험 문제용 흑백 그래프 | [apps/graph](https://tragowl.github.io/T.SideKick/apps/graph/) |
| 출제용 회로도 그리기 | 교과서·문제지 스타일 회로도 | [apps/circuit](https://tragowl.github.io/T.SideKick/apps/circuit/) |
| 회로도 시뮬레이터 | 그린 회로에 전류를 흘려 보는 수업용 회로 실험 | [apps/circuit-sim](https://tragowl.github.io/T.SideKick/apps/circuit-sim/) |
| 출제용 과학 그림 그리기 | 수능 문제지 양식의 물리(역학·광학·전자기)·화학·생명과학 그림 | [apps/science](https://tragowl.github.io/T.SideKick/apps/science/) |
| 출제용 입체도형 그리기 | 숨은선이 저절로 점선이 되는 공간도형 그림 | [apps/solid](https://tragowl.github.io/T.SideKick/apps/solid/) |
| 수식 편집기 | 보면서 만드는 수식, PPT·한글·워드에 바로 붙여넣기 | [apps/equation](https://tragowl.github.io/T.SideKick/apps/equation/) |

## 🔒 완전 로컬 작동 (서버 전송 없음)

| 항목 | 내용 |
|---|---|
| 처리 위치 | 페이지를 열면 프로그램 전체가 브라우저로 내려오고, 이후 모든 처리는 사용자의 컴퓨터에서 실행 |
| 업로드 | 없음 — 만든 그림과 수식은 서버로 올라가지 않음 |
| 저장 | 작업 파일은 내 PC로 내려받기, 자동 저장본은 이 브라우저의 저장소(localStorage)에만 |
| 외부 요청 | 없음 — 로그인, 쿠키, 방문 분석, 광고 스크립트, 외부 CDN 없음 |
| 오프라인 | 한 번 연 도구는 인터넷이 끊겨도 작동 |

**직접 확인하는 방법:** 도구를 연 뒤 F12(개발자 도구) → *네트워크* 탭을 열어 둔 채 작업해 보세요. 그리기·복사·저장 중에는 전송되는 요청이 없습니다.

## 포함된 외부 구성 요소

| 구성 요소 | 위치 | 라이선스 |
|---|---|---|
| [MathJax](https://www.mathjax.org) 4.1.3 + 수식 글꼴 | `apps/equation/vendor/mathjax*` | Apache-2.0 |
| [MathLive](https://cortexjs.io/mathlive/) 0.111.4 | `apps/equation/vendor/mathlive` | MIT |
| [Pretendard](https://github.com/orioncactus/pretendard) | `assets/fonts` | SIL OFL 1.1 |

이 저장소에는 배포용으로 압축한 파일이 들어 있습니다.

---

© 2026 현석T · T.SideKick · CC BY-NC 4.0 · sis_re@naver.com
