SERVER_URL="http://10.11.9.6:3000"
CLIENT_URL="http://10.11.9.6:5173"

DATABASE_HOSTNAME="postgres"
DATABASE_PORT="5432"
DATABASE_USERNAME="yoahn"
DATABASE_PASSWORD="postgres"
DATABASE_DATABASE="postgres"

CLIENT_ID="u-s4t2ud-ccf9f9ff37747de9346eafa0f51ee7bc87fe7367228dc079d34454c0feab6fec"
CLIENT_SECRET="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"
CLIENT_CALLBACK="http://10.11.9.6:3000/login/callback"

JWT_SECRET="28ADC396F339C23BB176B3DFDD23B83EC5B625DC2D0A2C73DAFBC92F7C9A3CC9"
JWT_EXPIRES_IN="10h"

MAILER_EMAIL="chanhuildummy@gmail.com"
MAILER_PASSWORD="fuimxswykjawkuib"

VITE_URL="http://10.11.9.6:3000/"

# Links

🔗 [API Docs Notion](https://aback-cricket-c9f.notion.site/API-021b3043bb9f46d8a20355c1ebd24078)

🔗 [Database Entitiy Figma](https://www.figma.com/file/3yRJBMdfpeQYVbTkCYRTHV/%ED%8A%B8%EB%A0%8C%EC%84%BC%EB%8D%98%EC%8A%A4_%ED%8A%B8%EC%84%BC%EB%BD%80%EA%B0%9C%EA%B8%B0?node-id=0%3A1&t=u55oGfLMSfHq4QHc-0)

<br />

---

# API 문서

## login

| URL | /login |
| --- | --- |
| Method | GET |
| DESC | login |
| Header |  |
- Response

```c#
{
	status: 200,
	message: '로그인 성공',
	data:
	{
		intra_id: '인트라 아이디',
		nickname: '닉네임',
		profile_url: 'profile_url',
		token: '토큰'
	}
}
```

| URL | /logout |
| --- | --- |
| Method | GET |
| DESC | logout |
| Header | Authorization: token |
- response

```c#
{
	status: 200,
	message: '로그아웃 성공'
}
```

## User

| URL | /image |
| --- | --- |
| Method | POST |
| DESC | image upload |
| Header | Authorization: token |
- Request

```c#
{
	image: ?
}
```

- Response

```c#
{
	status: 201,
	message: '이미지 추가 성공'
}
```


| URL | /user/profile |
| --- | --- |
| Method | GET |
| DESC | 나의 정보 조회(intra ID, 사진) |
| Header | Authorization: token |
- response

```c#
{
	status: 200,
	message: '유저 정보 조회 성공',
	data:
	{
		intra_id: '인트라 아이디',
		nickname: '닉네임',
		profile_url: 'profile_url',
		stats: [],
		matching_history: []
	}
}
```

| URL | /user/profile/:intra_id |
| --- | --- |
| Method | GET |
| DESC | 친구 프로필 조회 |
| Header | Authorization: token |

🎯 성공

```c#
{
	status: 200,
	message: '친구 프로필 조회 성공',
	data:
	{
		image: 'url',
		nickname: 'nickname',
		intraID: 'intra',
		stats: [],
		matching_history: []
	}
}
```

| URL | /user/friends |
| --- | --- |
| Method | GET |
| DESC | 친구 목록 조회 |
| Header | Authorization: token |

🎯 성공

```c#
{
	status: 200,
	message: '친구 목록 조회 성공',
	data:
	{
		friends: 
		[
			{
				nickname: 'user1',
				online: true,
			},
			{
				...
			},
			...
		]
	}
}
```

| URL | /user/profile |
| --- | --- |
| Method | PUT |
| DESC | 유저 프로필 수정 (이미지 파일, nickname, 이중 보안 체크 여부) |
| Header | Authorization: token |
- Request

```c#
{
	image: 'file',
	nickname: 'nickname',
	two_auth: boolean
}			
```

- Response

```c#
{
	status: 200,
	message: '사용자 프로필 정보 수정 성공',
	data: 
	{
		intra_id: '인트라 아이디',
		nickname: '닉네임',
		profile_url: 'profile_url'
	}
}			
```

## Channels

| URL | /channels |
| --- | --- |
| Method | GET |
| DESC | 전체 채팅방 목록 조회
(ban 당한 채팅방은 보이지 않음) |
| Header | Authorization: token |
- Response

```c#
{
	status: 200,
	message: '전체 채팅방 목록 조회 성공',
	data: 
	{
		rooms:
		[
			{
				name: '채팅방 이름',
				access_modifier: 'private/public/protected'
			},,
		]
	}
}
```

| URL | /channels/:intraID |
| --- | --- |
| Method | GET |
| DESC | 참여중인 채팅방 목록 조회 |
| Header | Authorization: token |
- response

```c#
{
	status: 200,
	message: '참여중인 채팅방 목록 조회 성공',
	data: 
	{
		rooms:
		[
			{
				room_id: 1,
				name: '채팅방 이름',
				access_modifier: 'private/public/protected'
			},,
		]
	}
}
```

<br />

---

# 미정

| URL | /channels/:room-id |
| --- | --- |
| Method | GET |
| DESC | 선택한 채팅방의 채팅 |
| Header | Authorization: token |
- response

```c#
{
	status: 200,
	message: '채팅 목록 조회 성공',
	data:
{
		messages:
		[
			{
				sender: 'intraID',
				time: 'yyyy-mm-dd 24:00'
				chat: 'message'
			},,,,
		]
	}
}
```

| URL | /channels/:room-id |
| --- | --- |
| Method | POST |
| DESC | 선택한 채팅방의 채팅 보내기 |
| Header | Authorization: token |
- response

```c#
{
	sender: intraID,
	chat: '메시지',
	room_id: {id}
}
```

| URL | /channels/:id/users |
| --- | --- |
| Method | GET |
| DESC | 선택한 채팅방의 참여자 정보 목록 |
| Header | Authorization: token |
- Response

```c#
{
	status: 200,
	message: '참여중인 채팅방 목록 조회 성공',
	data: 
	{
		participant:
		[
			{
				nickname: 'nickname',
				intraID: 'intraID',
				profile: 'profile_url'
			},,,
		]
	}
}
```