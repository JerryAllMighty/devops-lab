# 의도
컨테이너 여러 개가 볼륨을 나눠 쓰는 구조를 다루게 됐는데, 권한이 어디서 꼬이는지 설명하지 못했다. 
그래서 api(쓰기)·worker(읽기)가 업로드 폴더를 공유하는 축소판을 compose로 만들고, uid가 다를 때 무슨 일이 생기는지 직접 확인한다.
이 compose는 다음 단계에서 Helm/kind로 옮길 기준이 된다.
# 목표와 완료 기준
목표: nginx + 가짜 api + 가짜 worker + PG를 compose로 띄우고, api↔worker 양방향 호출과 업로드 공유 볼륨(worker ro)을 재현해요
완료 기준: api 업로드 → worker가 읽고 api 콜백까지 로그로 확인돼요
# 단계
장애 내 보기: worker uid를 다르게 해서 공유 볼륨 Permission denied 재현해 보기
# 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증
# 결과와 아직 모호한 것




