# 그리다 네일앤뷰티 — 소개 웹사이트

성신여대입구역 6번 출구 도보 5분, 서울 성북구 아리랑로 40 3층 **그리다 네일앤뷰티**의 정적 소개 페이지입니다.
프레임워크 없이 `index.html` 한 장 + 이미지 6장 + `robots.txt` + `sitemap.xml` 로 구성되어 GitHub Pages에 그대로 올릴 수 있습니다.

## 구성

```
grida-site/
├─ index.html          # 소개 페이지 (CSS·JSON-LD 포함, 외부 의존성 없음)
├─ robots.txt          # 검색·AI 검색 크롤러 허용
├─ sitemap.xml         # 사이트맵 (+ 이미지 사이트맵)
├─ images/
│  ├─ shop-interior.jpg  # 매장 내부
│  ├─ lash-1.jpg ~ lash-5.jpg  # 속눈썹·눈썹 시술 사례
└─ README.md
```

## 배포 정보

GitHub Pages로 배포되어 있습니다.

- 저장소: https://github.com/seunghee0859-droid/grida-site
- 사이트 주소: https://seunghee0859-droid.github.io/grida-site/
- Source: `main` 브랜치 / 루트(`/`)

수정은 `main` 브랜치에 커밋·푸시하면 1~2분 안에 자동 반영됩니다.

```bash
cd grida-site
git add .
git commit -m "내용 수정"
git push
```

주소가 바뀌면 다음 파일의 `https://seunghee0859-droid.github.io/grida-site` 부분을 함께 바꿔 주세요.

- `index.html` — `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD 안의 `@id`·`url`·`image`
- `robots.txt` — 첫 줄 주석과 마지막 `Sitemap:` 줄
- `sitemap.xml` — `<loc>`, `<image:loc>`

## 검색·AI 검색 최적화

- `robots.txt` 에서 Googlebot·Bingbot·네이버 Yeti·다음 Daumoa, 그리고 OAI-SearchBot·ChatGPT-User·GPTBot·PerplexityBot·ClaudeBot·Google-Extended 를 모두 허용합니다.
- JSON-LD: `BeautySalon`(주소·전화·영업시간·가격 범위·시술 목록·편의시설·SNS 링크) + `FAQPage` + `WebSite`.
- FAQ는 화면에 보이는 `<details>` 목록과 같은 내용으로 JSON-LD `FAQPage` 에 들어 있습니다.
- 검색 결과에 노출되면 좋은 문장(주소·영업시간·대표 가격·주차)을 본문 첫 화면과 FAQ에 그대로 적어 두었습니다.

배포 후 [Google Search Console](https://search.google.com/search-console) 과 [네이버 서치어드바이저](https://searchadvisor.naver.com) 에 사이트를 등록하고 `sitemap.xml` 을 제출하면 색인에 도움이 됩니다.

## 내용 수정 안내

- 가격·영업시간은 매장(네이버 플레이스) 기준으로 적혀 있습니다. 바뀌면 `index.html` 의 해당 표와 JSON-LD `hasOfferCatalog`·`openingHoursSpecification` 을 함께 고쳐 주세요.
- 사진을 바꿀 때는 파일 이름을 같게 유지하면 HTML 수정 없이 교체됩니다.
