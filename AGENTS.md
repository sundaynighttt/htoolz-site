# H_TOOLZ site 작업 지침

먼저 `README.md`를 읽는다.

## 함정

- 공개 저장소이고 GitHub Pages로 게시된다. 빌드나 검사 단계가 없어서 `main`에 올라간 파일이 그대로 공개 사이트가 된다. 올리기 전에 브라우저로 파일을 직접 열어 확인한다.
- `app/`은 Flutter 웹 빌드 결과물이다. 직접 고치지 않는다. 원본은 `titans-morning-app` 저장소이고, 그쪽 README의 "고친 뒤 세 곳에 내보내는 순서" 가운데 웹 부분대로 다시 만든다.
- `app/index.html`의 `<base href="/htoolz-site/app/">`는 게시 주소에 맞춘 값이다. 다시 만들 때 `flutter build web --base-href /htoolz-site/app/`로 같은 경로를 유지한다.
- `index.html`, `privacy.html`, `support.html`은 App Store용 공개 페이지다. 파일 이름(주소)을 바꾸지 않는다.
- `privacy.html`은 앱이 실제로 저장하는 내용과 맞아야 한다. 앱의 저장 내용이 바뀌면 이 글과 맨 위의 Updated(고침) 날짜를 같이 고친다.
- 세 페이지는 영어와 한국어를 함께 적는다. 한쪽만 고치지 않는다.
