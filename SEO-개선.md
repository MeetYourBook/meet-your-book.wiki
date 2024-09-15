- 현재 구글에 meet yout book을 검색하면 우리 사이트가 노출되지 않는다.
- 사용자 유입을 위해 SEO 개선을 해보려한다.

## 
- 운영하는 서비스가 여러 가지 키워드로 검색이 잘 되거나 최대한 상위 랭크에 노출되면 방문자와 트래픽이 더욱 늘늘어난다. 
- 키워드 검색으로 인한 결과나 랭킹을 결정하는 것은 “크롤봇”이기 때문에 크롤봇의 알고리즘에 의해 검색이 잘되도록 설정해주는 것이 검색엔진 최적화라고한다.

## Google Search Console 등록
- [구글 서치 콘솔](https://search.google.com/search-console/about)은 검색이 얼마나 잘 되고 있는지 실적과 트래픽을 확인해 볼 수 있고, 사이트 맵 제출과 같이 SEO를 개선하기 위한 기능을 제공하고 있다.
- 이런 서비스를 이용하기 위해 [구글 서치 콘솔](https://search.google.com/search-console/about)에 접속해 현재 우리 도메인을 등록하자.

<img width="752" alt="스크린샷 2024-09-15 오후 5 02 40" src="https://github.com/user-attachments/assets/dcc9d0a8-374b-49ae-a479-5b2f82ed98bc">
<img width="752" alt="스크린샷 2024-09-15 오후 5 08 59" src="https://github.com/user-attachments/assets/63372167-0fd9-4a9f-964a-cae2281b2db2">

- 소유권은 HTML 파일 업로드, HTML 태그 삽입, Google 애널리틱스, Google 태그 관리자
, 도메인 이름 공급업체 항목에서 확인을 할 수 있는데, 가장 간단한 방법인 HTML 태그 삽입을 통해 소유권을 확인하도록 했다. (가장 안정적이고 권장되는 확인 방법이라고 한다.)

- 해당 태그를 복사해 index.html 파일에 `<head>` 태그 안 아무곳에서 넣어준다.
- 빌드 후 배포 하고 확인을 눌러 인증 완료를 한다.
- 처음 https://www.meetyourbook.site 로 url을 등록하려 했는데 url을 찾을 없다는 에러가 났었다. 외국 봇의 접속을 막고자 클로우드프론트 지리적 제한 설정에서 외국을 막아 놨었는데 이때문에 url을 찾을 수 없다는 에러가 난것이였다, 나와 같은 에러가 발생한다면 외국 접속을 막고 있는 요소가 있는지 확인해보자.

## sitemap 작성
- 사이트맵은 사이트에 있는 페이지, 동영상 및 기타 파일과 그 관계에 관한 정보를 제공하는 파일이다.
- 크롤봇에게 페이지 구성 및 기타 파일의 관계를 알려줌으로써 일반적인 크롤링 과정에서 발견하지 않는 웹사이트를 모드 크롤링할 수 있게 도와주는 것이다,
- 사이트맵을 자동으로 생성하는 다양한 도구가 있는데, 나는 [이 사이트](https://www.xml-sitemaps.com/)를 이용해 작성했다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset
      xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.sitemaps.org/schemas/sitemap/0.9
            http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd">

<url>
  <loc>https://www.meetyourbook.site/</loc>
  <lastmod>2024-09-15T05:25:43+00:00</lastmod>
</url>

</urlset>
```
- 프로젝트 fe/public 폴더에 생성된 xml 파일을 추가한 후 구글 서치 콘솔 사이트맵에 추가한다.

<img width="1020" alt="seo4" src="https://github.com/user-attachments/assets/5ef8376e-23d8-4c35-95f2-08742630f4e7">

<img width="1020" alt="seo5" src="https://github.com/user-attachments/assets/55f033d5-07de-491d-b215-19546cc93c77">

- 사이트맵을 추가했는데, 가져올 수 없다는 에러가 났다.
- Google이 사이트맵을 처리하고 인덱싱하는 데 시간이 걸려 며칠 기다리면 인증이 된다고 하는데, 나는 기다리기 싫으니 직접 색인을 요청했다.

## robots.txt 작성
- robots.txt 파일은 크롤러가 사이트에서 엑세스 할 수 있는 URL을 검색엔진 크롤러에 알려준다.
- 검색엔진에 노출될 필요가 없는 페이지가 크롤링 대기열에 추가되어 무의미한 크롤링 요청이 발생하면 불필요하게 트래픽이 낭비된다.
- robots.txt 파일을 작성하면 크롤러가 불필요한 페이지를 크롤링하지 않도록 관리할 수 있어 조금 더 효율적으로 동작할 수 있게 한다.

```
User-agent: * // 모든 크롤러 봇 허용
Disallow: /404 // 404 페이지 크롤링 x
Allow: / // 루트 페이지 크롤링 허용

# Host
Host: https://www.meetyourbook.site/

# Sitemaps
Sitemap: https://www.meetyourbook.site/sitemap.xml
```

- public 폴더에 robots.txt 파일 생성, 빌드 후 배포

## 메타 데이터 추가
- 메타 데이터를 추가하여 검색엔진에 페이지 정보를 제공할 수 있다.
- 메타 데이터를 추가하면 다음과 같은 이점이 있다.
    - 크롤봇에게 키워드 저보를 제공하여 구글 검색 시 키워드 기반으로 노출이 될 수 있다.
    - 유저가 검색 페이지에서 검색했을 때 유저에게 관련 정보를 많이 전달해주어 좀 더 주목 할 수 있도록하고 클릭율을 높인다.
- og는 오픈 그래프 태그를 의미하는데 링크를 공유할 때 아래와 같이 미리보기로 어떤 내용을 노출할지 결정한다.
- MYB 프로젝트는 다음과 같이 노출되도록 작성하였다.

```html
<meta name="description" content="MeetYourBook은 전자책을 검색하고 소장 도서관을 찾을 수 있는 원스톱 도서 검색 서비스입니다." />
  <meta property="og:title" content="MeetYourBook" />
  <meta property="og:description" content="원하는 책을 찾고 있나요? 가까운 도서관에서 만나보세요 📚" />
  <meta property="og:url" content="https://www.meetyourbook.site" />
  <meta property="og:site_name" content="MeetYourBook" />
  <meta property="og:image" content="/images/logo.png" />
  <meta property="og:image:alt" content="MeetYourBook - 도서 검색 서비스" />
  <meta property="og:type" content="website" />
  <meta property="og:locale" content="ko" />
```
