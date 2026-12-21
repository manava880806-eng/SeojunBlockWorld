서준이의 블록 월드 Android 앱 프로젝트

이 앱은 https://seojun.pythonanywhere.com 을 Android WebView로 여는 연결형 앱입니다.
기존 홈페이지의 로그인, 일기장, 사진 갤러리, 음악 기능을 그대로 사용합니다.
홈페이지 파일 업로드를 위한 파일 선택 기능과 뒤로 가기 기능도 포함했습니다.

APK 자동 만들기 (Android Studio 설치 없이 가능)
1. GitHub 계정으로 로그인하고 새 저장소(repository)를 만듭니다.
2. 이 압축을 풀어 나온 SeojunBlockWorld 폴더 안의 파일 전체를 저장소에 올립니다.
3. 저장소의 Actions 탭에서 'Build Android APK' 작업을 선택합니다.
4. 'Run workflow'를 누르고 작업이 완료될 때까지 기다립니다.
5. 완료된 작업 화면 아래 Artifacts에서 'Seojun-Block-World-APK'를 다운로드합니다.
6. 압축을 풀면 app-debug.apk가 있습니다. 안드로이드 휴대폰으로 옮겨 설치합니다.

참고
- 이 프로젝트에는 APK 자동 빌드용 GitHub Actions 설정이 포함되어 있습니다.
- 이 실행 환경에는 Android SDK/Gradle 빌드 환경이 없어 여기서 APK 자체를 직접 컴파일하지는 못했습니다.
- APK 실행에는 인터넷 연결과 홈페이지 서버가 필요합니다.
- 홈페이지 주소가 바뀌면 app/src/main/java/com/seojun/blockworld/MainActivity.kt의 siteUrl도 변경해야 합니다.
