<img src="./header.svg" width="100%" alt="tteddy03 · Computer Vision, Backend & Product Design">

## 강태혁 · 한양대학교 ERICA ICT융합학부

카메라로 읽은 보행 신호를 음성으로 안내하는 **[BURI](https://github.com/kyobak/teamproject_aix_team09)** 팀에서 영상 전송 서버를 만들고 검출기 성능을 비교했습니다. 항공 교신 검색 API와 구독 해지 실험용 UI도 설계했습니다.

### BURI · 시각장애인을 위한 보행 신호 안내

**2026 AI+X공학융합프로젝트 아이디어톤 최우수상** · 팀 굳건

[시연 영상](https://www.youtube.com/shorts/zjC3qNp5YoY)　·　[내 기여 보기 · 병합된 PR 8건](https://github.com/kyobak/teamproject_aix_team09/pulls?q=is%3Apr+is%3Amerged+author%3Atteddy03)　·　[한양대 수상 기사](https://www.newshyu.com/news/articleView.html?idxno=1027342)

**카메라 영상이 끊기면 마지막 초록불이 그대로 남을까?**

휴대폰이 보낸 영상을 노트북에서 판정하는 [HTTPS 서버](https://github.com/kyobak/teamproject_aix_team09/pull/47)를 구현했습니다. 새 프레임이 일정 시간 들어오지 않으면 이전 판정을 만료하도록 했습니다. 안드로이드 폰에서 전송을 멈춘 뒤 서버가 `UNKNOWN`을 반환하는 것까지 확인했습니다.

- **실기기 테스트** · 같은 Wi-Fi에서 JPEG 30장을 전송했을 때 규칙 기반 검출기의 요청·응답 왕복 시간 중앙값은 **105.2ms**였습니다.
- **[내가 비교한 두 검출기](https://github.com/kyobak/teamproject_aix_team09/pull/51)** · 영상 12개에서 신호 위치와 색을 모두 맞힌 프레임 비율은 규칙 기반 방식이 **83.0%**, 사전 학습된 YOLO11n이 <strong>16.8%</strong>였습니다.
- **[팀의 최종 시연 모델](https://github.com/kyobak/teamproject_aix_team09/blob/main/docs/eval.md)** · 같은 영상에서 D2는 **90.8%**(4,852/5,344프레임)를 맞혔습니다. 이 수치는 영상 속 신호 판정에 한정됩니다.

<details>
<summary><strong>검출 오류 분석과 데이터 준비, 발표 영상 작업 보기</strong></summary>

- **오류 분석** · [YOLO11n을 연결](https://github.com/kyobak/teamproject_aix_team09/pull/41)한 뒤 신호등을 찾지 못한 경우와 위치나 색을 틀린 경우를 구분했습니다. 미검출은 2,107프레임(39.4%)이었습니다.
- **데이터 준비** · CVAT에서 이미지 393장을 검토하고, 392장에 보행 신호등과 점자블록 등 6종의 객체 박스 1,129개를 표시해 YOLO 형식으로 제출했습니다.
- **영상 처리** · [카메라·파일 입력](https://github.com/kyobak/teamproject_aix_team09/pull/22)과 [프레임 추출](https://github.com/kyobak/teamproject_aix_team09/pull/27)을 구현하고 팀원과 [얼굴 블러 처리](https://github.com/kyobak/teamproject_aix_team09/pull/33)를 [YuNet 기반으로 개선](https://github.com/kyobak/teamproject_aix_team09/pull/39)했습니다.
- **발표 오프닝** · Higgsfield로 생성한 장면을 CapCut에서 편집하고, 보행 자세가 부자연스러운 장면을 제외한 이유를 [제작 기록](https://github.com/kyobak/teamproject_aix_team09/pull/56)에 남겼습니다.

</details>

### 백엔드와 제품 설계

**SWAT ATC Archive**　·　`Python` `FastAPI` `SQLite` `pytest`

항공 교신을 호출부호로 검색하는 API를 구현했습니다. 자정을 넘긴 교신도 정확한 날짜로 찾을 수 있도록 녹음 시작 시각과 개별 교신 시각을 구분했습니다. 가상 데이터와 임시 DB로 로컬 테스트 21건을 통과했습니다.

**StreamOn**　·　`Figma` `HTML`

구독 해지 메뉴를 찾는 단계부터 실험하도록 제안하고 실험용 UI를 제작했습니다. 팀이 20명을 대상으로 진행한 실험을 바탕으로 사유 입력과 유지 대안을 선택 사항으로 바꿔 필수 화면을 4개에서 2개로 줄인 프로토타입을 만들었습니다.

**에버라잇**　·　`Blender` `Looking Glass GO`

반려동물 입체 액자 브랜드를 공동 창업했습니다. 3D 모델을 66개 시점에서 렌더링해 한 장의 Quilt 이미지로 배열하고, 촬영 조명을 가상 광원과 같은 방향으로 맞춰 입체감을 영상에 담았습니다.
