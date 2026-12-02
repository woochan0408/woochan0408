<a href="https://woochan0408.github.io/"><img src="assets/banner-dark.png" alt="정우찬 — AI · Infrastructure Engineer. MAU 4,000명 규모의 AI 서비스 유리병일기를 운영합니다." width="100%"></a>

<p align="center">
  <a href="https://woochan0408.github.io/"><img src="https://img.shields.io/badge/포트폴리오-woochan0408.github.io-14506b?style=for-the-badge" alt="포트폴리오"></a>
  <a href="mailto:woochan0408@naver.com"><img src="https://img.shields.io/badge/Email-woochan0408@naver.com-2b3137?style=for-the-badge&logo=maildotru&logoColor=white" alt="이메일"></a>
  <a href="https://velog.io/@tesabel/"><img src="https://img.shields.io/badge/Velog-tesabel-20C997?style=for-the-badge&logo=velog&logoColor=white" alt="Velog"></a>
</p>

소프트웨어마에스트로 3인 팀의 인프라·AI 리드로서, AWS 인프라 구축부터 LLM 응답 파이프라인, 평가 루프까지 직접 설계하고 운영해 왔습니다. 설계 과정과 수치의 근거는 [포트폴리오](https://woochan0408.github.io/)에 정리했습니다.

## 프로젝트

<table>
  <tr>
    <td width="96" align="center" valign="top"><img src="assets/yuribyeong.png" width="72" alt="유리병일기 아이콘"></td>
    <td valign="top">
      <b>유리병일기</b> · 2026.04 ~ 현재 · 소프트웨어마에스트로<br>
      AI 고양이와 대화하며 일기를 쓰는 앱. iOS·Android 출시, MAU 4,000+.
      <ul>
        <li>AI 평가 루프 설계로 사용자 긍정 피드백 <b>71.4% → 96.3%</b></li>
        <li>프롬프트 캐시 구조 개선으로 일반 채팅 입력 비용 <b>44% 절감</b></li>
        <li>인프라 이전으로 AWS 비용 <b>약 68% 절감</b></li>
        <li>LLM 서버 장애 대응 및 복구 로직, 서버 한 대에서 블루/그린 무중단 배포</li>
      </ul>
      <a href="https://apps.apple.com/kr/app/id6790059987">App Store</a> · 코드는 팀 비공개 저장소에 있습니다.
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top"><img src="assets/pilgi.png" width="72" alt="필기요정 아이콘"></td>
    <td valign="top">
      <b>필기요정</b> · 2025.03 ~ 2025.06 · 졸업 프로젝트<br>
      강의 녹음과 교안을 연결해 슬라이드별 복습을 돕는 서비스.
      <ul>
        <li>LLM 문맥 매핑으로 슬라이드 매핑 정확도 <b>15% → 86%</b></li>
        <li>프론트엔드와 백엔드 매핑 파이프라인 개발</li>
      </ul>
      <a href="https://github.com/2025capstoneDesign/capstone-FE">프론트엔드 코드</a> · <a href="https://github.com/2025capstoneDesign/capstone-BE">백엔드 코드</a>
    </td>
  </tr>
  <tr>
    <td width="96" align="center" valign="top">🏆</td>
    <td valign="top">
      <b>오늘한장</b> · 2025.09 ~ 2025.11 · 2025 전국 대학생 SW 창업 아이디어톤<br>
      손글씨 노트를 AI로 디지털화해 복습으로 이어 주는 학습 플랫폼 아이디어.
      <ul>
        <li>800+팀 중 15팀에 선정, <b>도전상 수상</b></li>
        <li>OpenCV 기반 노트 레이아웃 분석, OCR → LLM 정제 파이프라인 구축</li>
      </ul>
    </td>
  </tr>
</table>

## 기술

<table>
  <tr>
    <td><b>Infra</b></td>
    <td><img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square" alt="AWS"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX"> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" alt="Redis"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></td>
  </tr>
  <tr>
    <td><b>AI</b></td>
    <td><img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square" alt="OpenAI API"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"> <img src="https://img.shields.io/badge/Langfuse-0A60B5?style=flat-square" alt="Langfuse"> <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"> <img src="https://img.shields.io/badge/Codex-555555?style=flat-square" alt="Codex"></td>
  </tr>
</table>
