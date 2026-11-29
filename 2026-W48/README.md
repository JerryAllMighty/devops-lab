# 의도 
worker uid를 다르게 해서 공유 볼륨 Permission denied 재현해 보기
# 목표와 완료 기준
목표: nginx + 가짜 api + 가짜 worker + PG를 compose로 띄우고, api↔worker 양방향 호출과 업로드 공유 볼륨(worker ro)을 재현해요
완료 기준: api 업로드 → worker가 읽고 api 콜백까지 로그로 확인돼요
# 단계
# 장애 기록: 증상 → 가설 → 확인 근거 → 수정 → 재검증
증상 → 가설 → 확인 근거 → 수정 → 재검증
# 결과와 아직 모호한 것


장애 내 보기: worker uid를 다르게 해서 공유 볼륨 Permission denied 재현해 보기