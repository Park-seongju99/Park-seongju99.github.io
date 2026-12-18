# 박성주 · 인프라 보안 포트폴리오

인프라 보안 학습 방향, Blue Team Quest의 구축 계획과 검증 과정을 소개하는 GitHub Pages 사이트입니다.

## 파일 구조와 동작

| 파일 | 역할 |
| --- | --- |
| `index.html` | 소개, 관심 기술, 프로젝트 계획, 학습 기록 안내를 담는 첫 화면 |
| `styles.css` | 색상·글꼴·배치와 휴대폰 화면에 맞춘 반응형 스타일 |
| `.nojekyll` | HTML과 CSS 파일을 그대로 게시하도록 Jekyll 처리를 생략하는 표시 파일 |

별도의 패키지 설치나 빌드가 필요 없는 HTML/CSS 페이지입니다. JavaScript, 외부 글꼴, 분석 스크립트를 사용하지 않습니다. 메뉴는 HTML 앵커로 각 구역에 이동하고, 단계별 계획은 `<details>`와 `<summary>`로 펼칩니다.

## 로컬에서 보기

`index.html`을 브라우저로 열면 됩니다. Python을 사용할 수 있다면 저장소 폴더에서 다음과 같이 로컬 서버를 실행해도 됩니다.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

실행 후 `http://127.0.0.1:8000`에 접속합니다. 종료는 `Ctrl+C`입니다.

## GitHub Pages 게시

저장소의 **Settings → Pages → Build and deployment**에서 다음을 설정합니다.

- Source: **Deploy from a branch**
- Branch: **main**
- Folder: **/(root)**

Save 후 GitHub Pages 배포가 성공하면 <https://park-seongju99.github.io/>에서 확인할 수 있습니다. 저장소에 파일이 있다는 것과 배포가 성공했다는 것은 별개입니다.

공식 안내: <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>

## 수정하기

- 소개 문구: `index.html`의 `id="about"` 구역
- 프로젝트 계획·상태: `id="quest"` 구역
- 문제 해결 사례: `id="journal"` 구역
- 대표 색상: `styles.css`의 `:root` 변수
- 작은 화면 배치: `styles.css` 하단의 `@media` 구역

프로젝트의 계획과 검증한 결과를 구분해 작성합니다. 현재 1주 차 실습 랩·포트폴리오 준비는 완료, 2–4주 차 공격 대상 웹앱 개발은 진행 중으로 표시합니다. 수집·탐지·자동 대응은 이후 구축 계획이며, 검증하지 않은 탐지 성능이나 구현 결과를 주장하지 않습니다.

## 실습·공개 범위

이 저장소에는 소개용 정적 웹페이지만 게시합니다. 취약 웹앱과 공격 실습은 개인 PC의 VirtualBox 기반 격리 랩에서 실행합니다. 비밀번호, API 키, 실제 내부 IP, 원본 로그, 개인 PC의 가상머신 파일은 업로드하지 않습니다.
