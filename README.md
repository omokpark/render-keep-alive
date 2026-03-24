# render-keep-alive

Render 무료 플랜 콜드 스타트 방지를 위한 10분 주기 핑 워크플로우.

## 대상 서비스

https://aladin-used-book-finder.onrender.com

## 동작 방식

GitHub Actions 스케줄(`*/10 * * * *`)로 10분마다 서비스에 HTTP GET 요청을 보냅니다.
