# SYNDICREW 개발사 홈페이지

빌드와 패키지 설치가 필요 없는 정적 홈페이지입니다. 한국어와 영어로 회사 정보, 고객지원, 개인정보처리방침, 이용약관 및 개인정보 삭제 요청을 제공합니다.

## 미리보기

`index.html`을 브라우저로 열면 됩니다. 또는 이 폴더에서 아래 명령을 실행한 뒤 `http://localhost:8000`을 여세요.

```powershell
python -m http.server 8000
```

## GitHub Pages에 게시

1. 새 GitHub 저장소를 만듭니다.
2. **이 `syndicrew-site` 폴더 안의 파일만** 저장소 루트에 올립니다. `index.html`, `assets`, `en`, `.nojekyll`이 저장소 루트에 있어야 합니다.
3. 저장소의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택합니다.
4. 업로드한 브랜치(일반적으로 `main`)와 **/(root)**를 선택하고 저장합니다.
5. Pages에 표시되는 HTTPS 주소를 열어 공개 접근을 확인합니다. 필요하면 **Enforce HTTPS**를 활성화합니다.

부모 폴더에는 사업자등록증과 신분증 등 원본 자료가 있으므로 부모 폴더 전체를 업로드하지 마세요. 사이트에는 상호, 대표자, 사업자등록번호, 사업장 주소와 문의 이메일만 반영했습니다. 원본 문서, 생년월일, 주민등록번호 및 증명서 발급번호는 포함하지 않았습니다.

상대경로를 사용하므로 `https://계정.github.io/저장소/`와 독립 도메인에서 모두 사용할 수 있습니다. 사용자/조직의 대표 사이트로 사용하려면 `계정.github.io` 형식의 저장소를 사용하세요. 실제 저장소와 도메인은 지정되지 않아 canonical URL 및 사이트맵의 도메인을 임의로 넣지 않았습니다.

## 스토어에 입력할 주소

아래 경로를 게시된 기본 주소 뒤에 붙여 사용합니다. 예를 들어 기본 주소가 `https://계정.github.io/저장소/`라면 개인정보처리방침은 `https://계정.github.io/저장소/privacy.html`입니다.

| 용도 | 한국어 | 영어 |
| --- | --- | --- |
| 개발사 홈페이지 | `index.html` 또는 기본 주소 | `en/index.html` |
| 고객지원 URL | `support.html` | `en/support.html` |
| 개인정보처리방침 URL | `privacy.html` | `en/privacy.html` |
| 홈페이지 이용약관 URL | `terms.html` | `en/terms.html` |
| 개인정보 및 계정 삭제 요청 안내 | `delete-data.html` | `en/delete-data.html` |
| 고객지원 이메일 | `raindance2127@gmail.com` | 동일 |

삭제 요청 페이지는 이메일을 작성하는 방식입니다. 이메일 버튼만 누르면 접수되는 것이 아니며, 이용자가 실제로 발송한 메일을 운영자가 확인하고 처리해야 합니다. 로그인이나 앱 재설치 없이 삭제 요청 안내에 접근할 수 있습니다.

## 정책의 적용 범위

현재 개인정보처리방침은 **이 홈페이지와 이메일 문의**를 기준으로 작성했습니다. 광고·분석 도구, 게임 서버, 로그인 등 개별 게임의 실제 동작은 제공되지 않았으므로 게임에서 정보를 수집하지 않는다고 단정하지 않았습니다. 등록에 사용할 개발사 홈페이지는 준비되어 있지만, 개별 앱 심사 통과를 보장하는 문서는 아닙니다.

- Google Play 앱의 개인정보처리방침으로 제출하려면 실제 게임·SDK의 수집 항목, 목적, 공유 대상, 보유·삭제 방식까지 반영하고 Data safety 응답 및 게임 내 안내와 일치시켜야 합니다.
- 게임에서 계정을 생성할 수 있다면 웹 안내와 별도로 게임 내 계정 삭제 요청 경로도 구현해야 합니다. 현재 페이지 자체가 서버 계정을 자동 삭제하지는 않습니다.
- 이용약관은 홈페이지용입니다. 제품에 추가 EULA가 필요하다면 실제 제품 조건에 맞게 별도로 작성하세요.
- 문의 해결 후 **90일 이내 삭제**, 대표자 **김우진**의 개인정보 문의 담당, 접근 관리 등의 운영 기준을 정책에 명시했습니다. 운영 시 이 기준을 이행하고 변경 시 양쪽 언어 문서를 함께 수정하세요.
- 고객지원에 Gmail을 사용하는 점을 반영했습니다. 호스팅 업체를 결정하거나 변경할 때에는 호스팅·위탁·국외 처리에 관한 실제 적용 내용도 확인해 반영하세요.
- 시행일은 **2026-12-09**입니다. 실제 공개일이 다르면 양쪽 언어의 개인정보처리방침과 이용약관 시행일을 수정하세요.

## 수정할 파일

- `index.html`, `en/index.html`: 회사 소개와 사업자 정보
- `privacy.html`, `en/privacy.html`: 개인정보처리방침
- `terms.html`, `en/terms.html`: 홈페이지 이용약관
- `support.html`, `en/support.html`: 고객지원
- `delete-data.html`, `en/delete-data.html`: 삭제 요청 방법
- `assets/style.css`: 공통 디자인과 모바일 레이아웃
- `assets/*.svg`, `assets/*.ico`: 제공받은 로고와 파비콘

JavaScript, 외부 웹폰트, CDN, 방문자 추적 스크립트 및 폼 서비스는 사용하지 않습니다. 언어 전환은 같은 내용의 다른 언어 HTML로 이동합니다.

## 확인한 공식 자료

2026-12-09 확인. 플랫폼별 요건은 서로 다르므로 모든 페이지가 모든 스토어에서 일률적으로 필수라는 의미는 아닙니다.

- [Google Play 사용자 데이터 정책](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en): 공개 HTML 개인정보처리방침, 처리 내용 공개 및 연락처.
- [Google Play 계정 삭제 요건](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en): 해당 앱의 게임 내·외 삭제 요청 경로.
- [Steamworks Review Process](https://partner.steamgames.com/doc/store/review_process): 사용자가 게임 문제를 문의할 수 있는 지원 정보.
- [Epic Games Store — Configure Store Settings](https://dev.epicgames.com/docs/epic-games-store/store-presence/store-config): 고객지원 URL 또는 이메일, 법적 고지와 추가 약관의 적용 조건.
- [개인정보 보호법 제30조](https://www.law.go.kr/lsLinkCommonInfo.do?lsJoLnkSeq=1006185717): 개인정보처리방침 수립 및 공개.
- [GitHub Pages 사이트 만들기](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## 검증 범위

모든 HTML의 내부 링크, 앵커, 로고 파일 참조, 한글 인코딩과 필수 연락처를 점검하고 로컬 HTTP 응답을 확인했습니다. 미디어 쿼리로 모바일 레이아웃을 구성했습니다. 작업 환경의 브라우저 연결 오류로 실제 데스크톱·모바일 화면의 시각 검증은 완료하지 못했습니다.
