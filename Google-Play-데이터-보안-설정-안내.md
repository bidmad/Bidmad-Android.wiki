# Google Play Data Safety
다음은 Bidmad 및 Bidmad와 연동된 Ad Network에서 수집하는 유형의 데이터를 표입니다.<br>
Bidmad외 다른 SDK를 사용하거나 Bidmad에서 지원하는 네트워크중 일부만 사용하 않는 경우 최종 답변이 다를 수 있습니다.
-------
## 데이터 수집 및 보안 섹션
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="80%">문항</th>
      <th width="20%">답</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>앱에서 필수 사용자 데이터 유형을 수집하거나 공유하나요?</td>
      <td align="center">O</td>
    </tr>
    <tr>
      <td>앱에서 수집하는 모든 사용자 데이터를 암호화하여 전송하나요?</td>
      <td align="center">X</td>
    </tr>
    <tr>
      <td>사용자가 데이터 삭제를 요청할 수 있는 방편을 제공하나요?</td>
      <td align="center">O</td>
    </tr>
  </tbody>
</table>

## 데이터 유형 섹션
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="15%">항목</th>
      <th width="50%">설명</th>
      <th width="10%">수집 여부</th>
      <th width="15%">수집 주체</th>
      <th width="10%">비고</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=5 align="left">1. 위치</th>
    </tr>
    <tr>
      <td>대략적인 위치</td>
      <td>넓이가 3제곱킬로미터 이상인 영역 내의 실제 사용자 또는 기기 위치</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>정확한 위치</td>
      <td>넓이가 3제곱킬로미터 이내인 영역 내의 실제 사용자 또는 기기 위치</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">2. 개인정보</th>
    </tr>
    <tr>
      <td>이름</td>
      <td>예: 이름 또는 성</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>이메일 주소</td>
      <td>사용자의 이메일 주소</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>사용자 ID</td>
      <td>예: 계정 ID, 계정 번호, 계정 이름</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>주소</td>
      <td>예: 사용자의 우편 주소 또는 집 주소</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>전화번호</td>
      <td>사용자의 전화번호</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>인종 및 민족</td>
      <td>사용자의 인종 및 민족</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>정치적 또는 종교적 신념</td>
      <td>사용자의 정치적 또는 종교적 신념</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>성적 지향</td>
      <td>사용자의 성적 지향</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 정보</td>
      <td>예: 사용자의 생년월일, 성별, 군 복무 여부등</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">3. 금융정보</th>
    </tr>
    <tr>
      <td>사용자 결제 정보</td>
      <td>신용카드 번호 등 금융계좌에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>구매 내역</td>
      <td>사용자의 구매 또는 거래에 관한 정보</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Ad Network</td>
      <td>UnityAds Acquire Optimization 기능 활성화 시</td>
    </tr>
    <tr>
      <td>신용 점수</td>
      <td>사용자의 신용 점수 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 금융 정보</td>
      <td>예: 사용자의 급여, 부채</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">4. 건강 및 피트니스</th>
    </tr>
    <tr>
      <td>건강 정보</td>
      <td>사용자의 의료기록, 증상등 건강에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>피트니스 정보</td>
      <td>사용자의 신체활동, 운동등의 신체상태에 대한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">5. 메시지</th>
    </tr>
    <tr>
      <td>이메일</td>
      <td>사용자의 이메일 및 이메일 제목, 보낸사람, 받는사람, 이메일 내용을 포함한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>SMS</td>
      <td>사용자의 문자 메시지 및 보낸사람, 받는사람, 메시지 내용을 포함한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 인입 메시지</td>
      <td>예로 채팅 메시지등 기타 유형의 모든 메시지</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">6. 사진 및 동영상</th>
    </tr>
    <tr>
      <td>사진</td>
      <td>사용자의 사진</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>동영상</td>
      <td>사용자의 동영상</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">7. 오디오 파일</th>
    </tr>
    <tr>
      <td>음성 또는 사운드 녹음본</td>
      <td>음성 메시지등 사용자의 음성정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>음악 파일</td>
      <td>사용자의 사진 또는 비디오</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 오디오 파일</td>
      <td>사용자가 작성하거나 제공한 다른 모든 오디오 파일</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">8. 파일 및 문서</th>
    </tr>
    <tr>
      <td>파일 및 문서</td>
      <td>파일 이름등 사용자의 파일 또는 문서나 이에 관한 기타 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">9. 캘린더</th>
    </tr>
    <tr>
      <td>캘린더</td>
      <td>일정, 일정 메모, 참석자등 사용자의 캘린더에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">10. 연락처</th>
    </tr>
    <tr>
      <td>연락처</td>
      <td>연락처 이름, 메시지 기록 또는 사용자 이름, 연락의 최근성, 연락 빈도, 연락 기간, 통화 기록과 같은 소셜 그래프 정보등 사용자의 연락처에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">11. 앱 활동</th>
    </tr>
    <tr>
      <td>앱 상호작용</td>
      <td>페이지를 방문한 횟수, 탭한 항목등 사용자가 앱과 상호작용한 방식에 대한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>앱 내 검색 기록</td>
      <td>사용자가 앱에서 검색한 내용에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>설치된 앱</td>
      <td>사용자의 기기에 설치된 앱에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 사용자 제작콘텐츠</td>
      <td>사용자 약력, 메모, 서술형 답변등 기타 유형의 모든 사용자 제작 콘텐츠</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>기타 작업</td>
      <td>게임플레이 정보, 좋아요, 대화상자 옵션등 기타 유형의 모든 사용자 작업 정보</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Bidmad / Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">12. 웹 탐색</th>
    </tr>
    <tr>
      <td>웹 방문 기록</td>
      <td>사용자가 방문한 웹사이트에 관한 정보</td>
      <td align="center">X</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">13. 앱 정보 및 성능</th>
    </tr>
    <tr>
      <td>비정상 종료 로그</td>
      <td>앱이 다운된 횟수, 스택 트레이스, 비정상 종료와 관련된 기타 정보등 앱의 비정상 종료 버그 데이터</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>진단</td>
      <td>배터리 수명, 로드 시간, 지연 시간, 프레임률, 기술 진단등 앱 성능에 관한 정보</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <td>기타 앱 성능 데이터</td>
      <td>기타 유형의 모든 앱 성능 데이터</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Ad Network</td>
      <td></td>
    </tr>
    <tr>
      <th colspan=5 align="left">14. 기기 또는 기타 ID</th>
    </tr>
    <tr>
      <td>기기 또는 기타 ID</td>
      <td>IMEI 번호, MAC 주소, Widevine 기기 ID, Firebase 설치 ID 또는 광고 식별자등 개별 기기, 브라우저 또는 앱과 관련된 식별자</td>
      <td align="center">수집됨 / 공유됨</td>
      <td>Bidmad / Ad Network</td>
      <td></td>
    </tr>
  </tbody>
</table>

## 데이터 취급 및 처리
<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="20%">항목</th>
      <th width="10%">임시 처리 여부</th>
      <th width="10%">필수 수집 여부</th>
      <th width="60%">수집 목적</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=4 align="left">1. 위치</th>
    </tr>
    <tr>
      <td>대략적인 위치</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>광고 또는 마케팅 커뮤니케이션을 표시 또는 타겟팅하거나 광고 실적을 측정하는 데 사용</td>
    </tr>
    <tr>
      <th colspan=4 align="left">3. 금융정보</th>
    </tr>
    <tr>
      <td>구매 내역</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>광고 또는 마케팅 커뮤니케이션을 표시 또는 타겟팅하거나 광고 실적을 측정하는 데 사용</td>
    </tr>
    <tr>
      <th colspan=4 align="left">11. 앱 활동</th>
    </tr>
    <tr>
      <td>기타 작업</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>광고 또는 마케팅 커뮤니케이션을 표시 또는 타겟팅하거나 광고 실적을 측정하는 데 사용</td>
    </tr>
    <tr>
      <th colspan=4 align="left">13. 앱 정보 및 성능</th>
    </tr>
    <tr>
      <td>비정상 종료 로그</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>버그 또는 비정상 종료의 진단 및 수정, 향후 성능 개선</td>
    </tr>
    <tr>
      <td>진단</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>버그 또는 비정상 종료의 진단 및 수정, 향후 성능 개선</td>
    </tr>
    <tr>
      <td>기타 앱 성능 데이터</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>버그 또는 비정상 종료의 진단 및 수정, 향후 성능 개선</td>
    </tr>
    <tr>
      <th colspan=4 align="left">14. 기기 또는 기타 ID</th>
    </tr>
    <tr>
      <td>기기 또는 기타 ID</td>
      <td align="center">No</td>
      <td align="center">YES</td>
      <td>광고 또는 마케팅 커뮤니케이션을 표시 또는 타겟팅하거나 광고 실적을 측정하는 데 사용</td>
    </tr>
  </tbody>
</table>