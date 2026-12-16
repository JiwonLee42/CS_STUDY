# Security

## 인증

<details>
<summary>JWT의 구조를 설명해주세요.</summary>

<hr>

`Header.Payload.Signature`

- **Header**: 서명 알고리즘, 토큰 유형
- **Payload**: 클레임 (사용자 식별자, 만료 시간 등)
- **Signature**: 인코딩한 Header·Payload를 키로 서명한 값 (HS256은 비밀키, RS256은 개인키). 위변조를 검증

Payload는 암호화가 아니라 인코딩이라 누구나 읽을 수 있으므로 민감정보를 넣지 않는다.

서버가 상태를 저장하지 않아도 검증할 수 있는 대신, 발급한 토큰을 바로 무효화하거나 DB 변경을 즉시 반영하기 어렵다.

<hr>
</details>
