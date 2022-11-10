https://aback-cricket-c9f.notion.site/API-021b3043bb9f46d8a20355c1ebd24078

| API | /image   |
|----|----|
|Method  | POST  |
| Desc | image upload |
|-----|------|



| API | /login |
|---|----|
| Method | GET |
| DESC | 로그인 |

| API | /logout |
|----|----|
| Method | GET |

| API | /user |
|----|-----|
| Method | GET |
| Desc | 유저 정보 조회(intraID, 사진) |
| Header | Authorization: token |

| API | /user/friends |
|-----|-----|
| Method | GET |
| Desc | 친구 목록 조회 |
| Header | Authorization: token |
| Request | ```{}``` |
| Response | ``{ friends: [{ nickname: 'user1', isOnline: true, // 게임접속 여부 }]}`` |

| API | /user/friends/profile/{fnickname} |
|-----|-----|
| Method | GET |
| Desc | 친구 프로필 조회 |
| Header | Authorization: token |
| Response | ``{ images: 'url', nickname: 'nickname', intraID: 'intra', stats: [''], matching-history: [''] }`` |

| API | /user/profile |
|----|-----|
| Method | GET |
| Desc | 유저 프로필 조회(이미지 링크, nickname, intraID, 이중 보안 체크 여부, stats, 매칭 히스토리) |

| API | /user/profile |
|----|-----|
| Method | PUT |
| Desc | 유저 프로필 수정 (이미지 파일, nickname, 이중 보안 체크 여부) |

| API | /channels |
|----|-----|
| Method | GET |
| Desc | 전체 채팅방 목록 조회 |

| API | /channels/joined |
|----|-----|
| Method | GET |
| Desc | 참여중인 채팅방 목록 조회 |

| API | /channels/:id |
|----|-----|
| Method | GET |
| Desc | 선택한 채팅방의 채팅 |

| API | /channels/:id/users |
|----|-----|
| Method | GET |
| Desc | 선택한 채팅방의 참여자 정보 목록 |

소켓 사용한 채팅 기능 추가